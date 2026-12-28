# Security Policy

This repository holds tests, drivers and findings. It is not deployed anywhere, but what it finds
may be a vulnerability in software that is.

**Please do not open a public issue for a vulnerability**, and do not add its details to
`FINDINGS.md`, a test name or a pull request before it is published by the project concerned.

## Where to report

| The vulnerability is in | Report it to |
|---|---|
| WWCP S2 or this test suite | **github@graphdefined.com**, see also the [security policy of WWCP S2](https://github.com/OpenChargingCloud/WWCP_S2/blob/master/SECURITY.md) |
| A reference implementation or library under `libs/` | The project concerned: as its security policy asks or, where it has none, privately to its maintainers. For the S2 CEM library of ElaadNL that is **security@elaad.nl** |
| The S2 JSON or S2 Connect specification | The [S2 standard](https://github.com/flexiblepower) project, privately, and us as well when WWCP S2 follows the text in question |

If you are not sure where it belongs, send it to github@graphdefined.com. Please remove or replace
all tokens and secrets in traces and logs.

## Findings of this suite

Interoperability differences are public in [FINDINGS.md](FINDINGS.md). A finding with a security
impact goes to the project concerned first, and its details are published here only once that
project has fixed or published it.
