# AI Prompts & Judgement Calls

This solution was built end-to-end with Claude (Anthropic) inside Claude.ai, working from the
challenge PDF. This document captures the significant prompts and the judgement calls made along
the way, as required by the brief.

## Prompt sequence (summarised)

1. **"please read above pdf and generate code"** — initial prompt, attaching the challenge brief.
2. Claude's first move was environment reconnaissance rather than immediately writing code: it
   checked for an installed .NET SDK, cached NuGet packages, Node/npm, and the Angular CLI. None of
   the .NET tooling was present, and the sandbox's network egress only allowlists a fixed set of
   domains — `api.nuget.org` is **not** on it. Claude installed the .NET 8 SDK via `apt` (allowed,
   since `archive.ubuntu.com` is on the allowlist) and confirmed `dotnet restore` fails for any
   project with `403 Forbidden` against `api.nuget.org`, even for an empty template project.
3. Claude surfaced this constraint directly and asked one clarifying question — Angular vs. plain
   HTML/JS for the frontend — rather than guessing, since it's a consequential choice and the brief
   explicitly allows either. **Answer: Angular**, to match the existing .NET + Angular stack this is
   for.
4. From there, generation proceeded in the order the brief requires: `spec.md` first (data models
   and interface contracts), then the API, then tests, then the Angular app, then this file and
   `reflection.md`.

## Key judgement calls

- **Where pricing logic lives.** The brief asks for a design where "a third provider with a
  different pricing model can be added without reworking core flow." The decision: each
  `ICarRentalProvider` implementation computes its *own* `TotalPrice` and returns an already-priced,
  already-normalised `ProviderOffer`. `CarSearchService` never sees a raw rate or a pricing rule —
  it only merges, filters, and sorts. This is what makes the extensibility claim concrete rather
  than aspirational: a third provider is one new class, not a new branch in a shared pricing
  switch-statement.
- **Weekend surcharge implementation.** The brief is explicit: "iterate over each rental night...
  do not calculate by multiplying daily rate × number of days." `NightlyPricer` is a small static
  utility (not part of the provider contract) that `BudgetWheelsProvider` opts into; `PremiumDrive`
  doesn't reference it at all. This keeps the two pricing models genuinely independent rather than
  both routing through one "pricing strategy" abstraction that secretly assumes a per-night model.
- **Re-pricing at booking time instead of trusting the client.** `POST /cars/book` doesn't accept a
  client-supplied total. It re-runs the search for the requested dates/location and matches on
  provider + vehicle ID. This closes an obvious tampering vector for free and doubles as a
  last-moment availability check — if BudgetWheels' SUV (deterministically unavailable) is
  requested, the booking fails the same way a search would have already filtered it out.
- **422 reused for "vehicle no longer available."** The brief only specifies 422 for the
  document/location mismatch. A vehicle that disappeared between search and booking is the same
  *kind* of failure — a well-formed request that's semantically invalid at this instant — so it gets
  the same status code rather than inventing a new one the brief didn't ask for.
- **Booking storage.** No persistence is in scope, but `GET /cars/booking/{reference}` still needs
  *something* to read from. A `ConcurrentDictionary` inside a singleton `BookingService` was the
  smallest thing that satisfies the endpoint without overstepping "no real... persistence."
- **Pickup location as a dropdown, not free text.** The brief asks for "at least 2 domestic and 3
  international cities" with different document rules. Rather than free-text input plus an
  "unrecognized city" error path the brief never specifies behaviour for, the Angular search form
  uses a `<select>` grouped into Domestic/International, which also doubles as in-context user
  education about which document each city needs. The server still independently rejects unknown
  locations (422) — the dropdown is a UX choice, not the actual gate.
- **No external font CDN.** The brief says the app "must run fully offline on a local machine."
  Google Fonts (or any CDN) is a runtime network dependency, even if a minor one, so the Angular
  design uses system font stacks exclusively and leans on weight/spacing/case for the visual
  identity instead of a custom typeface.
- **Verifying what could actually be verified.** `CarRental.Api` has zero NuGet package references
  (only a `FrameworkReference` to the already-installed ASP.NET Core shared framework), so Claude
  was able to `dotnet build` it for real inside the sandbox and confirm it compiles cleanly. The
  Angular app was scaffolded with the real `@angular/cli`, had its dependencies installed from npm
  (which the sandbox does allow), and was built with `ng build` — which caught a genuine bug (see
  `reflection.md`) before this was handed over. `CarRental.Tests` needs xUnit and
  `Microsoft.AspNetCore.Mvc.Testing` from NuGet, which the sandbox could not reach, so those tests
  are written carefully but unverified by a compiler in this environment — run `dotnet test`
  yourself first.
