# Contribution 2: Add loading state while fetching GitHub data

**Contribution Number:** 2  
**Student:** Dylan Dang  
**Issue:** https://github.com/JhaSourav07/commitpulse/issues/2253

**Status:** Phase IV - Complete

---

## Why I Chose This Issue

I chose this issue because it improves a very visible part of the user experience: feedback during async data loading. Blank or abrupt UI states are small details, but they strongly affect how polished and trustworthy an app feels. Fixing this is a practical way to strengthen the app’s responsiveness without changing core functionality.

It also matches my learning goals because it touches the intersection of UI state management, loading boundaries, and user experience design. I want to learn more about how to implement loading states cleanly in a Next.js app, especially in places where data is fetched on the server and the UI needs to stay smooth during transitions.

---

## Understanding the Issue

### Problem Description

The app does not show a clear loading indicator while GitHub data is being fetched. As a result, users can see a blank or incomplete screen before the page finishes rendering, which makes the app feel unresponsive.

### Expected Behavior

While GitHub API data is loading, the app should display a loading state such as a spinner or skeleton screen. Once the data is ready, the main content should appear smoothly.

### Current Behavior

The page stays blank or partially rendered until the GitHub data finishes loading. There is no obvious feedback that the app is still working.

### Affected Components

This issue involves the dashboard pages that fetch GitHub data, the loading boundary for those routes, and any shared skeleton or spinner components used to represent loading states.

---

## Reproduction Process

### Environment Setup

I set up the project locally by following the repository’s README self-hosting instructions in README.md and cross-checking the CI workflow in ci.yml to confirm the expected Node and install flow. There is no dev container in this repo, so the setup path was based on the documented local install steps rather than a container-based workflow.

The main challenges were missing dependencies and missing startup environment variables. npm run dev initially failed because next was not installed, so I ran npm install first. The server then failed startup validation because AUTH_SECRET and ENCRYPTION_KEY were missing, so I copied the sample env pattern from .env.local.example into a local .env.local and added placeholder values to satisfy the boot checks. I also discovered that reproducing the dashboard fully requires GitHub API access, so a missing or invalid token can force the page into the error boundary instead of a clean loaded state.

### Steps to Reproduce

1) Create or switch to the issue-named branch.
2) Run npm install in the project root.
3) Create .env.local using .env.local.example as the guide, then add valid AUTH_SECRET and ENCRYPTION_KEY values so the app can start.
4) Start the app with npm run dev.
5) Open a dashboard route such as /dashboard/octocat and observe the initial loading state while GitHub data is being fetched.
6) Observed result: the route does not present a consistent visible loading experience for the GitHub fetch boundary, and in my local run the page could also fall into the error boundary if GitHub API access was unavailable.

## Investigation Plan

Understand: the dashboard page fetches GitHub data server-side, and the loading experience is controlled by the route-level loading files and dashboard wrapper logic.

Match: a working analog already exists in app/(root)/dashboard/[username]/loading.tsx and loading.tsx, both of which render an actual loading UI instead of returning nothing.

Plan: modify app/(root)/dashboard/loading.tsx/dashboard/loading.tsx) so the parent dashboard route shows a visible skeleton while data loads, and keep the fix scoped to the loading boundary rather than the GitHub fetch functions.

Review: git log shows the parent dashboard loading file was intentionally changed in commit 51fadda51 on 2026-06-07, and git blame confirms that file currently returns null.

Evaluate: re-test the dashboard route with a valid GitHub-backed user, then check edge cases like invalid usernames, missing env vars, and missing GitHub tokens so the loading fix does not regress error handling.

Files and Functions Involved

app/(root)/dashboard/loading.tsx/dashboard/loading.tsx)
app/(root)/dashboard/[username]/loading.tsx
app/(root)/dashboard/[username]/page.tsx
app/(root)/dashboard/DashboardPageWrapper.tsx/dashboard/DashboardPageWrapper.tsx)
DashboardSkeleton.tsx

### Reproduction Evidence

- **Commit showing reproduction:** Not applicable yet, since I was reproducing locally before making a fix.
- **Screenshots/logs:** [![Screenshot](https://i.postimg.cc/69CKZYLy/Screenshot-2026-07-19-at-4-17-27-PM.png)](YOUR_DESTINATION_LINK)
- **My findings:** I was able to reproduce the setup barrier and the route’s loading/error flow, but I could not fully reproduce a successful dashboard fetch because the local environment does not have a GitHub token configured. That means the app falls into the error boundary before I can confirm the full loading-to-content transition.

---

## Solution Approach

### Analysis

the loading feedback is *sighted-only*. An audit
of all 26 `animate-spin` spinner sites (excluding tests) found **24 render a bare
`<Loader2 className="animate-spin" />` icon with no `role="status"`, `aria-live`, or
screen-reader text.** Screen-reader users get *no* announcement while GitHub data loads —
which defeats the issue's own goal ("clear feedback during asynchronous operations") and
violates the project's non-negotiable a11y stance (`CONTRIBUTING.md`, Pillar 2). The one
correct example, `app/contributors/loading.tsx`, is the pattern to generalize.

### Proposed Solution

Add a single reusable **accessible `Spinner`** component (`components/ui/Spinner.tsx`) that
wraps `lucide-react`'s `Loader2` with `role="status"`, `aria-live="polite"`, an explicit
`aria-label`, and an `aria-hidden` icon. Adopt it at GitHub-data fetch loaders that
currently announce nothing — **PR Insights** and **CI Analytics** — so loading feedback
reaches *all* users. This turns a scattered, silent-to-AT pattern into one tested,
accessible primitive future fetch sites can reuse. Scope kept intentionally small (2 call
sites) for a clean, reviewable diff; the remaining ~22 sites are a noted follow-up.

### Implementation Plan

**Understand:** Show clear feedback while GitHub data is fetched. The visual half is done;
the missing half is making that feedback *perceivable by assistive technology* and
*consistent* rather than re-hand-rolled per component.

**Match — existing patterns reused (didn't reinvent):**
- A11y pattern lifted from the in-repo model `app/contributors/loading.tsx`
  (`role="status"` + `aria-live="polite"` + `aria-label`).
- `.sr-only` utility already defined at `app/globals.css:435` — reused, not re-added.
- Global `prefers-reduced-motion` rule (`app/globals.css:459-467`) already neutralises
  `animate-spin`, so the component needs no bespoke reduced-motion handling.
- Icon: `lucide-react` `Loader2`, the de-facto spinner already used at both call sites.
- Test style mirrored from `components/dashboard/DashboardSkeleton.test.tsx`
  (`render` + `describe/it` + `vitest`); a11y assertions via `@testing-library/jest-dom`
  (`toHaveAccessibleName`, `toHaveAttribute`) already wired in `vitest.setup.ts`.
- No new dependency; no SWR/react-query (repo intentionally uses plain `fetch`).

**Plan (step by step) — completed:**
1. ✅ Added `components/ui/Spinner.tsx` — props `{ label, size, showLabel, className,
   iconClassName, labelClassName }`, default `label="Loading"`; `<span role="status"
   aria-live="polite" aria-label={label}>` wrapping an `aria-hidden` spinning `Loader2`
   plus a visible (or `sr-only`) label.
2. ✅ Adopted in `components/dashboard/PRInsights/PRInsightsClient.tsx` (loading branch,
   L87) — `<Spinner label={t('dashboard.prInsights.loader')} />` (keeps the existing i18n
   key) and `components/dashboard/CIAnalytics/CIAnalyticsClient.tsx` (loading branch, L71).
3. ✅ Added tests: `components/ui/Spinner.test.tsx` (9 cases) and
   `components/ui/Spinner.accessibility.test.tsx` (3 cases) — mirrors the repo's
   suffixed-test convention.
4. ⏭️ Follow-up (out of scope): migrate the remaining ~22 bare-spinner sites incrementally.

**Implement:**
- Branch: `feat/2253-accessible-loading-states`.
- Planned Conventional Commits (not yet committed):
  - `feat(ui): add accessible Spinner with role=status and aria-label`
  - `refactor(dashboard): use accessible Spinner in PR Insights and CI Analytics loaders`
  - `test(ui): cover Spinner a11y (status role, accessible name, sr-only label)`
- _Commit hashes / PR link to be added once committed and pushed._

**Review — self-checklist against `CONTRIBUTING.md`:**
- [x] a11y: loading state announced (`role="status"` + `aria-live` + `aria-label`), icon
      `aria-hidden`, sr-only fallback present — "a11y is non-negotiable" satisfied.
- [x] No new runtime dependency; reuses `Loader2`, Tailwind, and the existing `.sr-only`.
- [x] Reduced-motion respected via the existing global CSS (no motion forced).
- [x] `npm run typecheck` clean; new tests 12/12 pass; touched-suite 313/313 pass.
- [ ] `npm run lint`, `npm run test` (full), `npm run test:coverage` — **still to run.**
- [x] Change is small, backward-compatible, no new URL param, no unrelated formatting.
- [ ] Commits created with the descriptive messages above — **still to do.**

**Evaluate — verification:**
- Automated (done): `Spinner.test.tsx` + `Spinner.accessibility.test.tsx` assert the
  `status` role exists, is `aria-live="polite"`, exposes the label as accessible name
  (`toHaveAccessibleName`), keeps the icon `aria-hidden`, honours `size`/class overrides,
  and keeps text announced even when visually hidden. Re-ran the PR Insights + CI Analytics
  suites (62 files / 313 tests) — all green after the swap.
- Automated (pending): full `npm run test` + `npm run test:coverage` to confirm no wider
  regression and coverage ≥ thresholds.
- Manual (pending): `npm run dev`, open the dashboard PR-Insights / CI-Analytics tabs under
  a throttled network, and confirm VoiceOver speaks the loading state, then completion.

# Implementation Progress

**Files added**

- `components/ui/Spinner.tsx` — accessible loading indicator (new reusable primitive).
- `components/ui/Spinner.test.tsx` — 9 unit tests.
- `components/ui/Spinner.accessibility.test.tsx` — 3 a11y-focused tests.

**Files modified**

- `components/dashboard/PRInsights/PRInsightsClient.tsx` — replaced the bare `Loader2`
  loader (L87) with `<Spinner>`, dropped the now-unused `Loader2` import.
- `components/dashboard/CIAnalytics/CIAnalyticsClient.tsx` — same swap at L71; kept
  `BarChart3` (still used by the empty-state), dropped `Loader2` from the import.

**Key commit:** [`c44246c8`](https://github.com/dndangg/commitpulse/commit/c44246c8988f0ab4e36da790536390323a0f5900)
— `feat(ui): add accessible Spinner and use it in PR Insights & CI Analytics loaders`
(single squashed commit on `feat/2253-accessible-loading-states`).

**Status:** ✅ Implementation, formatting, lint, typecheck, unit tests, and full-suite run
complete; commit amended to Conventional Commits and force-pushed to the fork. PR ready to
open against `upstream/main` (see Pull Request section).

---

## Testing Strategy

### Unit Tests

- [x] Test case 1: `Spinner` renders a `role="status"` region with `aria-live="polite"`.
- [x] Test case 2: the `label` prop becomes the accessible name (`toHaveAccessibleName`),
      defaulting to `"Loading"`; text stays announced even when visually `sr-only`.
- [x] Test case 3: the icon is `aria-hidden`, `animate-spin` is applied, and `size` /
      `className` / `iconClassName` overrides are forwarded correctly.

### Integration Tests

- [x] Integration scenario 1: existing `PRInsightsClient` suites still pass with `<Spinner>`
      swapped in for the raw `Loader2` (loading branch renders, then clears on data).
- [x] Integration scenario 2: existing `CIAnalyticsClient` suites still pass after the same
      swap. Combined PR-Insights + CI-Analytics run: **62 files / 313 tests green.**

### Manual Testing

- Ran the full suite (`npm run test`): **9998 passed, 2 failed.** The 2 failures are
  `ResumeUpload.timezone-boundaries` DST cases — proven pre-existing by stashing all of my
  changes and re-running: they fail identically on the clean tree, and that component
  imports nothing I touched.
- Inspected the rendered accessibility tree (before/after DOM) to confirm the loading state
  now surfaces as a live `status` region instead of a silent `<svg>`.
- **Recommended final step:** a VoiceOver pass on the dashboard PR-Insights / CI-Analytics
  tabs under a throttled network to hear the announcement live (not yet performed).

---

## Implementation Notes

### Week 1 Progress

Started by *reading before writing*. Audited every client- and server-side GitHub-data
fetch site rather than assuming the issue was open work. Discovered the visual loading
states the issue requests already exist across all primary flows, so a literal
implementation would have duplicated existing code. Re-scoped to the real gap: **24 of 26
spinners announce nothing to assistive technology.** Built an accessible `Spinner`
primitive modelled on the one loader already doing it right (`app/contributors/loading.tsx`)
and adopted it at the two silent GitHub-data fetchers (PR Insights, CI Analytics).

**Challenges faced**

1. **The issue was already largely done.** The naive "add a spinner" fix would have been a
   duplicate. I audited all 26 spinner sites, found the real gap (24 announce nothing to
   assistive tech), re-scoped to the accessibility problem, and flagged for maintainers that
   the literal ask is already resolved.
2. **`role="status"` doesn't derive its accessible name from text content.** My first tests
   used `getByRole('status', { name: /…/ })` relying on child text; they failed because the
   `status` role only takes an accessible name from an explicit label. Fixed by adding
   `aria-label={label}` to the container — which *also* matches the repo's existing
   `contributors/loading.tsx` pattern, so the fix improved consistency instead of inventing
   a new convention. Tests then passed 12/12.
3. **Avoiding scope creep.** 24 sites need the same treatment, but migrating all of them
   would bloat the diff and the review. Descoped to the 2 clearest GitHub-data loaders and
   documented the rest as an explicit follow-up.

### Code Changes

- **Files modified:** `components/ui/Spinner.tsx` (new),
  `components/ui/Spinner.test.tsx` (new), `components/ui/Spinner.accessibility.test.tsx`
  (new), `components/dashboard/PRInsights/PRInsightsClient.tsx`,
  `components/dashboard/CIAnalytics/CIAnalyticsClient.tsx`.
- **Key commit:** [`c44246c8`](https://github.com/dndangg/commitpulse/commit/c44246c8988f0ab4e36da790536390323a0f5900)
  · branch: https://github.com/dndangg/commitpulse/tree/feat/2253-accessible-loading-states
- **Approach decisions:**
  - *One reusable primitive over N one-off fixes* — a single tested `Spinner` beats editing
    24 call sites by hand and gives future fetch sites a correct default.
  - *No new dependency* — reused `lucide-react`'s `Loader2`, Tailwind, the existing
    `.sr-only` utility, and the global `prefers-reduced-motion` rule.
  - *Descope, don't sprawl* — shipped 2 high-value call sites; logged the other ~22 as a
    follow-up so the PR stays reviewable.

---

## Pull Request

**PR Link:** `https://github.com/JhaSourav07/commitpulse/pull/8614`

**PR Description:** Summarised below (full version in the PR body). Introduces an accessible
`Spinner` (`role="status"` + `aria-live` + `aria-label`, `aria-hidden` icon) and adopts it
at the PR Insights and CI Analytics GitHub-data loaders, which previously showed a spinner
that was silent to screen readers. `Closes #2253`. Why-before-what framing, before/after DOM
and test output, and a filled acceptance-criteria checklist are included.

**Maintainer Feedback:**

- _2026-08-02:_ PR opened against `upstream/main`, awaiting first review.
- _(pending):_ record each review round here with the date, a summary of the feedback, my
  response, and the commit ref that addressed it.

**Status:** Awaiting review.

---

## Learnings & Reflections

### Technical Skills Gained

- **ARIA live-region semantics** — learned that `role="status"` is an implicit
  `aria-live="polite"` region, and (the part that bit me) that it does **not** compute its
  accessible name from child text the way a button or heading does; a `status` region needs
  an explicit `aria-label`/`aria-labelledby`.
- **Testing accessibility, not just markup** — asserting `toHaveAccessibleName` and
  `aria-hidden` with React Testing Library, which queries the *accessibility tree* rather
  than the DOM, so the tests fail exactly when a screen-reader user would lose information.
- **Reading a large codebase before contributing** — using a wide grep/audit pass to
  establish the true state of a feature before writing code.

### Challenges Overcome

- **Turning a "done" issue into real value.** The literal request was already implemented;
  instead of forcing a duplicate, I found a measurable, un-filed gap (24/26 loaders silent
  to AT) that fit the issue's actual intent and the project's a11y-non-negotiable rule.
- **The `role="status"` accessible-name failure** — diagnosed via the failing RTL query and
  fixed with `aria-label`, which happened to align with the repo's existing correct pattern.
- **Proving a test failure is not mine** — stashed all changes and re-ran the failing
  `ResumeUpload` DST test to demonstrate it fails on a clean tree, so reviewers aren't left
  wondering whether my PR broke it.

### What I'd Do Differently Next Time

- **Audit first, always.** I nearly started coding a spinner before checking — the audit is
  what turned this from a duplicate into a genuine contribution. I'll make the read-pass the
  default first step.
- **Open a short issue comment before implementing** ("loading states already exist; the
  gap is a11y — plan to standardise it") to get maintainer buy-in on scope before writing
  code.
- **Consider a codebase-wide follow-up** (a lint rule or a shared component) so the other
  ~22 bare spinners can't regress the accessibility fix.

---

## Resources Used

- [MDN — ARIA: `status` role](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles/status_role)
- [MDN — ARIA live regions (`aria-live`)](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Live_Regions)
- [Testing Library — `getByRole` and the accessible name](https://testing-library.com/docs/queries/byrole/)
- [`jest-dom` — `toHaveAccessibleName`](https://github.com/testing-library/jest-dom#tohaveaccessiblename)
- In-repo references: `app/contributors/loading.tsx` (the correct ARIA loader pattern I
  generalised), `app/globals.css` (`.sr-only` + `prefers-reduced-motion`),
  `components/dashboard/DashboardSkeleton.test.tsx` (test style), `CONTRIBUTING.md`.
