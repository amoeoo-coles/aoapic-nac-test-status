# Changes since previous morning (2026-11-28-1103 -> 2026-11-29-0835)

Previous snapshot 2026-11-28 11:03:15 AEDT; current snapshot 2026-11-29 08:35:51 AEDT.

| Tests | Prev | Now | Delta |
|---|---:|---:|---:|
| integrity total | 71 | 96 | +25 |
| integrity passed | 70 | 94 | +24 |
| integrity failed | 1 | 2 | +1 |
| drift total | 129 | 129 | +0 |
| drift passed | 56 | 56 | +0 |
| drift failed | 73 | 73 | +0 |

Tenants: 10 -> 14; broken 1 -> 2
- added: cursor_tenant_10, J_TEST_TENANT, RAD-TN, RJIO
- removed: none
- newly broken: J_TEST_TENANT (new)
- fixed: none

Broken relations: 4 -> 5
- ADDED J_TEST_TENANT | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-J_TEST_TENANT/out-J_TEST_L3OUT` | Configuration failed for uni/tn-J_TEST_TENANT/out-J_TEST_L3OUT node 101 eth1/1 due to Interface Configured For Breakout, debug message: 

New critical faults:
- F0467 J_TEST_TENANT `uni/tn-J_TEST_TENANT/out-J_TEST_L3OUT`: Configuration failed for uni/tn-J_TEST_TENANT/out-J_TEST_L3OUT node 101 eth1/1 due to Interface Configured For Breakout, debug message: 

| Drift type | Baseline | Prev | Now | Delta | +vs baseline | -vs baseline |
|---|---:|---:|---:|---:|---:|---:|
| Tenant | 16 | 10 | 14 | +4 | 7 | 9 |
| VRF | 18 | 11 | 15 | +4 | 6 | 9 |
| BD | 23 | 10 | 14 | +4 | 6 | 15 |
| Subnet (BD) | 23 | 8 | 11 | +3 | 3 | 15 |
| AP | 16 | 11 | 14 | +3 | 5 | 7 |
| EPG | 33 | 19 | 24 | +5 | 9 | 18 |
