# Windows Server QE Validation Lab

[![Windows Server QE CI](https://github.com/M4n0sCyb3r/windows-server-qe-validation-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/M4n0sCyb3r/windows-server-qe-validation-lab/actions/workflows/ci.yml)

Automated, read-only checks that compare two Windows servers against a recorded baseline and report collected validation results as evidence. Built with Ansible, PowerShell, Python and Bash in a personal Hyper-V lab.

**Latest recorded lab run (October 23, 2026):** DC01 34 of 34 and SRV01 30 of 30 checks passed. The offline test harness passed 24 of 24.

## What it checks

| Area | DC01 domain controller | SRV01 member server |
|---|:---:|:---:|
| **Security settings** | | |
| Microsoft Defender protection | | ✓ |
| Advanced audit policy | ✓ | ✓ |
| Password and lockout policy | ✓ | ✓ |
| User rights assignment | ✓ | ✓ |
| Administrators group members | ✓ | ✓ |
| Built-in account state | ✓ | ✓ |
| Security options (LAN Manager level, anonymous access) | ✓ | ✓ |
| Domain firewall profile | ✓ | ✓ |
| SMB signing | ✓ | |
| WinRM Basic authentication disabled | ✓ | |
| **Server health** | | |
| Services, features and DNS client | ✓ | ✓ |
| Identity, network and time sync | ✓ | ✓ |
| Event log settings and recent errors | ✓ | ✓ |
| Installed hotfix inventory and reboot indicators | ✓ | ✓ |
| Scheduled task state | ✓ | ✓ |
| Required files and content | ✓ | |

## How it works

```text
Baseline (YAML) -> collect actual state (PowerShell over WinRM) -> compare -> PASS / FAIL -> JSON evidence -> Python report -> exit code
```

| Exit code | Meaning |
|---|---|
| `0` | Every check passed |
| `1` | At least one check failed |
| `2` | The run or its evidence is unusable, so there is no verdict |

Code 2 matters most. Missing or malformed evidence is never reported as a pass.

## A bug this lab caught in itself

A test script raised the System event log from 20 MB to 64 MB, and the suite still passed. The script wrote the size through the older Windows interface, while the check read it through the newer one.

[Pull request 33](https://github.com/M4n0sCyb3r/windows-server-qe-validation-lab/pull/33) fixed it. The check now reads the size three ways and saves its evidence before judging it. The same bad script was then run again and caught. The full story is in [Command Center](https://github.com/M4n0sCyb3r/command-center).

## Testing the tests

- **Negative suites** use deliberately wrong expectations to prove that failures are detected.
- **Harness tests** feed the reporters missing, malformed and incomplete evidence.
- **CI** runs syntax checks and the harness on every push. It has no access to the servers, so a green badge does not mean the lab was re-tested.

## Run it

You need an Ansible controller, two Windows targets reachable over WinRM, and a local vault file based on `inventory/group_vars/windows.example.yml`.

```bash
./scripts/run-ci-checks.sh                  # offline, no servers needed
./scripts/run-infrastructure-validation.sh  # both servers
./scripts/run-qe-validation.sh              # DC01 only
./scripts/run-srv01-validation.sh           # SRV01 only
```

## Repository layout

| Path | Contents |
|---|---|
| `playbooks/` | Validation suites, negative suites and `tasks/`, one file per check area |
| `vars/` | Baselines for each server |
| `scripts/` | Run scripts, Python reporters and harness tests |
| `tests/` | Fixtures and regression playbooks |

## Limits

- **It measures drift, not hardening.** The baselines record how this lab is configured. They are not CIS or Microsoft recommendations, and some settings are weaker than those guides advise.
- It sees only what the baseline lists. A failed assertion can stop a run before all requested scopes complete.
- The suite uses a lab administrator account over WinRM on an isolated network. That is not a production design.
- Everything here is a personal lab. It contains no employer systems or data.
