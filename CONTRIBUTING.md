# Contributing to ChainCode

Contributions to the coding experience, documentation, accessibility, tests and reproducible bug fixes are welcome. Check the [open issues](https://github.com/smresponsibilities/Chain-Code/issues) and existing pull requests before starting. Discuss substantial changes with the maintainer first.

## Local development

Fork the repository and branch from main. CI uses Node.js 20. Install dependencies in each application independently:

```sh
npm ci --prefix frontend
npm ci --prefix backend
npm run dev --prefix frontend
```

For the backend, review `backend/.env.example` and configure a local environment with your own test credentials if needed. Start it with `npm start --prefix backend`. Never commit environment files, API keys, wallet keys or database URLs. Prefer isolated local services and mock data; do not send test traffic to production or deploy contracts without authorization.

## Validation

For frontend changes, run the checks used by CI:

```sh
cd frontend
npx tsc --noEmit
npm run seo:check
npm run build
```

For backend changes, run syntax checks on changed JavaScript files using `node --check`. The current CI also runs `backend/smoke-test.mjs` against a configured target; inspect it before running and use only an authorized test environment. Do not claim a successful smoke test if it was skipped or unavailable. The backend's current npm test script is a placeholder, not a passing test suite.

## Pull requests

Include the problem, reproduction or motivation, minimal change, commands run and any remaining limitations. For wallet or judging changes, describe error handling and test coverage without exposing hidden tests or credentials. Do not publicly disclose exploitable vulnerabilities; use GitHub's private vulnerability reporting if enabled, or request a private disclosure route without revealing details.

Disclose material AI assistance and verify the output yourself. Avoid generated filler, speculative rewrites, unsupported security or originality claims and fabricated test evidence. Contributions follow the [MIT license](LICENSE). Maintainer review is required before merging.
