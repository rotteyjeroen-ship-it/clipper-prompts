# clipper-prompts

Instructions for the clipper PC's scheduled tasks. Each task's loader prompt fetches `tasks/<slug>.md` from `main`.

Kept apart from clipper-pipeline (22 Dec 2026) so that nothing automated can change the instructions:
- Only Jeroen, or Claude in a chat with Jeroen, edits this repo.
- Never add this repo to a token used on the clipper PC (`clipper-pc-fetch`) or in GitHub Actions, and never add workflows or secrets here.
- Every file in `tasks/` must start with `# TASK <slug>`, or the loader stops.
- Public because the loaders read it without a token: no secrets, earnings or joined-campaign details in here.
