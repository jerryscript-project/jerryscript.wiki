1. Developer should create/update PR to a given issue or enhancement
2. If Developer works in a team, then peer-review by a colleague developer should be performed
3. If peer-review was OK, then Developer should summon the component's maintainer (i.e. [Maintainers](Maintainers))
4. Maintainer should check the code:
  - `make precommit` testing is OK (performed automatically)
  - No minor issues (unified implementation style, comments, etc.)
  - No major issues (memory leak, crashes, breakage of ECMA logic, etc.)
  - [Checklist for Code Review](Checklist-for-Code-Review) should help
5. If Developer has to rework the solution then goto step 3
6. If everything is OK, then Maintainer should merge the PR