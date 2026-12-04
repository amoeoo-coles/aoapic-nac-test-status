# Daily ACI report: 2026-12-05

## DRIFT DETECTED | BROKEN RELATIONS FOUND

- Generated: 2026-12-05 08:36:58 AEDT
- Overall status: `attention`

## 1. Drift (baseline vs live)

**DRIFT DETECTED - tests 32/129 passed, 97 failed; 105 added, 83 removed**

Details: `drift/drift-summary.md`

## 2. Tenant logical integrity (tenant -> VRF -> BD -> EPG -> contract)

**BROKEN RELATIONS FOUND - 13 broken, 61 warnings (6 of 13 tenants broken: LAB-IAC-CHAIN, LAB-IAC-ESG, LAB-IAC-USEG, LAB-IAC-VLANREUSE, SnV, TEST)**

| Tenant | Baseline | Broken | Warn | Score | Status |
|---|---|---:|---:|---:|---|
| Ansible-PROD | NEW | 0 | 4 | 88 | WARN |
| Ansible-QA | NEW | 0 | 10 | 70 | WARN |
| common | yes | 0 | 0 | 100 | HEALTHY |
| Heroes | yes | 0 | 0 | 100 | HEALTHY |
| infra | yes | 0 | 0 | 100 | HEALTHY |
| LAB-IAC-CHAIN | NEW | 1 | 1 | 87 | BROKEN |
| LAB-IAC-ESG | NEW | 1 | 1 | 87 | BROKEN |
| LAB-IAC-USEG | NEW | 1 | 1 | 87 | BROKEN |
| LAB-IAC-VLANREUSE | NEW | 2 | 2 | 74 | BROKEN |
| mgmt | yes | 0 | 2 | 94 | WARN |
| oneaciapp | yes | 0 | 1 | 97 | WARN |
| SnV | yes | 4 | 1 | 57 | BROKEN |
| TEST | yes | 4 | 38 | 0 | BROKEN |

Details: `integrity/integrity-summary.md`
