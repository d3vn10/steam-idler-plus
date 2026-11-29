# Steam Game Idler Plus handoff

This is a desktop/client application repository with a web frontend, Tauri/Rust backend and a separate documentation workspace. Read the relevant source module and existing docs before changing behavior.

## Repository identity

- Repository: `d3vn10/steam-idler-plus`
- Reviewed branch: `main`
- Reviewed tree commit: `ae292ae525b4009c1d96cb63ce44657384b70491`
- Package name: `steam-game-idler`, version `6.5.2`
- License declared in root package and Rust crate: Elastic License 2.0. Read the actual LICENSE and upstream licence terms before redistributing modified builds.
- Metadata identifies the upstream project as `zevnda/steam-game-idler`.

No detailed Steam Game Idler Plus feature-development conversation was present in the saved context for this handoff. The notes below describe the checked source tree and should not be treated as an established user-specific backlog.

## Technology and architecture

The desktop application uses Tauri 2:
- `src-tauri/`: Rust application backend, Tauri commands/plugins and OS integration.
- `src-tauri/src/idling/`: idling manager, settings, commands, automatic stop and claims.
- `src-tauri/src/auto_idle/`: automatic idling cache and commands.
- `src-tauri/src/card_farming/`: card-farming manager, settings, allow/deny lists, scraper and commands.
- `src-tauri/src/achievements/`: achievements and Steam API-facing logic.
- `src-tauri/src/steam_agent/`: Steam client/process/presence management and IPC.
- `src-tauri/src/credential_store.rs`: credentials and OS keyring integration.
- `src-tauri/src/steam_web_api.rs`: Steam Web API.
- `src-tauri/src/steam_utility_exe.rs` and `libs/SteamUtility/`: bundled helper executable / Steamworks integration.
- `src/features/`: React frontend feature modules.
- `src-tauri/` and frontend share API types through TypeScript/Rust serialization.
- `docs/`: Next.js documentation workspace.

Root package uses Next.js 16, React 19, TypeScript 6, Zustand and pnpm workspaces. The desktop backend is Rust 2021 and Tauri 2.

## Feature areas

The checked tree includes frontend/backend areas for:
- idling and automatic idling;
- card farming;
- achievement manager / achievement unlocker;
- account/local sign-in and Steam agent;
- game library;
- inventory and favourites;
- free games and settings.

Use the existing frontend feature folder and matching Rust backend module as a pair. Avoid implementing the same behavior independently in React and Rust.

## Useful commands

Root package scripts include:

```powershell
pnpm install
pnpm dev
pnpm build
pnpm typecheck
pnpm lint
pnpm build:libs
pnpm td
pnpm tb
pnpm --filter steam-game-idler-docs dev
pnpm --filter steam-game-idler-docs build
```

- `pnpm td` starts Tauri development after ensuring native libraries are built.
- `pnpm tb` builds the desktop app after ensuring native libraries are built.
- `pnpm build:libs` builds the native helper libraries.
- `pnpm build` builds the Next.js frontend; it is not the same as producing a Tauri desktop app.

Check `package.json`, workflow files and any project documentation for the current expected platform commands. Don't assume a single command validates all Tauri targets.

## Safety and correctness boundaries

- Steam auth and account tokens are sensitive. Never log, print or commit credentials, cookies, API keys or refresh tokens.
- Keep credentials in the established keyring/credential-store path; don't add plaintext fallback storage.
- Steam automation can affect account state, card drops, inventory and achievements. Preserve existing rate limits, confirmation and account-protection behavior.
- Don't silently change auto-idle / idling start-stop conditions or concurrency semantics. Inspect Rust manager and frontend settings together.
- Use Steam API and Steamworks wrappers as implemented; don't assume web API results and local client state are interchangeable.
- Do not bypass Steam Guard, account security or platform restrictions.

## Change discipline

1. Inspect status, remotes, branch and exact current version.
2. Find the relevant Rust command/manager and matching frontend feature.
3. Check serialization types, validation and error mapping across the IPC boundary.
4. Add/update tests for manager logic and frontend state as appropriate.
5. Run typecheck, lint and build; run platform-specific Tauri builds for desktop changes.
6. Check the exact Steam behavior with a test account/test data where possible and report any unverified live-service step.
