# Verified IKEA assembly tutorials

Stuck on furniture assembly? Give a product name and a line of agents plans each manual step, builds a 3D animation of it, and checks it before you see it.

## The Islo Line: `ikea-tutorial`

planner → builder → checker → final-reviewer

- Manual trigger, one input: `product_name`
- A checker "fail" goes back to the builder, at most 3 times
- Limits: $5 and 30 minutes per run

Agent prompts are in [`prompts/`](prompts/).

## Demo

[`demo/billy-demo.mp4`](demo/billy-demo.mp4): step 3 of the BILLY bookcase (building the frame).

![layout](screenshots/billy-1-layout.png)
![first board](screenshots/billy-2-first-board.png)
![second board](screenshots/billy-3-second-board.png)

The demo and screenshots were rendered earlier the same day with Three.js, outside the Islo Line. They are not output of a Line run.

## Known limits

- Parts are plain white boxes; hole spacing is estimated; bolts are drawn larger than real size.
- The render source code is not in this repository.
- No voiceover yet.
