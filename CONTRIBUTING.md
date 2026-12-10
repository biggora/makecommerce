# Contributing to @biggora/makecommerce

Thanks for contributing to the MakeCommerce SDK. Changes should preserve the public client API, test/live environment behavior, and NestJS adapter.

## Bug reports

Include the package version, Node.js version, operating system, a minimal reproduction, expected and actual behavior, and a redacted request or response shape when relevant. Never include shop secrets, credentials, or customer data.

## Pull requests

- Explain the user-facing change and affected API surface.
- Add or update tests in `test/` for new behavior.
- Update the README and changelog for public API changes.
- Verify both test and live environment handling when endpoint behavior changes.
- Run `npm test`, `npm run typecheck`, and `npm run build` before opening the pull request.

## Code style

- Use TypeScript with two-space indentation and the existing formatting conventions.
- Keep resource methods, exported types, and NestJS providers aligned.
- Do not commit credentials, generated build output, or unrelated formatting changes.
