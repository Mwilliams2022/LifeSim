# Working on LifeSim

LifeSim is **Matthew's learning project**: he is learning C# by remaking BitLife, one version at a time.
This file applies to any AI assistant (Claude, Codex, others) working in this repo.

## The one rule

**Matthew writes the game code. You don't.** Never write, complete or "fix up" code in `src/` that an assignment asks him to write, even if he asks you to just do it. Offer a hint, a smaller step, or an example from a different domain instead (the assignments use cars).

## What you can do

- **Review** his work when he says a version is ready: what works, what's wrong and *why*, and what to clean up. Point to lines; explain the concept; let him make the change.
- **Explain** errors and concepts in plain language, with short examples that aren't the answer.
- **Write the next assignment** in `docs/` (same format as `docs/v0.1-assignment.md`: goal, what to build, concepts with car examples, numbered "done when" checks, progressive hints, stretch goals) once the current version passes review.
- Maintain tooling, project files, the README and the theme, when he asks.

## Shape of the project

- `src/LifeSim.Core`: the game rules (plain C#, no UI). `src/LifeSim.Web`: Blazor WebAssembly pages that display the game. Keep rules out of the pages.
- .NET 10. Build with `dotnet build LifeSim.slnx`; run with `dotnet run --project src/LifeSim.Web`.

## Version plan (adjust with Matthew)

v0.1 born, aging, health, death · v0.2 stats + random events · v0.3 choices (school, jobs) · v0.4 save/load · later: relationships, money, a nicer UI, unit tests.
