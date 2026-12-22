# turnbase-game-7wonders-duel

> Part of [TurnBase](https://github.com/turnbase-platform/turnbase), a platform for turn-based multiplayer games — this is a game built on the SDK. Start at the [umbrella README](https://github.com/turnbase-platform/turnbase#readme).

7 Wonders Duel for TurnBase. A **consumer** of the published GDK, like `turnbase-game-tictactoe`: the
backend (Java 21, runs in a gVisor sandbox) compiles against `io.github.turnbase-platform:turnbase-sdk` (scope `provided`)
and the frontend (React 19) bundles `@turnbase-platform/gdk`. A dependency on `turnbase-game-host` or
`turnbase-common` is banned by the enforcer.

**Credits.** 7 Wonders Duel (2015) was designed by Antoine Bauza and Bruno Cathala, with art by
Miguel Coimbra, and is published by Repos Production. This repository is an independent
implementation; the credits are carried in `manifest.json` (`credits`) and shown on the game's page.

**Disclaimer.** Unofficial and independent: not affiliated with or endorsed by the designers, the artist or the
publisher. The repository contains no original artwork and no rulebook text; the visuals are original and
`docs/rules/` paraphrases the rules. The Apache-2.0 licence covers the code only; the game's name and rules
remain their owners'. See [`NOTICE`](NOTICE).

**Status: the base game is complete** — setup and Wonder draft, three Ages, cost solver and trading,
military, science, tokens, guilds, scoring and every victory — with the full React UI (pyramid,
cities, military track, token tray, log, choreography). The expansions (Agora, Pantheon, Extra
Wonders) are not implemented; the engine is built so they are additions. Rules: `docs/rules/`; build
plan: `docs/implementation/`.

```bash
./mvnw verify                  # backend: Spotless, unit tests, JaCoCo ≥ 70 %
npm ci && npm run lint && npm run typecheck && npm test && npm run build
./scripts/package.sh           # → target/seed/95364554-17f0-4ce6-b3ca-0976638b484a.zip
```

`95364554-17f0-4ce6-b3ca-0976638b484a` is the game's fixed id: the platform's seeder takes the file-name stem as `game_id`
(`local-environment.md` §6). Copy the zip into the directory `turnbase.seed.bundles-dir` names to
seed it into a local stack.

Frontend dev loop (the real game in-process, Vite with HMR; needs JDK 21): `npm run dev`, then
<http://localhost:5173/dev/> for seat 1, seat 2 and a spectator.

`@turnbase-platform/gdk` is the `npm pack` tarball attached to the `turnbase-sdk` `v0.1.0` GitHub Release,
depended on by URL (ADR-0022).

## Where the rules go

| Concern | File |
|---|---|
| Game state (a value type) | `SevenWondersDuelState.java` |
| Actions a client may send | `Action.java` |
| Events sent to clients | `GameMessage.java` |
| Hooks: init, action, player-left, resync | `SevenWondersDuelGame.java` |
| Frontend model (pure reducers) / screen | `model.ts` / `App.tsx` |

## Third-party licences

What this repository distributes is audited for its dependencies' licences (allowed families:
`docs/implementation/conventions.md` §6 *Third-party licences*). The report is generated, not committed:

```bash
./mvnw org.codehaus.mojo:license-maven-plugin:2.8.0:add-third-party -Dlicense.excludedScopes=test,provided
# -> target/generated-sources/license/THIRD-PARTY.txt
```

The SDK is `provided`, so the backend jar carries no third-party code. The frontend: `npm run licenses` (pinned checker, `licenses.csv`, git-ignored); `main.js` bundles React (MIT). The bundle embeds no fonts.

## Layout

See the umbrella's [`ARCHITECTURE.md`](https://github.com/turnbase-platform/turnbase/blob/master/ARCHITECTURE.md).

## Licence

Apache-2.0, see [`LICENSE`](LICENSE).
