A **Feature** task should represent a complete, user-facing capability or a backend capability that enables new behavior. Treat a Feature as a small project: it must have a clear goal, acceptance criteria, and tests where applicable.

# Feature Proposal Flow
This flow helps prevent wasted work and ensures consensus before large changes.

1. **Open a Discussion Issue** labelled `discussion` or `proposal`.
2. **Outline the problem and proposal**: purpose, alternatives, and suggested design.
3. **Collect feedback** from team & stakeholders (allow at least 48–72 hours for comments).
4. **Refine proposal** with the feedback collected.
5. **Create a Feature Issue** with acceptance criteria, designs, and task breakdown.
6. **Assign / self-assign** and implement following the normal flow.

# Feature must include in the Issue:
- **Short title** (one-liner)
- **Description / Purpose** — what problem does it solve and why it matters
- **User story or acceptance criteria** (clear, testable) — e.g.,
    - _Given_ X, _When_ Y, _Then_ Z
- **Design references** (Figma link or screenshots) if UI is involved
- **API contract** or endpoint notes if backend changes are required
- **Risks & migration notes** (if DB changes/migrations needed)
- **Suggested tests** (unit / feature / manual steps)

**Example feature acceptance criteria:**
- Given a logged-in resident, when they visit /certificate, then they can download a PDF with their name and address.
- The endpoint responds within 1.5s under normal load (non-blocking requirement).

**Why this matters:** Features are the highest-level work items. Keep them focused and small enough to review in a single PR (split into smaller features if the work is large).