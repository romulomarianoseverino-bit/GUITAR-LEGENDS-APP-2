# Guitar Legends — Napkin (project runbook)

## Project identity and constraints
- Android rhythm-game project: Guitar Legends.
- User develops from Android/mobile workflows; keep instructions practical.
- Protect `main`; use a development branch and verify the exact branch before writing.
- Keep Firebase usage within the intended free-tier constraints where possible.
- Never commit signing keys, Firebase private credentials, API tokens, or owner-specific YouTube secrets.

## Product decisions
- Multiplayer host/session flow previously worked with the spouse in a reference APK.
- Host selects a song; each player chooses their own instrument and difficulty.
- Star Power is always available; Strike agreement is part of multiplayer rules.
- Prior reference APK 1.3.1 build 3 used package `com.aistudio.applet.kpfcic`; do not assume current source still uses that package.
- Login previously displayed the nickname and then closed in a reference build; verify current source before treating it as fixed or current.

## Engineering lessons
- Audit the current branch and current build config before editing; old package/version notes can become stale.
- Make one cohesive change, run the available build/test once, and inspect the actual result.
- Do not infer a successful APK from a successful GitHub commit.
- Check multiplayer state synchronization and failure/reconnect paths when touching session code.

## Update policy
Keep only durable, verified decisions and recurring lessons. Remove stale facts when disproved. Never store secrets or account identifiers.
