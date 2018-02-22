Once the robot is in the bag, we will not have an opportunity to test code on the competition robot prior to competition.
As such, we must exercise great care to not introduce code which might break the robot.

The following rules/guidelines are intended to minimize the possibility of bad code by encouraging testing before any code is merged into the competition code.

### Competition code:

- The master branch is reserved for tested code which will go on the competition robot.
- All changes should be tested on Smokey and/or the development board as appropriate.
- Updates should be made in independent branches.
  - Each branch can contain related changes, but should not contain changes that might be merged independently.
- Branches should _NOT_ be merged back into master until they are tested **on the competition robot**.
  - There may be exceptions for changes which can be thoroughly tested on Smokey or the development board.
  - Each of these changes must be tested **AT COMPETITION** before being merged.  As such, changes should be kept to a minimum.

### Smokey:

- A "Smokey" branch will be maintained for testing on Smokey prior to competition.
- The Smokey branch should be kept as close as possible to the master branch.
  - The Smokey branch may contain minor robot-specific changes, such as different motor controller types
- Only changes which are expected to go into the master branch should be merged into Smokey.
- Development should be done on specific feature branches, and not in the Smokey branch directly.
  - This is important to facilitate merging changes into both Smokey and master branches.

### Workflow:

- For each new code update (or set of updates which will be merged together), create a new branch from master.
- All development should happen in a branch, not in master.
- Each change should be made in a separate branch.
  - Unrelated changes should never be in the same branch.
  - Related changes may be in the same branch - although note that there is not a "clean" way to merge these changes separately.
- All code should be tested on the development board and/or Smokey, as appropriate
- Code should be merged to the Smokey branch only:
  - after having been tested on Smokey
  - if it is expected to go on the competition robot
- Branches that are tested and approved will be merged into both Smokey and master
  - but only after testing on the associated robot

### Discipline:

- All code must be committed and pushed to the appropriate branch.
- Do not merge anything to master without satisfactory testing.
  - In general, this means that changes will not be merged to master before competition.

### At Competition:

- Test all branched code before merging to master.
  - Generally you will merge master into the branch and test, then merge the branch back to master.
- The robot should never leave the pit (or practice field if appropriate) with code that is not committed!
  - Uncommitted code can easily make its way onto a competition match.  We therefore have no record of what code ran in that match.
- Code changes made at competition can be made in the master branch, since there is only one programmer in play.
  - These changes should still be tested before being committed.
- When the robot leaves the pit for a match, the commit which is on the robot should be tagged with the code for that match.
  - Tags should be of the format: EVENT_MATCH, where:
    - EVENT is the FIRST event code (NVLV for Las Vegas, CAFR for Central Valley.)
    - MATCH is Q# for a qualification match, QF# for quarter-final, SF# for semi-final, and F# for final.
    - Example:  NVLV_Q17  indicates Qualification match 17 at Las Vegas