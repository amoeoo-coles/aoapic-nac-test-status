# Daily ACI report: 2026-12-06

## DRIFT DETECTED | BROKEN RELATIONS FOUND

- Generated: 2026-12-06 08:32:29 AEDT
- Overall status: `attention`

## 1. Drift (baseline vs live)

**DRIFT DETECTED - tests 45/129 passed, 84 failed; 4 added, 84 removed**

Details: `drift/drift-summary.md`

## 2. Tenant logical integrity (tenant -> VRF -> BD -> EPG -> contract)

**BROKEN RELATIONS FOUND - 4 broken, 5 warnings (1 of 7 tenants broken: SnV)**

| Tenant | Baseline | Broken | Warn | Score | Status |
|---|---|---:|---:|---:|---|
| common | yes | 0 | 0 | 100 | HEALTHY |
| DevNetty_byJaime | NEW | 0 | 1 | 97 | WARN |
| Heroes | yes | 0 | 0 | 100 | HEALTHY |
| infra | yes | 0 | 0 | 100 | HEALTHY |
| mgmt | yes | 0 | 2 | 94 | WARN |
| oneaciapp | yes | 0 | 1 | 97 | WARN |
| SnV | yes | 4 | 1 | 57 | BROKEN |

Details: `integrity/integrity-summary.md`
