# Contribution 2: Add loading state while fetching GitHub data

**Contribution Number:** 2  
**Student:** Dylan Dang  
**Issue:** https://github.com/JhaSourav07/commitpulse/issues/2253

**Status:** Phase III - In Progress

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
- `components/dashboard/PRInsights/PRInsightsClient.tsx` — replaced bare `Loader2` loader
  (L87) with `<Spinner>`, dropped now-unused `Loader2` import.
- `components/dashboard/CIAnalytics/CIAnalyticsClient.tsx` — same swap at L71; kept
  `BarChart3` (still used by the empty-state), dropped `Loader2` from the import.

**Key commits:** _pending — will list `feat(ui):…`, `refactor(dashboard):…`, `test(ui):…`
hashes here after committing on `feat/2253-accessible-loading-states`._

**Status:** implementation + typecheck + targeted tests done; lint, full suite, coverage,
commits, and PR still outstanding (see Review checklist).

1. **The issue was already largely done.** The naive "add a spinner" fix would have been a
   duplicate. Rather than ship redundant code, I audited all 26 spinner sites, found the
   real gap (24 announce nothing to assistive tech), and re-scoped to the accessibility
   problem — and flagged for maintainers that the literal ask is already resolved.
2. **`role="status"` doesn't derive its accessible name from text content.** My first tests
   used `getByRole('status', { name: /…/ })` relying on child text; they failed because the
   `status` role only computes an accessible name from an explicit label. Fixed by adding
   `aria-label={label}` to the container — which *also* matches the repo's existing
   `contributors/loading.tsx` pattern, so the fix improved consistency rather than inventing
   a new one. Tests then passed 12/12.
3. **Avoiding scope creep.** 24 sites need the same treatment, but migrating all of them
   would bloat the diff and the review. Descoped to the 2 clearest GitHub-data loaders and
   documented the rest as an explicit follow-up.
   
---

## Testing Strategy

### Unit Tests

- [ ] Test case 1: [Description]
- [ ] Test case 2: [Description]
- [ ] Test case 3: [Description]

### Integration Tests

- [ ] Integration scenario 1
- [ ] Integration scenario 2

### Manual Testing

[What you tested manually and results]

---

## Implementation Notes

### Week [X] Progress

[What you built this week, challenges faced, decisions made]

### Week [Y] Progress

[Continue documenting as you work]

### Code Changes

- **Files modified:** [List]
- **Key commits:** https://github.com/dndangg/commitpulse/tree/feat/2253-accessible-loading-states
- **Approach decisions:** [Why you chose certain approaches]

---

## Pull Request

**PR Link:** [GitHub PR URL when submitted]

**PR Description:** [Draft or final PR description - much of the content above can be adapted]

**Maintainer Feedback:**
- [Date]: [Summary of feedback received]
- [Date]: [How you addressed it]

**Status:** [Awaiting review / Iterating / Approved / Merged]

---

## Learnings & Reflections

### Technical Skills Gained

[What you learned technically]

### Challenges Overcome

[What was hard and how you solved it]

### What I'd Do Differently Next Time

[Reflection on your process]

---

## Resources Used

- [Link to helpful documentation]
- [Tutorial or Stack Overflow post that helped]
- [GitHub issues or discussions that helped]
