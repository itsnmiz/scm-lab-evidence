# Session 2 reflection

1. Issues and pull requests support change control because the issue records why a change is needed and what counts as done, and the pull request records the exact change, the review and the decision to merge. Closes #1 links the two, so the change can be traced from reason to result.

2. The Part 4 conflict happened because branch-a and branch-b changed the same line of conflict-demo.md, so Git could not choose one. It can be reduced by working on separate files or lines, pulling the latest main often, and keeping branches short.

3. Merging straight into main loses the review, the written reason and the traceable link to an issue. Mistakes can reach main without anyone checking them, and it becomes harder to explain later why a change was made.
