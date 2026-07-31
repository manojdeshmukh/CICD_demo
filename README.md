# SwiftCart.Notify — CI/CD demo pack

A small, real ASP.NET Core service and the entirely manual process currently used to
release it. Open this folder with Claude and you can reproduce every demo from the
session.

## The service

`SwiftCart.Notify` renders and sends customer emails — order confirmations and password
resets. About 200 lines of code, six tests, two HTML templates. Small enough to read on
a projector, real enough to break in realistic ways.

```
SwiftCart.Notify/
  src/SwiftCart.Notify.Api/      the service
    Program.cs                   endpoints, health checks, /version
    Services/                    template rendering, notification sending
    Templates/                   the two email templates
    appsettings*.json            configuration, including one file that should not
                                 be in source control
  tests/SwiftCart.Notify.Tests/  six xUnit tests. They all pass.
```

Run it: `dotnet test` then `dotnet run --project src/SwiftCart.Notify.Api`

## How it is released today

```
current-process/
  build-and-copy.ps1        the actual script. Written in 2024 by someone who has left.
  RELEASE-CHECKLIST.md      22 steps, about 2 hours 15 minutes, out of hours.
  incident-2026-06-18.md    the release where all 22 boxes were ticked and it still
                            shipped broken. Read this one first.
  ci-failure.log            a later attempt at a pipeline, failing in two different ways.
```

## The five demos

| # | What you ask Claude | Input |
|---|---------------------|-------|
| 1 | Read our process and tell us what can go wrong, ranked | `current-process/` |
| 2 | Containerise this service and explain every line | the repo |
| 3 | Write the smallest pipeline worth having | the repo |
| 4 | What should we check before saying yes to a release? | the repo + the incident |
| 5 | The build passes and the container is broken — why? | `ci-failure.log` |

## Ground rules

- Every claim needs a file behind it. If Claude asserts something, ask where it read it.
- The first Dockerfile it writes will not be the one you ship. Ask it what it left out
  and why — that conversation is worth more than the file.
- Nothing here needs Kubernetes. If an answer reaches for one, ask what problem it solves
  for a team releasing one service a fortnight.

## Prerequisites, if you want to run the demos yourself

- .NET 8 SDK
- Docker Desktop (demos 2, 3 and 5 are more convincing if the container actually runs)
- Neither is required to *watch* — every artefact is in the folder already.
# CICD_demo
