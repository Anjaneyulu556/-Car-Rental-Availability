# SkyRoute Car Rental Availability

A car rental search & booking feature: a traveller searches two stub providers (PremiumDrive,
BudgetWheels), compares a unified list of priced offers, and books one with document validation
applied at booking time.

```
car-rental/
├── README.md
├── spec.md                # data models & interface contracts — read this first
├── CarRental.Api/         # .NET 8 Minimal API
├── CarRental.Tests/       # xUnit tests
├── carrental-ui/          # Angular 18 frontend
├── prompts.md             # AI prompts used + judgement calls
└── reflection.md          # what I'd improve with more time
```

## Prerequisites

- .NET 8 SDK
- Node.js 18+ and npm

## 1. Run the API

```bash
cd CarRental.Api
dotnet run
```

The API listens on **`http://localhost:5080`** (fixed in `Properties/launchSettings.json` so the
Angular client's base URL always matches). CORS is enabled for `http://localhost:4200`.

Quick smoke test once it's running:

```bash
curl "http://localhost:5080/cars/search?pickup=New%20York&from=2026-07-03&to=2026-07-06"
```

## 2. Run the tests

```bash
cd CarRental.Tests
dotnet test
```

Covers: weekend-surcharge night-by-night pricing, both stub providers (catalog, availability,
insurance, cancellation policy), document validation rules, the search service's
merge/filter/sort logic (via fake providers), the booking service end-to-end (including the
unavailable-vehicle and document-mismatch failure paths), and full HTTP-level integration tests
for all three endpoints and their error cases.

## 3. Run the frontend

```bash
cd carrental-ui
npm install
npm start
```

Open `http://localhost:4200`. `npm start` runs `ng serve`, which proxies nothing — the app talks
directly to `http://localhost:5080`, so **the API must already be running**.

## Trying it end to end

1. Pick a pickup city, a pickup date, and a return date (return must be after pickup) — category
   is optional.
2. Compare the returned offers; toggle the sort to flip between cheapest-first and priciest-first.
3. Click **Book this vehicle**, fill in driver name, document type, and document number.
   - Domestic cities (New York, Los Angeles) accept either a national ID or a passport.
   - International cities (London, Paris, Tokyo) require a passport — picking national ID for one
     of these shows an inline error before you can even submit, and the API would reject it with a
     422 regardless.
4. On success you get a reference number on a confirmation ticket. `GET /cars/booking/{reference}`
   will return the same details later (booking only lives in memory for the life of the process —
   see *Assumptions* below).

## Assumptions

- **Currency**: every stub quotes USD. Not specified in the brief; picked one consistently.
- **Cities**: 2 domestic (New York, Los Angeles), 3 international (London, Paris, Tokyo) — see
  `spec.md` section 5. The Angular pickup field is a dropdown of exactly these five, which sidesteps
  having to handle an "unrecognized city" case in the UI; the API still rejects unknown cities with
  a 422 at booking time regardless of how they got there.
- **Booking storage**: in-memory (`ConcurrentDictionary`) per the brief's "no persistence" scope.
  Bookings disappear on API restart — there's no database.
- **Booking pricing**: the booking endpoint re-runs the search server-side and matches on
  provider + vehicle ID rather than trusting a client-supplied price. This also means a booking
  for a vehicle that became unavailable between search and booking fails with a 422, which is the
  same status code used for the document-mismatch case (both are "well-formed request, semantically
  invalid right now").
- **No external font CDN in the UI** — the design uses system font stacks only, so the page has no
  network dependency beyond the API itself, per "must run fully offline."
- **Ports**: API on 5080, Angular dev server on 4200 (Angular's default). Change
  `CarRental.Api/Properties/launchSettings.json` and `API_BASE_URL` in
  `carrental-ui/src/app/services/car-rental-api.service.ts` together if you need different ports.

## A note on AI-assisted verification

This solution was built with Claude. The `.NET 8` production code (`CarRental.Api`) was compiled
and verified clean in the process — it has zero `PackageReference`s, only a `FrameworkReference`
to ASP.NET Core, so it builds without hitting NuGet. The Angular app (`carrental-ui`) was scaffolded
with the real Angular CLI, `npm install`ed, and `ng build`ed successfully (this caught and fixed a
real TypeScript initialization-order bug in two form components). `CarRental.Tests` pulls in xUnit
and `Microsoft.AspNetCore.Mvc.Testing` from NuGet, which wasn't reachable in the sandbox this was
built in — so run `dotnet test` yourself as the first thing you do after cloning. See `prompts.md`
and `reflection.md` for the full account.
