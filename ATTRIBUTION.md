# Attribution

This repository republishes the `risk-management-specialist` skill from
[`alirezarezvani/claude-skills`](https://github.com/alirezarezvani/claude-skills)
at upstream commit `aa8d778811a557a2c28ccadda4cf3d0bd028a4cc`.

Copyright (c) 2025 Alireza Rezvani.

The skill is distributed under the MIT License included in `LICENSE`.

Standalone packaging changes:

- Relative links to sibling skills were redirected to their original upstream
  GitHub locations.
- Inclusive RPN boundaries were aligned across the calculator, analyzer, and
  report labels.
- FMEA rating ranges and empty inputs now fail cleanly instead of producing
  misleading output.
- The FMEA summary now reports severity and RPN buckets independently.
- Even-sized medians and revised-RPN improvement are calculated against the
  matching entries rather than unrelated rows.
- Safety text clarifies that the bundled matrix and thresholds are illustrative
  and require qualified, device-specific approval.
