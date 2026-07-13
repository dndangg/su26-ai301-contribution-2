# Contribution 2: Add panel toggles to View menu

**Contribution Number:** 2  
**Student:** Dylan Dang  
**Issue:** https://github.com/OpenChemistry/avogadrolibs/issues/1497

**Status:** Phase I

---

## Why I Chose This Issue

I chose this issue because it fixes a real usability problem in Avogadro. The feature already exists, but it is hidden behind a right click menu, so it is not very discoverable and can be frustrating if a panel gets closed by accident. I like issues like this because they improve the everyday experience of using the software, not just the underlying code.

This also matches the kind of work I want to get better at, especially UI and UX work. I want to practice working with menu actions, visibility toggles, and keeping the UI state in sync across different ways of interacting with the interface. I also want to understand more about how Avogadro organizes its main window and manages panels and toolbars.

---

## Understanding the Issue

### Problem Description

Right now, panels and toolbars can only be shown or hidden through a right click context menu on the toolbar or panel header. That works, but it is not obvious or easy to discover. If a user hides something accidentally, it can be hard to find the control that brings it back.

This issue is about making those visibility toggles easier to access by adding them to the View menu, probably under a Layout submenu or separate Toolbars and Panes submenus.

### Expected Behavior

The View menu should include checkable items for the available panels and toolbars. Selecting one should show or hide that UI element, and the menu state should always match the current visibility of the panel or toolbar.

### Current Behavior

The only way to toggle these panels and toolbars is through the right click menu. Because of that, the feature is hidden from view and not very beginner friendly.

### Affected Components

This likely involves the Qt GUI code that builds the main menus and manages panel or toolbar visibility. It also affects the parts of the interface that expose dockable panels and toolbars, since their state needs to stay in sync with the new View menu entries.

---

## Reproduction Process

### Environment Setup

[Notes on setting up your local development environment - challenges you faced, how you solved them]

### Steps to Reproduce

1. [Step 1]
2. [Step 2]
3. [Observed result]

### Reproduction Evidence

- **Commit showing reproduction:** [Link to commit in your fork]
- **Screenshots/logs:** [If applicable]
- **My findings:** [What you discovered during reproduction]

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
