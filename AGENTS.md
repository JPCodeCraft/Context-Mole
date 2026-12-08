# Notes for coding agents

Context Mole is a private, local document index whose read-only MCP server lets AI agents search large collections of files, emails, attachments and archives. Judge every change by whether an agent can find the right evidence with little effort and cite it exactly. The code is maintained entirely by LLMs, so refactoring that removes duplication, fixes bugs, eases maintenance or improves performance is welcome anywhere.

## When work is done

- The change is in a pull request to `main` and its CI run (Windows: locked restore, build, full test suite) is green. CI is the only full check on Windows, and a direct push to `main` once left it red.
- A change to extraction, chunking or ranking reports before and after numbers from the relevant benchmark in [benchmarks](benchmarks/README.md). Tests show that nothing broke; only the numbers show whether search got better.
- Behavior that only shows on Windows (the UI, OCR, the named-pipe transport, the installer) has also been checked in the running app.

Commands and focused smoke tests are in [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## Rules that tests don't catch

- **Index preparation version.** Bump a value in `src/Core/IndexPreparation.cs` when stored extraction or chunking output changes, or existing indexes keep the old output. Each bump makes every user re-extract every document, OCR included, so batch such changes into one bump per release and say in the PR that it forces a reindex. When only a few documents are affected, a targeted repair in `src/Storage/DatabaseWriterService.EvidenceRepairs.cs` can re-extract just those.
- **MCP contract.** Tool names, parameters and the server instructions in `src/Mcp` are read by many different AI clients. When they change, update the "Agent-directed search" section of `README.md` and the tool list on the website (`app/page.tsx` in JPCodeCraft/Context-Mole-Website).
- **SDK pin.** `global.json` pins SDK 10.0.400 with roll-forward disabled, and CI restores in locked mode with that SDK. If only another 10.0 SDK is available, edit `global.json` locally without committing it, and don't commit lock-file changes that SDK produces (it rewrites `tools/packages.lock.json`).
- **Running tests as root.** `RetiredModelCacheCleanupTests.ReadOnlyOrDeniedCacheIsReportedAndCanBeRetried` and `SoleEmbeddingModelTests.FailedReadOnlyNormalizationNeverReactivatesLegacyModel` need a real permission denial, so they fail as root, for example in a container. CI runs them.
