**Q1: How do Issues and pull requests together support change control?**

An Issue records the reason for a change, the expected result and the acceptance criteria. A pull request allows developers to propose, discuss and review the changes before merging them into the main branch. Linking the pull request to the Issue ensures that every change can be traced back to its original purpose.

---

**Q2: Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?**

The merge conflict happened because `branch-a` and `branch-b` changed the same line in `conflict-demo.md` to different deployment targets. Git could not automatically decide which change to keep, so the conflict had to be resolved manually. A team can reduce such conflicts by communicating with each other, regularly updating their local branches and avoiding working on the same parts of a file at the same time.

---

**Q3: What would be lost if people merged straight into main without a pull request?**

Developers would lose the opportunity to review and discuss changes before they are merged into the main branch. There would also be less documentation of the review process, feedback and reasons for accepting the changes. This would reduce traceability and increase the risk of introducing bugs or breaking existing code.
