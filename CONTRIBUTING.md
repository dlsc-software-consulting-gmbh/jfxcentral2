# Contributing

Thank you for considering a contribution to JFXCentral 2.

## Before you start

- For significant changes, open an issue first to discuss the proposed approach.
- Keep pull requests focused and describe the user-facing impact.
- For data or content corrections, use the
  [jfxcentral-data issue tracker](https://github.com/dlsc-software-consulting-gmbh/jfxcentral-data/issues).

## Build and test

Use JDK 25 and the included Maven Wrapper. Before opening a pull request, run:

```bash
./mvnw -B verify
```

For component-only changes, you can also run the focused test suite:

```bash
./mvnw -pl components test
```

Include or update tests when changing behavior, and mention the checks you ran
in your pull request.

## Pull requests

1. Create a branch for your change.
2. Make the smallest focused change that addresses the issue.
3. Ensure the build and relevant tests pass.
4. Open a pull request with a summary, rationale, and testing notes.

By submitting a contribution, you agree that it will be distributed under the
project's [Apache License 2.0](LICENSE).
