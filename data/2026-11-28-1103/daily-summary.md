# Daily ACI report: 2026-11-28

## DRIFT DETECTED | BROKEN RELATIONS FOUND

- Generated: 2026-11-28 11:03:23 AEDT
- Overall status: `attention`

## 1. Drift (baseline vs live)

**DRIFT DETECTED - tests 56/129 passed, 73 failed; 13 added, 73 removed**

Details: `drift/drift-summary.md`

## 2. Tenant logical integrity (tenant -> VRF -> BD -> EPG -> contract)

**BROKEN RELATIONS FOUND - 4 broken, 19 warnings (1 of 10 tenants broken: SnV)**

| Tenant | Baseline | Broken | Warn | Score | Status |
|---|---|---:|---:|---:|---|
| common | yes | 0 | 0 | 100 | HEALTHY |
| Heroes | yes | 0 | 5 | 85 | WARN |
| infra | yes | 0 | 0 | 100 | HEALTHY |
| mgmt | yes | 0 | 2 | 94 | WARN |
| Niyi_Lab_Tenant | NEW | 0 | 2 | 94 | WARN |
| oneaciapp | yes | 0 | 1 | 97 | WARN |
| ROR | yes | 0 | 3 | 91 | WARN |
| SnV | yes | 4 | 1 | 57 | BROKEN |
| suar | NEW | 0 | 4 | 88 | WARN |
| terraform_tenant_DT | NEW | 0 | 1 | 97 | WARN |

Details: `integrity/integrity-summary.md`
