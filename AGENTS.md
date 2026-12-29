# Working on S2ConformanceTests

Conformance and interoperability test suite for the S2 stack in the `libs/WWCP_S2` submodule
(S2 JSON v1.0.0 messages, S2 Connect pairing and session initiation). It runs WWCP_S2 against
the reference implementations s2-python, s2-rust and s2auth in both roles and both directions,
and as an RM against the S2 CEM library of the ElaadNL Residential Flexibility initiative.
Drift tests hold WWCP_S2's embedded copies to the pinned normative material. This is Phase 11b
of WWCP_S2's PLAN.md, carried here so that the library does not have to.

Use English for code, comments, documentation and commit messages.

## Find the right place

| Area | Where |
| --- | --- |
| What is proven, and how | [README.md](README.md), the "What is tested" matrix |
| What the reference implementations, the documentation and Hermod get wrong | [FINDINGS.md](FINDINGS.md) |
| Interoperability tests, one directory per peer | `S2InteropTests/Python`, `Rust`, `S2Auth`, `Resflex` (category `Interop`, plus `s2-python`, `s2-rust`, `s2auth` or `resflex`) |
| Drift tests, no toolchain needed: embedded schemas and OpenAPI files, WWCP_S2's THIRD-PARTY-NOTICES.md and the structured documentation versus the pins | `S2InteropTests/Specification` (category `Specification`) |
| Driver control, schema-validating traffic recorder, known-issue marker | `S2InteropTests/Harness` (`ExternalProcess`, `TrafficRecorder`, `Interop`) |
| The drivers: child processes speaking JSON lines on stdin/stdout | `tools/s2-python-harness`, `tools/s2auth-harness`, `tools/resflex-harness`, the cargo crate `tools/s2-rust-harness` |
| The stack under test, with its own README, PLAN.md and CONVENTIONS.md | `libs/WWCP_S2` |
| Its foundations, checked out as siblings because the projects reference each other that way | `libs/Styx` (needs `libs/MetrologicalCBOR.NET`), `libs/Hermod` (needs `libs/TOTP.NET`) |
| Reference implementations | `libs/s2-python`, `libs/s2-rust`, `libs/s2auth`, `libs/resflex-open-s2-hems-connector` |
| Normative material | `libs/s2-json` (schemas), `libs/s2-connect/openapi`, `libs/s2-documentation` |

Some submodules have an `AGENTS.md` of their own: read it before changing code there.

## Rules to keep

- **The specification decides.** Never change wire behaviour of WWCP_S2 because a reference
  implementation differs: check the specification text first (quoted in FINDINGS.md). The
  reference implementations have been wrong before (P1–P4, R1–R7, A1–A5, E1–E4), and so has the
  documentation (D1–D5).
- **A known issue is a boolean** handed to `Interop.KnownIssue(description, stillPresent, detail)`,
  never a caught assertion: NUnit keeps a caught assertion failure on the result. The marker is a
  warning while the issue exists and a failure the moment upstream stops reproducing it. Then
  remove the marker and record the fix in FINDINGS.md.
- **A new finding goes into FINDINGS.md** with the test, the place upstream and the consequence
  for WWCP_S2. **Not so a vulnerability:** its details stay out of this public repository until the
  project concerned has published it, see [SECURITY.md](SECURITY.md). Reporting anything upstream
  is up to the maintainer.
- **Fix a bug where it is.** WWCP_S2, Hermod and Styx are changed in their own repositories, not
  worked around here. Until the pin moves, the test of a Hermod bug carries a
  platform-conditional `Interop.KnownIssue` marker (H1 and H2 were such bugs).
- **Do not patch the reference implementations.** In particular, do not make s2-rust build on
  Windows: the `connect` cargo feature gates `s2energy-connection`, and `stubs/zeroconf-tokio`
  replaces the Avahi/Bonjour binding.
- **Wait for a driver, do not just look.** Its output arrives after the HTTP response it belongs
  to. Use `WaitForEventAsync` (or `ServerTrailAsync`) before reading `Events`. The same holds for
  state the receiving side of an `S2Session` updates after its ReceptionStatus.
- **A flaky test is a finding until proven otherwise.** Reproduce it deterministically before you
  call it timing; several were races in the library.
- `S2InteropTests/Directory.Build.props` and `.editorconfig` live inside the project directory on
  purpose: a copy in the root leaks into Styx and Hermod and turns their warnings into errors.

## Build and test

```
git submodule update --init --recursive
dotnet build S2InteropTests/S2InteropTests.csproj
dotnet test  S2InteropTests/S2InteropTests.csproj --filter "TestCategory=Interop|TestCategory=Specification"
dotnet test  libs/WWCP_S2/WWCP_S2Tests/WWCP_S2Tests.csproj --filter "TestCategory!=Timing&TestCategory!=Multicast"
```

Expected of the interoperability and specification tests: 135 tests, 110 passed, 25 known issues
(warnings, which the test adapter shows as skipped), 0 failed. Fixtures whose toolchain is missing
are skipped with a reason, so look at the numbers and not only at the colour: the Windows leg of
the CI has no WSL and ends at 105 passed and 30 skipped. `S2_INTEROP_REQUIRE=1` makes a missing
toolchain a failure; the CI sets it everywhere but for the s2-rust tests on Windows. README.md
lists all `S2_INTEROP_*` variables.

- You need the .NET 11 SDK, Python 3.11–3.14 (3.13 or later for the ElaadNL CEM library, whose
  `s2_cem_lib` is imported from the submodule, not installed) and Rust via rustup.
- Windows needs Rust twice for the full suite: natively (`rustup-init.exe` plus the MSVC build
  tools) for the message-layer drivers, and inside WSL (Debian with rustup) for the S2 Connect
  drivers, because `s2energy-connection` is Unix-only. Only `$HOME/.cargo/bin/cargo` counts inside
  WSL. A distribution's own cargo is not looked for, and Debian 13's is older than the Rust 1.88
  the lock file wants.
- The "s2-rust client → WWCP server" tests also need the Windows firewall to admit the test host
  from the WSL network.
- Warnings are errors, here and in WWCP_S2.

## Submodules and CI

- Commit and push a submodule first, then move the pin here. A pin to a commit that was not
  pushed breaks every other checkout.
- WWCP_S2 pins its siblings itself, in `libs/WWCP_S2/.github/pins.env`. Keep those equal to the
  pins here, and update the "State on" line of FINDINGS.md with them.
- A new `[S2C]` test in WWCP_S2 changes its generated CONFORMANCE.md: run
  `ConformanceDocument_MatchesTheTests` with `S2_UPDATE_CONFORMANCE=1` and review the diff.
- The three workflows answer three questions, keep them apart: `ci.yml` gates against the pins on
  Debian 13 and Windows, `nightly.yml` repeats the pinned suite, `upstream-drift.yml` moves the
  submodules to their upstream branches first. The drift workflow opens, rewrites and closes the
  issue "Upstream drift is red" itself, so do not edit it by hand.
- A new sibling dependency of Hermod or Styx has to become a submodule here and a pinned sibling
  checkout in the workflows of WWCP_S2.

## Style

Follow the code around you: framework type names (`String`, `Int32`, `Boolean`), aligned columns,
`#region` blocks, parameters of public members in PascalCase, XML documentation that explains the
why. New files start with the AGPL header of the existing ones.

## Prepare the change

- Add a test that fails without the change, and see it fail.
- Update what the change makes wrong: FINDINGS.md, the matrix in README.md, the test counts above,
  and CHANGELOG.md in WWCP_S2.
- Stage files by name. Do not commit or push without being asked to.
- State which checks you ran, with the numbers, and which you left out.
