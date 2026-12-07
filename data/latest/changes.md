# Changes since previous morning (2026-12-07-0830 -> 2026-12-08-0832)

Previous snapshot 2026-12-07 08:31:30 AEDT; current snapshot 2026-12-08 08:32:50 AEDT.

| Tests | Prev | Now | Delta |
|---|---:|---:|---:|
| integrity total | 157 | 210 | +53 |
| integrity passed | 150 | 167 | +17 |
| integrity failed | 7 | 43 | +36 |
| drift total | 129 | 129 | +0 |
| drift passed | 46 | 42 | -4 |
| drift failed | 83 | 87 | +4 |

Tenants: 22 -> 30; broken 7 -> 12
- added: hubv2-sim-external_Tn, hubv2-sim-internal_Tn, IKUSI-HMFW-SHIELD, Steve-NetCentric, Tenant_Account, test, Ujwal_Tenants, ULISE
- removed: none
- newly broken: infra, oneaciapp, IKUSI-HMFW-SHIELD (new), Steve-NetCentric (new), ULISE (new)
- fixed: none

Broken relations: 35 -> 98
- ADDED IKUSI-HMFW-SHIELD | Contract without subjects | `uni/tn-IKUSI-HMFW-SHIELD/brc-CONTRACT-REDIRECT-TO-HMFW-TALOS` | Contract has no subject, so it permits nothing.
- ADDED Steve-NetCentric | Major fault F3083 | `uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN10-EPG/cep-42:AD:BD:C4:00:00/ip-[10.193.101.31]` | In Tenant Steve-NetCentric, 10.193.101.31 is detected on multiple MACs (Context: 2818049. First 3 fvCEps: uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN20-EPG/cep-42:AD:BD:C4:00:00; uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN10-EPG/cep-42:AD:BD:C4:00:00;). This can happen when different
- ADDED Steve-NetCentric | Major fault F3083 | `uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN10-EPG/cep-42:AD:BD:C4:00:00/ip-[2222::65:1f]` | In Tenant Steve-NetCentric, 2222::65:1f is detected on multiple MACs (Context: 2818049. First 3 fvCEps: uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN20-EPG/cep-42:AD:BD:C4:00:00; uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN10-EPG/cep-42:AD:BD:C4:00:00;). This can happen when different M
- ADDED Steve-NetCentric | Major fault F3083 | `uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN10-EPG/cep-42:BD:BD:C4:00:00/ip-[10.193.101.32]` | In Tenant Steve-NetCentric, 10.193.101.32 is detected on multiple MACs (Context: 2818049. First 3 fvCEps: uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN10-EPG/cep-42:BD:BD:C4:00:00; uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN20-EPG/cep-42:BD:BD:C4:00:00;). This can happen when different
- ADDED Steve-NetCentric | Major fault F3083 | `uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN10-EPG/cep-42:BD:BD:C4:00:00/ip-[2222::65:20]` | In Tenant Steve-NetCentric, 2222::65:20 is detected on multiple MACs (Context: 2818049. First 3 fvCEps: uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN10-EPG/cep-42:BD:BD:C4:00:00; uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN20-EPG/cep-42:BD:BD:C4:00:00;). This can happen when different M
- ADDED Steve-NetCentric | Major fault F3083 | `uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN20-EPG/cep-42:AD:BD:C4:00:00/ip-[10.193.101.31]` | In Tenant Steve-NetCentric, 10.193.101.31 is detected on multiple MACs (Context: 2818049. First 3 fvCEps: uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN20-EPG/cep-42:AD:BD:C4:00:00; uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN10-EPG/cep-42:AD:BD:C4:00:00;). This can happen when different
- ADDED Steve-NetCentric | Major fault F3083 | `uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN20-EPG/cep-42:AD:BD:C4:00:00/ip-[2222::65:1f]` | In Tenant Steve-NetCentric, 2222::65:1f is detected on multiple MACs (Context: 2818049. First 3 fvCEps: uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN20-EPG/cep-42:AD:BD:C4:00:00; uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN10-EPG/cep-42:AD:BD:C4:00:00;). This can happen when different M
- ADDED Steve-NetCentric | Major fault F3083 | `uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN20-EPG/cep-42:BD:BD:C4:00:00/ip-[10.193.101.32]` | In Tenant Steve-NetCentric, 10.193.101.32 is detected on multiple MACs (Context: 2818049. First 3 fvCEps: uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN10-EPG/cep-42:BD:BD:C4:00:00; uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN20-EPG/cep-42:BD:BD:C4:00:00;). This can happen when different
- ADDED Steve-NetCentric | Major fault F3083 | `uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN20-EPG/cep-42:BD:BD:C4:00:00/ip-[2222::65:20]` | In Tenant Steve-NetCentric, 2222::65:20 is detected on multiple MACs (Context: 2818049. First 3 fvCEps: uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN10-EPG/cep-42:BD:BD:C4:00:00; uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN20-EPG/cep-42:BD:BD:C4:00:00;). This can happen when different M
- ADDED Steve-NetCentric | Major fault F3083 | `uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN30-EPG/cep-42:AD:BD:C4:00:00/ip-[10.193.101.31]` | In Tenant Steve-NetCentric, 10.193.101.31 is detected on multiple MACs (Context: 2818049. First 3 fvCEps: uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN20-EPG/cep-42:AD:BD:C4:00:00; uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN10-EPG/cep-42:AD:BD:C4:00:00;). This can happen when different
- ADDED Steve-NetCentric | Major fault F3083 | `uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN30-EPG/cep-42:AD:BD:C4:00:00/ip-[2222::65:1f]` | In Tenant Steve-NetCentric, 2222::65:1f is detected on multiple MACs (Context: 2818049. First 3 fvCEps: uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN20-EPG/cep-42:AD:BD:C4:00:00; uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN10-EPG/cep-42:AD:BD:C4:00:00;). This can happen when different M
- ADDED Steve-NetCentric | Major fault F3083 | `uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN30-EPG/cep-42:BD:BD:C4:00:00/ip-[10.193.101.32]` | In Tenant Steve-NetCentric, 10.193.101.32 is detected on multiple MACs (Context: 2818049. First 3 fvCEps: uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN10-EPG/cep-42:BD:BD:C4:00:00; uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN20-EPG/cep-42:BD:BD:C4:00:00;). This can happen when different
- ADDED Steve-NetCentric | Major fault F3083 | `uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN30-EPG/cep-42:BD:BD:C4:00:00/ip-[2222::65:20]` | In Tenant Steve-NetCentric, 2222::65:20 is detected on multiple MACs (Context: 2818049. First 3 fvCEps: uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN10-EPG/cep-42:BD:BD:C4:00:00; uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN20-EPG/cep-42:BD:BD:C4:00:00;). This can happen when different M
- ADDED ULISE | BD VRF missing-target | `uni/tn-ULISE/BD-BD_01` | BD points to VRF 'vrf1' which does not exist in tenant ULISE or in tenant common (state missing-target). The BD and every EPG in it cannot be deployed.
- ADDED ULISE | BD VRF missing-target | `uni/tn-ULISE/BD-BD_02` | BD points to VRF 'vrf1' which does not exist in tenant ULISE or in tenant common (state missing-target). The BD and every EPG in it cannot be deployed.
- ADDED ULISE | BD VRF missing-target | `uni/tn-ULISE/BD-BD_03` | BD points to VRF 'vrf1' which does not exist in tenant ULISE or in tenant common (state missing-target). The BD and every EPG in it cannot be deployed.
- ADDED ULISE | BD VRF missing-target | `uni/tn-ULISE/BD-BD_04` | BD points to VRF 'vrf1' which does not exist in tenant ULISE or in tenant common (state missing-target). The BD and every EPG in it cannot be deployed.
- ADDED ULISE | BD VRF missing-target | `uni/tn-ULISE/BD-BD_05` | BD points to VRF 'vrf1' which does not exist in tenant ULISE or in tenant common (state missing-target). The BD and every EPG in it cannot be deployed.
- ADDED ULISE | BD VRF missing-target | `uni/tn-ULISE/BD-BD_06` | BD points to VRF 'vrf1' which does not exist in tenant ULISE or in tenant common (state missing-target). The BD and every EPG in it cannot be deployed.
- ADDED ULISE | BD VRF missing-target | `uni/tn-ULISE/BD-BD_07` | BD points to VRF 'vrf1' which does not exist in tenant ULISE or in tenant common (state missing-target). The BD and every EPG in it cannot be deployed.
- ADDED ULISE | BD VRF missing-target | `uni/tn-ULISE/BD-BD_08` | BD points to VRF 'vrf1' which does not exist in tenant ULISE or in tenant common (state missing-target). The BD and every EPG in it cannot be deployed.
- ADDED ULISE | BD VRF missing-target | `uni/tn-ULISE/BD-BD_10` | BD points to VRF 'vrf1' which does not exist in tenant ULISE or in tenant common (state missing-target). The BD and every EPG in it cannot be deployed.
- ADDED ULISE | BD VRF missing-target | `uni/tn-ULISE/BD-BD_11` | BD points to VRF 'vrf1' which does not exist in tenant ULISE or in tenant common (state missing-target). The BD and every EPG in it cannot be deployed.
- ADDED ULISE | BD VRF missing-target | `uni/tn-ULISE/BD-BD_12` | BD points to VRF 'vrf1' which does not exist in tenant ULISE or in tenant common (state missing-target). The BD and every EPG in it cannot be deployed.
- ADDED ULISE | BD VRF missing-target | `uni/tn-ULISE/BD-BD_13` | BD points to VRF 'vrf1' which does not exist in tenant ULISE or in tenant common (state missing-target). The BD and every EPG in it cannot be deployed.
- ADDED ULISE | BD VRF missing-target | `uni/tn-ULISE/BD-BD_14` | BD points to VRF 'vrf1' which does not exist in tenant ULISE or in tenant common (state missing-target). The BD and every EPG in it cannot be deployed.
- ADDED ULISE | BD VRF missing-target | `uni/tn-ULISE/BD-BD_15` | BD points to VRF 'vrf1' which does not exist in tenant ULISE or in tenant common (state missing-target). The BD and every EPG in it cannot be deployed.
- ADDED ULISE | EPG BD missing-target | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_09_A` | EPG points to BD 'BD_09' which does not exist (state missing-target).
- ADDED ULISE | EPG BD missing-target | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_09_B` | EPG points to BD 'BD_09' which does not exist (state missing-target).
- ADDED ULISE | EPG chain broken (BD has no VRF) | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_01_A` | EPG -> tn-ULISE/BD-BD_01 resolves, but that BD's VRF 'vrf1' is missing, so the EPG cannot be deployed (APIC fault F0523 'Context Not present').
- ADDED ULISE | EPG chain broken (BD has no VRF) | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_02_A_A` | EPG -> tn-ULISE/BD-BD_02 resolves, but that BD's VRF 'vrf1' is missing, so the EPG cannot be deployed (APIC fault F0523 'Context Not present').
- ADDED ULISE | EPG chain broken (BD has no VRF) | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_03_A` | EPG -> tn-ULISE/BD-BD_03 resolves, but that BD's VRF 'vrf1' is missing, so the EPG cannot be deployed (APIC fault F0523 'Context Not present').
- ADDED ULISE | EPG chain broken (BD has no VRF) | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_03_B` | EPG -> tn-ULISE/BD-BD_03 resolves, but that BD's VRF 'vrf1' is missing, so the EPG cannot be deployed (APIC fault F0523 'Context Not present').
- ADDED ULISE | EPG chain broken (BD has no VRF) | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_04_A` | EPG -> tn-ULISE/BD-BD_04 resolves, but that BD's VRF 'vrf1' is missing, so the EPG cannot be deployed (APIC fault F0523 'Context Not present').
- ADDED ULISE | EPG chain broken (BD has no VRF) | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_05_A` | EPG -> tn-ULISE/BD-BD_05 resolves, but that BD's VRF 'vrf1' is missing, so the EPG cannot be deployed (APIC fault F0523 'Context Not present').
- ADDED ULISE | EPG chain broken (BD has no VRF) | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_06_A` | EPG -> tn-ULISE/BD-BD_06 resolves, but that BD's VRF 'vrf1' is missing, so the EPG cannot be deployed (APIC fault F0523 'Context Not present').
- ADDED ULISE | EPG chain broken (BD has no VRF) | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_07_A` | EPG -> tn-ULISE/BD-BD_07 resolves, but that BD's VRF 'vrf1' is missing, so the EPG cannot be deployed (APIC fault F0523 'Context Not present').
- ADDED ULISE | EPG chain broken (BD has no VRF) | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_08_A` | EPG -> tn-ULISE/BD-BD_08 resolves, but that BD's VRF 'vrf1' is missing, so the EPG cannot be deployed (APIC fault F0523 'Context Not present').
- ADDED ULISE | EPG chain broken (BD has no VRF) | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_10_A` | EPG -> tn-ULISE/BD-BD_10 resolves, but that BD's VRF 'vrf1' is missing, so the EPG cannot be deployed (APIC fault F0523 'Context Not present').
- ADDED ULISE | EPG chain broken (BD has no VRF) | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_11_A` | EPG -> tn-ULISE/BD-BD_11 resolves, but that BD's VRF 'vrf1' is missing, so the EPG cannot be deployed (APIC fault F0523 'Context Not present').
- ADDED ULISE | EPG chain broken (BD has no VRF) | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_12_A` | EPG -> tn-ULISE/BD-BD_12 resolves, but that BD's VRF 'vrf1' is missing, so the EPG cannot be deployed (APIC fault F0523 'Context Not present').
- ADDED ULISE | EPG chain broken (BD has no VRF) | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_13_A` | EPG -> tn-ULISE/BD-BD_13 resolves, but that BD's VRF 'vrf1' is missing, so the EPG cannot be deployed (APIC fault F0523 'Context Not present').
- ADDED ULISE | EPG chain broken (BD has no VRF) | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_14_A` | EPG -> tn-ULISE/BD-BD_14 resolves, but that BD's VRF 'vrf1' is missing, so the EPG cannot be deployed (APIC fault F0523 'Context Not present').
- ADDED ULISE | EPG chain broken (BD has no VRF) | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_15_A` | EPG -> tn-ULISE/BD-BD_15 resolves, but that BD's VRF 'vrf1' is missing, so the EPG cannot be deployed (APIC fault F0523 'Context Not present').
- ADDED ULISE | EPG domain missing-target | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_01_A` | Domain uni/phys-ULISE_PHYS_DOMAIN does not exist (state missing-target).
- ADDED ULISE | EPG domain missing-target | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_02_A_A` | Domain uni/phys-ULISE_PHYS_DOMAIN does not exist (state missing-target).
- ADDED ULISE | EPG domain missing-target | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_03_A` | Domain uni/phys-ULISE_PHYS_DOMAIN does not exist (state missing-target).
- ADDED ULISE | EPG domain missing-target | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_03_B` | Domain uni/phys-ULISE_PHYS_DOMAIN does not exist (state missing-target).
- ADDED ULISE | EPG domain missing-target | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_04_A` | Domain uni/phys-ULISE_PHYS_DOMAIN does not exist (state missing-target).
- ADDED ULISE | EPG domain missing-target | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_05_A` | Domain uni/phys-ULISE_PHYS_DOMAIN does not exist (state missing-target).
- ADDED ULISE | EPG domain missing-target | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_06_A` | Domain uni/phys-ULISE_PHYS_DOMAIN does not exist (state missing-target).
- ADDED ULISE | EPG domain missing-target | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_07_A` | Domain uni/phys-ULISE_PHYS_DOMAIN does not exist (state missing-target).
- ADDED ULISE | EPG domain missing-target | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_08_A` | Domain uni/phys-ULISE_PHYS_DOMAIN does not exist (state missing-target).
- ADDED ULISE | EPG domain missing-target | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_09_A` | Domain uni/phys-ULISE_PHYS_DOMAIN does not exist (state missing-target).
- ADDED ULISE | EPG domain missing-target | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_09_B` | Domain uni/phys-ULISE_PHYS_DOMAIN does not exist (state missing-target).
- ADDED ULISE | EPG domain missing-target | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_10_A` | Domain uni/phys-ULISE_PHYS_DOMAIN does not exist (state missing-target).
- ADDED ULISE | EPG domain missing-target | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_11_A` | Domain uni/phys-ULISE_PHYS_DOMAIN does not exist (state missing-target).
- ADDED ULISE | EPG domain missing-target | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_12_A` | Domain uni/phys-ULISE_PHYS_DOMAIN does not exist (state missing-target).
- ADDED ULISE | EPG domain missing-target | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_13_A` | Domain uni/phys-ULISE_PHYS_DOMAIN does not exist (state missing-target).
- ADDED ULISE | EPG domain missing-target | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_14_A` | Domain uni/phys-ULISE_PHYS_DOMAIN does not exist (state missing-target).
- ADDED ULISE | EPG domain missing-target | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_15_A` | Domain uni/phys-ULISE_PHYS_DOMAIN does not exist (state missing-target).
- ADDED infra | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-infra/out-test/instP-test_mplsInstP` | Configuration failed for uni/tn-infra/out-test/instP-test_mplsInstP node 101 eth1/15 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name RAD-DPC;
- ADDED oneaciapp | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-oneaciapp/ap-oneaciapp/epg-oneaciapp` | Configuration failed for uni/tn-oneaciapp/ap-oneaciapp/epg-oneaciapp due to VRF Not Present, debug message: 

New critical faults:
- F0467 infra `uni/tn-infra/out-test/instP-test_mplsInstP`: Configuration failed for uni/tn-infra/out-test/instP-test_mplsInstP node 101 eth1/15 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name RAD-DPC;
- F0467 oneaciapp `uni/tn-oneaciapp/ap-oneaciapp/epg-oneaciapp`: Configuration failed for uni/tn-oneaciapp/ap-oneaciapp/epg-oneaciapp due to VRF Not Present, debug message: 

| Drift type | Baseline | Prev | Now | Delta | +vs baseline | -vs baseline |
|---|---:|---:|---:|---:|---:|---:|
| Tenant | 16 | 22 | 30 | +8 | 23 | 9 |
| VRF | 18 | 24 | 39 | +15 | 31 | 10 |
| BD | 23 | 31 | 50 | +19 | 44 | 17 |
| Subnet (BD) | 23 | 27 | 31 | +4 | 27 | 19 |
| AP | 16 | 25 | 30 | +5 | 23 | 9 |
| EPG | 33 | 40 | 59 | +19 | 49 | 23 |
