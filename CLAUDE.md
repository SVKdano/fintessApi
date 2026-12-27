# FitnessApi

C# (.NET 10) ASP.NET Core Web API that connects to Strava (official OAuth2 API)
and my own Garmin data. Personal project.

## How we work

- **Propose first, apply after approval.** Show the exact changes (files, code,
  commands) and wait for me to approve them, either as proposed or with changes.
  Do not edit files or run commands that change anything before that.
- **Read-only commands are fine without asking**, such as `git status`,
  `git diff`, `dotnet --version`, and listing or reading files.
- **I test everything manually.** Do not run the app, write tests, or verify
  behavior unless I ask. If something is wrong, I will tell you.
- **Explain every command you propose.** Break down each part and switch.
  Example: `dotnet new webapi -n FitnessApi -o src/FitnessApi` means: create a
  Web API project (`webapi`), name it FitnessApi (`-n`), and put the files in
  `src/FitnessApi` (`-o`).
- **Do not commit or push** unless I ask.

## Tech decisions

- Minimal APIs, not controllers.
- Secrets (Strava client secret, tokens) go in .NET user-secrets, never in code
  or in committed config files.
- Strava is accessed with plain `HttpClient`; no third-party SDK.
