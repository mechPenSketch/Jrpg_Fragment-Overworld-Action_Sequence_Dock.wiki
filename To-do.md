## Prelude: Setting up
- [X] Revising size and proportions
- [X] Sprite: Alice
- [X] Walking Animation

## Milestone 1: Obstacles
- [X] Sprite: Environment of grass floor, wall
- [X] Certain map tiles can block

## Milestone 2: Events
- [X] Action Sequence Plugin Interface
- [X] Sprite: Signpost
- [X] Sprite: Bob
- [X] Whether it can block
- [X] Action Sequence Component: Label
- [X] Action Sequence Component: Jump
- [ ] Trigger conditions
- [X] Dialogs
- [ ] Action Sequence Component: Choices

### Bugs
- [ ] Event Pieces may move (Right, Down) after some time.
  * That time is when a script is saved.
  * Observation, the events' grid_x and grid_y are default rather than the 32 I used for this case.
    * Observation 2, they were reset to default from 32.
  - [ ] Instances of Events should have grid_x and grid_y up to date.
    * Observation 3: Grid map is unaffected. It could be because it is not an inherited instance unlike the other Events.
- [ ] When arrow key is pressed while dialog is still open, the player will face the targetted direction
  * Possible explanation, nodes can still receive signals when paused.

## Milestone 3: Warping to another Map
- [ ] Action Sequence Component: Warp