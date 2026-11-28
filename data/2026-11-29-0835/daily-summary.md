# Daily ACI report: 2026-11-29

## DRIFT DETECTED | BROKEN RELATIONS FOUND

- Generated: 2026-11-29 08:36:00 AEDT
- Overall status: `attention`

## 1. Drift (baseline vs live)

**DRIFT DETECTED - tests 56/129 passed, 73 failed; 36 added, 73 removed**

Details: `drift/drift-summary.md`

## 2. Tenant logical integrity (tenant -> VRF -> BD -> EPG -> contract)

**BROKEN RELATIONS FOUND - 5 broken, 22 warnings (2 of 14 tenants broken: J_TEST_TENANT, SnV)**

| Tenant | Baseline | Broken | Warn | Score | Status |
|---|---|---:|---:|---:|---|
| common | yes | 0 | 0 | 100 | HEALTHY |
| cursor_tenant_10 | NEW | 0 | 0 | 100 | HEALTHY |
| Heroes | yes | 0 | 5 | 85 | WARN |
| infra | yes | 0 | 0 | 100 | HEALTHY |
| J_TEST_TENANT | NEW | 1 | 0 | 90 | BROKEN |
| mgmt | yes | 0 | 2 | 94 | WARN |
| Niyi_Lab_Tenant | NEW | 0 | 2 | 94 | WARN |
| oneaciapp | yes | 0 | 1 | 97 | WARN |
| RAD-TN | NEW | 0 | 1 | 97 | WARN |
| RJIO | NEW | 0 | 2 | 94 | WARN |
| ROR | yes | 0 | 3 | 91 | WARN |
| SnV | yes | 4 | 1 | 57 | BROKEN |
| suar | NEW | 0 | 4 | 88 | WARN |
| terraform_tenant_DT | NEW | 0 | 1 | 97 | WARN |

Details: `integrity/integrity-summary.md`
