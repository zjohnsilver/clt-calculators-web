# Slot

These hold in a git worktree under `slots/slot<N>/`.

- The main checkout is John's: never start, stop or edit anything there or on its port (12000) from
  a slot.
- The slot's web runs on a port the slot gives: `yarn dev -p <port>`, the last `-p` wins over the
  script's 12000. There is no `.env` and no backend.
