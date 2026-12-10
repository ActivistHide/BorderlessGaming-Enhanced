## What changed

<!-- One topic per PR. Link the issue it closes. -->

Closes #

## Type

- [ ] Engine
- [ ] UI
- [ ] Profile / compatibility data
- [ ] Build / installer
- [ ] Docs

## Tested on

| | |
|---|---|
| Windows build | |
| GPU / driver | |
| Games tested | |

## Checklist

- [ ] `dotnet build src/Enhanced/BorderlessGaming.Enhanced.csproj -c Release` passes
- [ ] No LINQ / allocation added to `Engine/Hook`
- [ ] New commands documented in README
- [ ] Changelog entry under *Unreleased*
- [ ] Hot path untouched or benchmarked (paste numbers if touched)
