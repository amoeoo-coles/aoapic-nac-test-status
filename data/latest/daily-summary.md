# Daily ACI report: 2026-11-22

## DRIFT DETECTED | BROKEN RELATIONS FOUND

- Generated: 2026-11-22 09:25:24 AEDT
- Overall status: `attention`

## 1. Drift (baseline vs live)

**DRIFT DETECTED - tests 56/129 passed, 73 failed; 84 added, 73 removed**

Details: `drift/drift-summary.md`

## 2. Tenant logical integrity (tenant -> VRF -> BD -> EPG -> contract)

**BROKEN RELATIONS FOUND - 25 broken, 50 warnings (8 of 21 tenants broken: Common, DEV, Heroes, LAB-ACI, My-Lab-1, NKN-IT, PROD, SnV)**

| Tenant | Baseline | Broken | Warn | Score | Status |
|---|---|---:|---:|---:|---|
| CCC-IT | NEW | 0 | 1 | 97 | WARN |
| common | yes | 0 | 3 | 91 | WARN |
| Common | NEW | 1 | 1 | 87 | BROKEN |
| CORDELLISSIMO_NETLAB_Tenant | NEW | 0 | 1 | 97 | WARN |
| Demo1 | NEW | 0 | 1 | 97 | WARN |
| DEV | NEW | 2 | 1 | 77 | BROKEN |
| Heroes | yes | 4 | 0 | 60 | BROKEN |
| hocine_VRF | NEW | 0 | 1 | 97 | WARN |
| infra | yes | 0 | 0 | 100 | HEALTHY |
| JaimeTenant | NEW | 0 | 17 | 49 | WARN |
| LAB-ACI | NEW | 1 | 6 | 72 | BROKEN |
| mgmt | yes | 0 | 2 | 94 | WARN |
| My-Lab-1 | NEW | 2 | 1 | 77 | BROKEN |
| NKN-IT | NEW | 5 | 4 | 38 | BROKEN |
| oneaciapp | yes | 0 | 1 | 97 | WARN |
| PROD | NEW | 2 | 3 | 71 | BROKEN |
| python3--303 | NEW | 0 | 1 | 97 | WARN |
| ROR | yes | 0 | 4 | 88 | WARN |
| SnV | yes | 8 | 1 | 17 | BROKEN |
| TN_TESTE | NEW | 0 | 0 | 100 | HEALTHY |
| ULISE | NEW | 0 | 1 | 97 | WARN |

Details: `integrity/integrity-summary.md`
