# Daily ACI report: 2026-12-08

## DRIFT DETECTED | BROKEN RELATIONS FOUND

- Generated: 2026-12-08 08:33:53 AEDT
- Overall status: `attention`

## 1. Drift (baseline vs live)

**DRIFT DETECTED - tests 42/129 passed, 87 failed; 197 added, 87 removed**

Details: `drift/drift-summary.md`

## 2. Tenant logical integrity (tenant -> VRF -> BD -> EPG -> contract)

**BROKEN RELATIONS FOUND - 98 broken, 74 warnings (12 of 30 tenants broken: Customer, IKUSI-HMFW-SHIELD, KPMG-TENANT, LAB-IAC-VLANREUSE, LAB-IAC-VMM, MUNSUR-AVAYA-APP, SnV, Steve-NetCentric, ULISE, common, infra, oneaciapp)**

| Tenant | Baseline | Broken | Warn | Score | Status |
|---|---|---:|---:|---:|---|
| common | yes | 1 | 6 | 72 | BROKEN |
| Customer | NEW | 1 | 1 | 87 | BROKEN |
| DevNetty_byJaime | NEW | 0 | 1 | 97 | WARN |
| Heroes | yes | 0 | 1 | 97 | WARN |
| hubv2-sim-external_Tn | NEW | 0 | 7 | 79 | WARN |
| hubv2-sim-internal_Tn | NEW | 0 | 7 | 79 | WARN |
| IKUSI-HMFW-SHIELD | NEW | 1 | 1 | 87 | BROKEN |
| infra | yes | 1 | 0 | 90 | BROKEN |
| INFRAHUB-NAC | NEW | 0 | 3 | 91 | WARN |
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
| oneaciapp | yes | 1 | 1 | 87 | BROKEN |
| prod | yes | 0 | 1 | 97 | WARN |
| RAD-TN | NEW | 0 | 1 | 97 | WARN |
| SnV | yes | 4 | 1 | 57 | BROKEN |
| Steve-NetCentric | NEW | 12 | 4 | 0 | BROKEN |
| Tenant_Account | NEW | 0 | 2 | 94 | WARN |
| test | NEW | 0 | 1 | 97 | WARN |
| TF_LAB_SAMAN | NEW | 0 | 2 | 94 | WARN |
| Ujwal_Tenants | NEW | 0 | 1 | 97 | WARN |
| ULISE | NEW | 48 | 17 | 0 | BROKEN |

Details: `integrity/integrity-summary.md`
