# Car Rental Availability — Spec

This document defines the data models and interface contracts for the feature, committed before any
implementation code. It is the contract that `CarRental.Api` and `CarRental.Tests` are built against.

## 1. Domain Enums

```csharp
public enum VehicleCategory { Economy, Compact, SUV, Minivan }
public enum InsuranceType  { Comprehensive, Basic }
public enum DocumentType   { Passport, NationalId }
```

All enums are serialized as strings over the wire (e.g. `"SUV"`, `"Passport"`), not as integers.

## 2. Core Domain Types

```csharp
// What a caller asks for.
public sealed record CarSearchCriteria(
    string PickupLocation,
    DateOnly FromDate,
    DateOnly ToDate,
    VehicleCategory? Category); // null = no filter

// What every provider returns, already normalised to a single shape.
// Each provider computes TotalPrice itself, using its own pricing rules —
// the core search flow never knows or cares how a given provider priced its offer.
public sealed record ProviderOffer(
    string Provider,
    string VehicleId,
    VehicleCategory Category,
    decimal PerDayRate,
    decimal TotalPrice,
    string Currency,
    InsuranceType Insurance,
    string CancellationPolicy,
    bool IsAvailable);
```

## 3. Provider Contract

```csharp
public interface ICarRentalProvider
{
    string ProviderName { get; }

    Task<IReadOnlyList<ProviderOffer>> SearchAvailabilityAsync(
        CarSearchCriteria criteria,
        CancellationToken cancellationToken = default);
}
```

**Extensibility rule:** a new provider is a new class implementing `ICarRentalProvider`, registered once in DI
(`Program.cs`). It owns its own catalog and its own pricing logic internally and returns already-priced,
already-normalised `ProviderOffer`s. Nothing in `CarSearchService`, the booking flow, or the API endpoints
needs to change to add a provider with a brand-new pricing model (e.g. mileage-based, surge pricing). This is
the mechanism that satisfies "a third provider with a different pricing model can be added without reworking
core flow."

### 3.1 PremiumDrive (stub)

- Pricing: flat daily rate × number of nights.
- Insurance: `Comprehensive`, included.
- Cancellation: `"Free cancellation up to 48 hours before pickup"`.
- Availability: always `true`.
- Deterministic catalog: Economy $45/day, Compact $55/day, SUV $85/day, Minivan $95/day.

### 3.2 BudgetWheels (stub)

- Pricing: base daily rate, but each Friday/Saturday/Sunday **night** costs 20% more. Computed by iterating
  every night in `[FromDate, ToDate)` and checking `DayOfWeek` — never `rate * nights`.
- Insurance: `Basic`.
- Cancellation: `"Non-refundable"`.
- Availability: per-vehicle flag; **SUV is deterministically unavailable** so the "filter out unavailable
  offers" rule has a concrete, testable case.
- Deterministic catalog: Economy $30/day (available), Compact $38/day (available), SUV $60/day (unavailable),
  Minivan $70/day (available).

## 4. Search Service

```csharp
public interface ICarSearchService
{
    Task<IReadOnlyList<ProviderOffer>> SearchAsync(
        CarSearchCriteria criteria,
        CancellationToken cancellationToken = default);
}
```

Behaviour: fan out to every registered `ICarRentalProvider` in parallel, concatenate results, drop
`IsAvailable == false`, apply the optional category filter, sort ascending by `TotalPrice`.

## 5. Document Validation

```csharp
public sealed record DocumentValidationResult(bool IsValid, string? ErrorMessage)
{
    public static DocumentValidationResult Valid() => new(true, null);
    public static DocumentValidationResult Invalid(string message) => new(false, message);
}

public sealed class DocumentValidator
{
    public DocumentValidationResult Validate(string pickupLocation, DocumentType documentType);
}
```

Rules:

- Pickup location must be one of the registered domestic or international cities (`LocationRegistry`).
  Unknown locations are invalid — we can't determine document requirements for them.
- **International** pickup → `DocumentType` must be `Passport`. Anything else is invalid.
- **Domestic** pickup → either `Passport` or `NationalId` is accepted.

Registered cities (`LocationRegistry`):

| Domestic        | International |
|-----------------|----------------|
| New York        | London         |
| Los Angeles     | Paris          |
|                 | Tokyo          |

This same validator backs both the API's server-side check and the Angular form's client-side check (the
Angular service mirrors the same city list and rule, defined once in `location-rules.ts`), satisfying
"validate both client-side and server-side."

## 6. Booking

```csharp
public sealed record BookingRequest(
    string PickupLocation,
    DateOnly FromDate,
    DateOnly ToDate,
    string Provider,
    string VehicleId,
    string DriverName,
    DocumentType DocumentType,
    string DocumentNumber);

public sealed record BookingConfirmation(
    string ReferenceNumber,
    string Provider,
    VehicleCategory Category,
    decimal TotalPrice,
    string Currency,
    string CancellationPolicy,
    string DriverName,
    string PickupLocation,
    DateOnly FromDate,
    DateOnly ToDate);

public sealed record BookingResult(bool Success, BookingConfirmation? Confirmation, string? ErrorMessage);

public interface IBookingService
{
    Task<BookingResult> CreateBookingAsync(BookingRequest request, CancellationToken cancellationToken = default);
    BookingConfirmation? GetBooking(string referenceNumber);
}
```

Flow:

1. Run `DocumentValidator` against `PickupLocation` + `DocumentType`. Failure → caller returns HTTP 422.
2. Re-run the search for `PickupLocation`/`FromDate`/`ToDate` and locate the offer matching `Provider` +
   `VehicleId`. This re-derives the price server-side rather than trusting a client-supplied total, and
   doubles as an availability re-check. Not found → caller returns HTTP 422 ("no longer available").
3. Generate a reference number (`SR-XXXXXXXX`), store the confirmation in-memory (no persistence layer per
   scope — a `ConcurrentDictionary` is sufficient and is wiped on restart), return it.

## 7. API Surface

| Method | Route                     | Success | Failure cases |
|--------|----------------------------|---------|----------------|
| GET    | `/cars/search`             | 200, `ProviderOffer[]` | 400 — missing `pickup`/`from`/`to`; 400 — `to` not after `from`; 400 — unparseable dates; 400 — invalid `category` |
| POST   | `/cars/book`               | 201, `BookingConfirmation` | 400 — missing required fields / `toDate` not after `fromDate`; 422 — document mismatch or vehicle no longer available |
| GET    | `/cars/booking/{reference}`| 200, `BookingConfirmation` | 404 — unknown reference |

Query params for search: `pickup` (string, required), `from` (`yyyy-MM-dd`, required), `to` (`yyyy-MM-dd`,
required), `category` (`VehicleCategory` name, optional).

All error responses share the shape `{ "message": string }`.

## 8. Project Layout

```
car-rental/
├── README.md
├── spec.md
├── CarRental.Api/
│   ├── Domain/
│   │   ├── Enums.cs
│   │   ├── CarSearchCriteria.cs
│   │   ├── ProviderOffer.cs
│   │   ├── ICarRentalProvider.cs
│   │   ├── Providers/PremiumDriveProvider.cs
│   │   ├── Providers/BudgetWheelsProvider.cs
│   │   ├── Pricing/NightlyPricer.cs
│   │   └── Validation/{LocationRegistry,DocumentValidator,DocumentValidationResult}.cs
│   ├── Contracts/{BookingRequest,BookingConfirmation,BookingResult,ErrorResponse}.cs
│   ├── Services/{ICarSearchService,CarSearchService,IBookingService,BookingService}.cs
│   ├── Program.cs
│   └── CarRental.Api.csproj
├── CarRental.Tests/
│   └── (xUnit, mirrors the structure above)
├── carrental-ui/         (Angular)
├── prompts.md
└── reflection.md
```
