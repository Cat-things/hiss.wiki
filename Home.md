# Hiss developer guide

Hiss checks the files and runtime state of a game from inside its process. Start with one signal you can reproduce. For example, sign a folder, edit a level, and check that your game refuses to load the changed level.

## Pick a starting point

| I want to… | Start here | What you'll see |
| --- | --- | --- |
| Try Hiss without building anything | [Python and pygame](https://github.com/Cat-things/hiss/wiki/Pygame) | A protected score that prints 125 |
| Check a release before loading assets | [Sign your first build](https://github.com/Cat-things/hiss/wiki/Signing) | A clean report followed by a deliberate mismatch |
| Call Hiss from another language | [Native API](https://github.com/Cat-things/hiss/wiki/Native-API) | A compiled C example and all return codes |
| Check game time against a separate clock | [Heartbeat server](https://github.com/Cat-things/hiss/wiki/Heartbeats) | An accepted request followed by a rejected replay |
| Diagnose a failed check | [Troubleshooting](https://github.com/Cat-things/hiss/wiki/Troubleshooting) | A path from symptom to a specific test |

## Choose your integration

| Game | Files | Debugger | Protected values | Clock drift |
| --- | --- | --- | --- | --- |
| [Pygame and pygame-ce](https://github.com/Cat-things/hiss/wiki/Pygame) | Yes | Yes | Integer, float | Milliseconds |
| [Unity](https://github.com/Cat-things/hiss/wiki/Unity) | Yes | Yes | Integer, float | Seconds |
| [Godot 4.5](https://github.com/Cat-things/hiss/wiki/Godot) | Yes | Yes | Integer resource | .NET adapter only |
| [TurboWarp and PenguinMod](https://github.com/Cat-things/hiss/wiki/Web) | Listed assets only | No | No | No |
| [GameMaker](https://github.com/Cat-things/hiss/wiki/GameMaker) | Yes | Yes | No | No |
| [Unreal Engine](https://github.com/Cat-things/hiss/wiki/Unreal) | Yes | Yes | No | No |
| [C and C++](https://github.com/Cat-things/hiss/wiki/Native-API) | Yes | Yes | 64-bit values | Seconds |

## How the pieces fit

1. **Build machine** · The CLI hashes the final files, signs their manifest and keeps the private key off the client.
2. **Game** · The adapter verifies the manifest using your embedded public key. It can also report runtime signals. The native library makes no network requests.
3. **Game backend** · Your own code decides which reports to send and validates gameplay independently. A patched client can fabricate reports.

Read [Interpreting checks](https://github.com/Cat-things/hiss/wiki/Checks) before acting on a flag. Use the [release checklist](https://github.com/Cat-things/hiss/wiki/Release) before shipping and [development guide](https://github.com/Cat-things/hiss/wiki/Development) when changing Hiss.

[Source code](https://github.com/Cat-things/hiss) · [Python package](https://pypi.org/project/hiss-anticheat/) · [Report a problem](https://github.com/Cat-things/hiss/issues)
