# Daily ACI report: 2026-12-09

## DRIFT DETECTED | BROKEN RELATIONS FOUND

- Generated: 2026-12-09 08:35:14 AEDT
- Overall status: `attention`

## 1. Drift (baseline vs live)

**DRIFT DETECTED - tests 38/129 passed, 91 failed; 489 added, 91 removed**

Details: `drift/drift-summary.md`

## 2. Tenant logical integrity (tenant -> VRF -> BD -> EPG -> contract)

**BROKEN RELATIONS FOUND - 20 broken, 71 warnings (11 of 27 tenants broken: LAB-IAC-VLANREUSE, LAB-IAC-VMM, MUNSUR-AVAYA-APP, PROD, SHRD, STAG, SnV, TEST, common, infra, oneaciapp)**

| Tenant | Baseline | Broken | Warn | Score | Status |
|---|---|---:|---:|---:|---|
| common | yes | 1 | 6 | 72 | BROKEN |
| hacki | NEW | 0 | 2 | 94 | WARN |
| hocine | NEW | 0 | 1 | 97 | WARN |
| hocine_Tenant | NEW | 0 | 1 | 97 | WARN |
| infra | yes | 1 | 0 | 90 | BROKEN |
| KPMG-TENANT | NEW | 0 | 4 | 88 | WARN |
| LAB-IAC-USEG | NEW | 0 | 4 | 88 | WARN |
| LAB-IAC-VLANREUSE | NEW | 1 | 2 | 84 | BROKEN |
| LAB-IAC-VMM | NEW | 2 | 2 | 74 | BROKEN |
| mgmt | yes | 0 | 3 | 91 | WARN |
| MUNSUR-AVAYA-APP | NEW | 2 | 2 | 74 | BROKEN |
| NAC_LAB_TENANT | NEW | 0 | 3 | 91 | WARN |
| oneaciapp | yes | 1 | 1 | 87 | BROKEN |
| PROD | NEW | 2 | 4 | 68 | BROKEN |
| prod | yes | 0 | 1 | 97 | WARN |
| RAD-TN | NEW | 0 | 1 | 97 | WARN |
| SHRD | NEW | 2 | 4 | 68 | BROKEN |
| SnV | yes | 4 | 9 | 33 | BROKEN |
| STAG | NEW | 2 | 4 | 68 | BROKEN |
| Steve-NetCentric | NEW | 0 | 4 | 88 | WARN |
| Tenant_Account | NEW | 0 | 2 | 94 | WARN |
| TEST | yes | 2 | 4 | 68 | BROKEN |
| test | NEW | 0 | 1 | 97 | WARN |
| test-b | NEW | 0 | 2 | 94 | WARN |
| test_surya | NEW | 0 | 1 | 97 | WARN |
| TF_LAB_SAMAN | NEW | 0 | 2 | 94 | WARN |
| Ujwal_Tenants | NEW | 0 | 1 | 97 | WARN |

Details: `integrity/integrity-summary.md`
