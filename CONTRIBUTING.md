# Contributing

Thank you for your interest in improving Cyber Shadow.

## Before submitting a change
- Open an issue to discuss substantial gameplay or architecture changes.
- Keep pull requests focused and explain the player-facing impact.
- Do not commit secrets, local environment files, build output, or personal data.
- Preserve the existing visual identity and responsive gameplay experience.

## Local verification
```bash
bun install --frozen-lockfile
bun run lint
bun run build
```

Include a concise test summary in every pull request. If a change affects gameplay, describe the manual checks performed.
