# Daily ACI report: 2026-12-07

## DRIFT DETECTED | BROKEN RELATIONS FOUND

- Generated: 2026-12-07 08:32:17 AEDT
- Overall status: `attention`

## 1. Drift (baseline vs live)

**DRIFT DETECTED - tests 46/129 passed, 83 failed; 123 added, 83 removed**

Details: `drift/drift-summary.md`

## 2. Tenant logical integrity (tenant -> VRF -> BD -> EPG -> contract)

**BROKEN RELATIONS FOUND - 35 broken, 27 warnings (7 of 22 tenants broken: Customer, KPMG-TENANT, LAB-IAC-VLANREUSE, LAB-IAC-VMM, MUNSUR-AVAYA-APP, SnV, common)**

| Tenant | Baseline | Broken | Warn | Score | Status |
|---|---|---:|---:|---:|---|
| common | yes | 1 | 1 | 87 | BROKEN |
| Customer | NEW | 1 | 1 | 87 | BROKEN |
| DevNetty_byJaime | NEW | 0 | 1 | 97 | WARN |
| Heroes | yes | 0 | 0 | 100 | HEALTHY |
| infra | yes | 0 | 0 | 100 | HEALTHY |
| INFRAHUB-NAC | NEW | 0 | 2 | 94 | WARN |
| KPMG-TENANT | NEW | 24 | 0 | 0 | BROKEN |
| LAB-IAC-APPS | NEW | 0 | 4 | 88 | WARN |
| LAB-IAC-CHAIN | NEW | 0 | 1 | 97 | WARN |
| LAB-IAC-ESG | NEW | 0 | 1 | 97 | WARN |
| LAB-IAC-RTCTL | NEW | 0 | 1 | 97 | WARN |
| LAB-IAC-SVC | NEW | 0 | 1 | 97 | WARN |
| LAB-IAC-USEG | NEW | 0 | 1 | 97 | WARN |
| LAB-IAC-VLANREUSE | NEW | 1 | 2 | 84 | BROKEN |
| LAB-IAC-VMM | NEW | 2 | 2 | 74 | BROKEN |
| mgmt | yes | 0 | 2 | 94 | WARN |
| MUNSUR-AVAYA-APP | NEW | 2 | 1 | 77 | BROKEN |
| oneaciapp | yes | 0 | 1 | 97 | WARN |
| prod | yes | 0 | 1 | 97 | WARN |
| RAD-TN | NEW | 0 | 1 | 97 | WARN |
| SnV | yes | 4 | 1 | 57 | BROKEN |
| TF_LAB_SAMAN | NEW | 0 | 2 | 94 | WARN |

Details: `integrity/integrity-summary.md`
