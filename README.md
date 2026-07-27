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

[Your analysis of the root cause - what's causing the issue?]

### Proposed Solution

[High-level description of your fix approach]

### Implementation Plan

Using UMPIRE framework (adapted):

**Understand:** [Restate the problem]

**Match:** [What similar patterns/solutions exist in the codebase?]

**Plan:** [Step-by-step implementation plan]
1. [Modify file X to do Y]
2. [Add function Z]
3. [Update tests]

**Implement:** [Link to your branch/commits as you work]

**Review:** [Self-review checklist - does it follow the project's contribution guidelines?]

**Evaluate:** [How will you verify it works?]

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
- **Key commits:** [Links to important commits]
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
