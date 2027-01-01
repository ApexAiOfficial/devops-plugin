# Changelog

What changed for users of the plugin, newest first. A version is the engine release the plugin runs,
plus the plugin's own revision ([versioning](README.md#versioning-and-compatibility)). Each date is
the day the version was published in this repository.

## 1.1.0-release.3 (2027-01-01)

For engine `1.1.0`; the pinned build is unchanged.

### Changed
- `/apexai-ops:ops-triage` blocks the tools listed in its `disallowed-tools`, such as `Bash`,
  `Write`, `WebFetch` and `Agent`, for the turn the command starts. Before, only its instructions
  told the agent not to use them. The `Skill` tool stays available, and a skill can start another
  agent.
- The HTTP bridge ends with exit code 2 when its token file cannot be used. It was 1.

### Fixed
- **Launcher.** Its Python version check runs isolated (`python -I`), like the steps after it. Code
  on `PYTHONPATH` or in the user's site directory could run before the verification.
- **Launcher.** An `APEXAI_OPS_PYTHON` that is not Python is refused. A program that only exits with
  success passed every check, and nothing was started or reported.
- **HTTP bridge.** When a session's server has ended, the session's next request gets `502`. The
  bridge closed the connection without an answer.
- **HTTP bridge.** Sessions whose server has ended are removed when a new session starts, and about
  every 30 seconds. They kept their places among the eight, and new clients could be refused for up
  to 15 minutes.
- **HTTP bridge.** A launcher that is missing or may not be run is answered with `502`. The client
  got no answer.
- **HTTP bridge.** A token file that cannot be read or created, and an address that cannot be
  listened on, end the bridge with one line instead of a traceback. That line names no file path.
- **HTTP bridge.** A failed tool list is no longer remembered as an empty one, which refused every
  later tool call of the session.
- **HTTP bridge.** The first tool call of a session and the tool list it needs share the 120 seconds.
  Each had 120.
- **HTTP bridge.** A refused `initialize` opens no session, and closing an idle session no longer
  holds up the others.
- **Documents.** The README says what the triage command's tool lists do, and no longer calls the
  plugin a pre-release. `docs/openai.md` says how OpenAI's tunnel client passes the bridge's token.
  The skill's field guide names the `repeated_failure` items of `ops_attention`.

### Added
- This changelog and a contributing guide.

## 1.1.0-release.2 (2026-12-15)

For engine `1.1.0`; the pinned build is unchanged.

### Changed
- The development profile runs only the engine that the chosen Python imports.
- The documents use placeholder paths for the control store and the engine's Python.

## 1.1.0-release.1 (2026-12-11)

### Changed
- Runs engine `1.1.0`.

## 1.0.0-release.1 (2026-11-22)

### Changed
- Runs engine `1.0.0`, the engine's first final release.
- `/apexai-ops:ops-triage` reports how many health conditions are in each status, from
  `ops_health`'s own counts.

## 1.0.0-rc.3.1 (2026-11-20)

### Changed
- Runs engine `1.0.0rc3`.
- The HTTP bridge checks each message before the server sees it: one JSON-RPC 2.0 message per
  request, sent as `application/json`, with a valid method, parameters and id, and the session's own
  protocol version.
- The HTTP bridge accepts at most 32 open connections, and waits at most 30 seconds for each read
  from a connection.
- `/apexai-ops:ops-triage` takes every number from a read, in its summary too.

## 1.0.0-rc.2.1 (2026-11-16)

### Changed
- Runs engine `1.0.0rc2`.

## 1.0.0-rc.1.3 (2026-11-11)

### Changed
- The verifier also refuses, inside the engine's package, a symbolic link and bytecode without its
  source, and refuses a malformed installation with one line instead of a traceback.
- `verify_pin.py --print-package-sha256` runs only under `python -I`.

## 1.0.0-rc.1.2 (2026-11-11)

### Changed
- Runs engine `1.0.0rc1`.
- The triage command and the skill describe `repeated_failure`, a kind of item that needs a person.

## 1.0.0-dev.12.5 (2026-11-11)

The first version in this repository's present history.
