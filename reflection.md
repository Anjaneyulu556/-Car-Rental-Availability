# Reflection

## What I'd improve with more time

- **Run `CarRental.Tests` for real before handing this over.** The build sandbox this was created
  in blocks `api.nuget.org`, so `xunit`, `Microsoft.NET.Test.Sdk`, and
  `Microsoft.AspNetCore.Mvc.Testing` could never be restored there. The production code
  (`CarRental.Api`) compiled cleanly because it has zero external package references, but the test
  project is unverified by a compiler. The pricing-math test cases were worked out by hand against
  a known reference week (2024-01-01 = Monday) and double-checked, but "I calculated it by hand
  carefully" is a weaker guarantee than "the test runner says 47/47 green," and that's the very
  first thing to confirm after cloning.
- **Run the Angular unit tests, not just the build.** `ng build` compiled and type-checked
  everything (and genuinely caught a bug — see below), but the sandbox had no headless Chrome, so
  `ng test`/Karma never ran. The component specs that exist are minimal; this is the area most
  likely to have a stale assertion once a real browser runs them.
- **Stop duplicating the city list.** Domestic/international cities currently live in two places —
  `LocationRegistry.cs` and `location-rules.ts` — kept in sync by hand. A `GET /cars/locations`
  endpoint the Angular app fetched on load would make the server the single source of truth and
  remove an entire class of "forgot to update the other file" bugs. Skipped for time, since the
  current duplication is small and explicitly called out in `spec.md`.
- **Decimal rounding in `NightlyPricer`.** Each weekend night is rounded to 2 decimal places
  independently, then summed. For the given base rates ($30, $38, $45, etc.) this never produces a
  visible discrepancy, but it's a choice — rounding the *sum* instead would occasionally differ by
  a cent on stranger rates. Worth a comment or a deliberate pick if this app ever takes real
  currency amounts.
- **Booking concurrency.** `BookingService` re-runs a full search and re-validates documents inside
  one method, which is fine for a single in-memory demo but isn't actually atomic against a real
  inventory system — two near-simultaneous bookings for the "last" unit of something would both
  succeed here. Out of scope for stub providers with no real capacity limits, but it's the first
  thing that would need rethinking before this touched a real inventory.
- **Accessibility pass beyond the basics.** Visible focus states and `prefers-reduced-motion` are
  in place, and form labels are wired to inputs, but there's no live-region announcement when
  search results update or a booking confirms — useful for screen-reader users and currently
  missing.

## Where AI tooling genuinely changed the outcome

The Angular build step wasn't a formality — `ng build` caught a real `TS2729: Property used before
its initialization` error in both `SearchFormComponent` and `BookingFormComponent`. Both had a
`readonly form = this.fb.group(...)` field initializer that ran before the constructor-injected
`fb` was assigned — works in some bundler/test setups by luck of execution order, breaks in
production builds. Switching both to Angular's `inject(FormBuilder)` pattern (assigned before the
form field, no constructor needed) fixed it. That's a bug that easily survives a quick read-through
of generated code and only surfaces when something actually compiles it — which is the entire
argument for verifying in a real toolchain wherever the sandbox allows it, rather than treating
"the code looks plausible" as good enough.
