# Windows Server QE Validation Lab

[![Offline QE Checks](https://github.com/M4n0sCyb3r/windows-server-qe-validation-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/M4n0sCyb3r/windows-server-qe-validation-lab/actions/workflows/ci.yml)

A personal Hyper-V lab for Windows Server quality engineering. It compares a domain controller and a member server against role-specific baselines, captures expected and observed state as JSON, and returns an exit code that distinguishes a configuration mismatch from a workflow or evidence error.

## Architecture

| Component | Role |
| --- | --- |
| **DC01** | Windows Server domain controller running AD DS and DNS, with its own [baseline](vars/dc01-baseline.yml) and [validation suite](playbooks/dc01-validation-suite.yml). |
| **SRV01** | Domain-joined Windows Server member server, with its own [baseline](vars/srv01-baseline.yml) and [validation suite](playbooks/srv01-validation-suite.yml). |
| **Ubuntu on WSL** | Ansible connects to the lab VMs over WinRM and runs PowerShell collectors. YAML baselines define the expected state, and Ansible records assertions and exports JSON on the control node. |
| **Reporting** | Bash runs preflight and the host suites. Python validates and summarizes the [host evidence](scripts/qe_report.py) and [combined infrastructure evidence](scripts/infrastructure_report.py). |

The collectors inspect Windows configuration without applying the baseline. Tasks that export security policy use temporary files. The repository separates [inventory](inventory/), [baseline variables](vars/), [playbooks and reusable tasks](playbooks/), [workflow and reporting scripts](scripts/), and [tests and fixtures](tests/).

## Validation coverage

| Area | Checks in the host suites |
| --- | --- |
| Identity and networking | Hostname, domain membership and role, Windows Time synchronization, IPv4 and DNS client configuration. |
| Services and roles | Required services, service state and startup mode, and role-specific Windows features. |
| Firewall and security policy | Windows Firewall Domain profile enabled state, account and lockout policy, role-aware Administrators membership, built-in account state, User Rights Assignment, selected Advanced Audit Policy subcategories, and selected Security Options. |
| Event logs and operational health | System log configuration, recent Critical and Error events, installed hotfix and OS build evidence, reboot indicators, and scheduled task configuration. System log size is compared against the baseline using the modern API, classic API, and registry. [Event log change](https://github.com/M4n0sCyb3r/windows-server-qe-validation-lab/pull/33) |
| Role-specific checks | DC01 adds SMB signing registry, WinRM Basic authentication, and required file and hosts-file content checks. SRV01 adds Microsoft Defender health and preference checks. |

The host suites support tags such as `firewall`, `eventlog`, and `userrights` for targeted validation. A tagged run reports evidence for the requested scope. The firewall check covers the profile's enabled state.

## Run the lab

Use Bash, Python 3 (available as `python`), Ansible with the `ansible.windows` collection, and Python WinRM support on the control node. Use isolated Windows lab VMs reachable over WinRM with an account that can read the configurations under test.

1. Adapt [the inventory](inventory/hosts.yml) and host baselines to your lab. The sample inventory uses WinRM with NTLM.
2. Use [the vault template](inventory/group_vars/windows.example.yml) to create an encrypted `inventory/group_vars/windows.yml` with your local lab credentials. Git ignores this file.
3. From the repository root, create the local reports directory and run the full workflow.

```bash
mkdir -p reports
./scripts/run-infrastructure-validation.sh
```

Preflight checks the inventory, local vault, and reachability of both hosts. The workflow then runs both host suites and summarizes their fresh reports. For a single host, use `./scripts/run-qe-validation.sh` for DC01 or `./scripts/run-srv01-validation.sh` for SRV01.

[Controlled negative scenarios](playbooks/) change expected values to exercise failure detection. The [infrastructure negative test](scripts/run-infrastructure-negative-test.sh) exits successfully when DC01 passes and SRV01 produces the expected structured failure. A [missing-report test](scripts/run-qe-missing-report-test.sh) exercises the evidence-error path.

### Pester service validation

The [Pester suite](tests/pester/SRV01.Services.Tests.ps1) checks whether the WinRM service exists on SRV01 and whether it is running when present. It has its own playbook and reporter. Install a compatible Pester module on SRV01 that supports the [collector's](scripts/Invoke-PesterQe.ps1) `Invoke-Pester -Script -PassThru` arguments and `TestResult` output.

```bash
mkdir -p reports
ansible-playbook -i inventory/hosts.yml playbooks/run-srv01-pester.yml --ask-vault-password \
  && python scripts/pester_report.py reports/srv01-pester-results.json
```

The playbook exports schema-v1 JSON with the Pester version, counts for passed, failed, skipped, and pending tests, and individual test results. This Pester report is separate from the two-host infrastructure report.

## Evidence and exit codes

The host suites write schema-v2 evidence to `reports/dc01-qe-results.json` and `reports/srv01-qe-results.json`. Each envelope records `requested_scopes`, `completed_scopes`, and a `results` array with `test`, `expected`, `actual`, and `result` fields. Where available, records preserve supporting observations such as structured System events. The host wrappers remove prior reports before starting so a stale file cannot stand in for a new run.

| Exit | Meaning in the host and infrastructure workflows |
| --- | --- |
| `0` | **PASS.** The workflow completed successfully, the requested scopes completed, and the reported checks passed. |
| `1` | **FAIL.** Trustworthy evidence records a baseline mismatch. An assertion can stop the suite before later scopes run. |
| `2` | **ERROR.** The workflow could not support a verdict. Examples include a preflight failure, missing or malformed evidence, invalid scope metadata, or incomplete coverage without a trustworthy recorded failure. |

The combined workflow gives ERROR precedence when either host or the infrastructure reporter returns an error. The reporters also accept legacy result-list fixtures, which carry individual outcomes without coverage metadata. Keep generated reports and raw lab output local. Git ignores `reports/`.

## Recorded results

| Historical result | Public evidence |
| --- | --- |
| **64/64 live infrastructure checks passed** | DC01 **34/34** and SRV01 **30/30**. The Security Options change recorded this milestone, the structured event evidence change repeated it, and the later System event log change recorded the same split. [Security Options](https://github.com/M4n0sCyb3r/windows-server-qe-validation-lab/pull/23) · [Structured events](https://github.com/M4n0sCyb3r/windows-server-qe-validation-lab/pull/24) · [Event log follow-up](https://github.com/M4n0sCyb3r/windows-server-qe-validation-lab/pull/33) |
| **24/24 local QE harness tests passed** | The Pester integration PR records 24 passed, zero failed, and a local CI exit code of 0. The harness exercises reporting and workflow behavior, including the Pester JSON reporter with fixtures. [Pester integration](https://github.com/M4n0sCyb3r/windows-server-qe-validation-lab/pull/32) |

These results describe the lab configurations and test runs recorded in the linked pull requests.

## Offline CI

The [GitHub Actions workflow](.github/workflows/ci.yml) runs on an Ubuntu runner for pushes and pull requests. It checks selected Bash scripts, Python reporters, and Ansible playbooks for syntax and runs the fixture-based harness. The badge reflects this offline job. Live Windows validation and execution of Pester tests on SRV01 require the lab. [Recorded offline run](https://github.com/M4n0sCyb3r/windows-server-qe-validation-lab/actions/runs/40006747844)
