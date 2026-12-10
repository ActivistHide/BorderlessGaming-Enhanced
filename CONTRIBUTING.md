# Contributing

Short version: profiles and compatibility reports are more valuable than code here.

## Compatibility reports

Use the *Game compatibility* template. Include GPU, driver, Windows build and whether the title is DX11/DX12/Vulkan. Reports that work get the title added to the verified list in the README — that list is what people trust before downloading.

## Profiles

Good profiles are portable: no absolute paths, no personal monitor quirks. Attach the `.bgr` export from *Profiles → Export*.

## Code

1. Fork, branch from `main` (`fix/…`, `feat/…`).
2. `dotnet build src/Enhanced/BorderlessGaming.Enhanced.csproj -c Release` must pass without new warnings.
3. One topic per PR. Mixed PRs get parked.
4. New public commands get a `--help` entry and a line in the README command table.
5. Do not reformat unrelated files; the project uses the repo `.editorconfig` as-is.

## Style

* C# 12, nullable enabled, file-scoped namespaces.
* Engine code stays allocation-free on the hot path — no LINQ in `Engine/Hook`.
* UI strings in `Resources/en.resx`, sentence case, no exclamation marks.

## Commit messages

`engine: …` · `ui: …` · `profile: …` · `docs: …` · `build: …`

## Licence

Contributions are GPL-2.0. By opening a PR you confirm you can license your work that way.
