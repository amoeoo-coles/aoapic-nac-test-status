# Changes since previous morning (2026-11-22-0924 -> 2026-11-28-1103)

Previous snapshot 2026-11-22 09:25:11 AEDT; current snapshot 2026-11-28 11:03:15 AEDT.

| Tests | Prev | Now | Delta |
|---|---:|---:|---:|
| integrity total | 130 | 71 | -59 |
| integrity passed | 117 | 70 | -47 |
| integrity failed | 13 | 1 | -12 |
| drift total | 129 | 129 | +0 |
| drift passed | 56 | 56 | +0 |
| drift failed | 73 | 73 | +0 |

Tenants: 21 -> 10; broken 8 -> 1
- added: Niyi_Lab_Tenant, suar, terraform_tenant_DT
- removed: CCC-IT, Common, CORDELLISSIMO_NETLAB_Tenant, Demo1, DEV, hocine_VRF, JaimeTenant, LAB-ACI, My-Lab-1, NKN-IT, PROD, python3--303, TN_TESTE, ULISE
- newly broken: none
- fixed: Heroes

Broken relations: 25 -> 4
- RESOLVED Common | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-Common/out-LOP` | Configuration failed for uni/tn-Common/out-LOP node 101 eth1/1 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- RESOLVED DEV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-DEV/out-DevLab` | Configuration failed for uni/tn-DEV/out-DevLab node 101 eth1/2 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- RESOLVED DEV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-DEV/out-DevTransit` | Configuration failed for uni/tn-DEV/out-DevTransit node 101 eth1/3 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- RESOLVED Heroes | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-Heroes/ap-Save_The_Planet/epg-app` | Configuration failed for uni/tn-Heroes/ap-Save_The_Planet/epg-app node 101 Heroes_FI-2B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;
- RESOLVED Heroes | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-Heroes/ap-Save_The_Planet/epg-db` | Configuration failed for uni/tn-Heroes/ap-Save_The_Planet/epg-db node 101 Heroes_FI-2B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;
- RESOLVED Heroes | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-Heroes/ap-Save_The_Planet/epg-web` | Configuration failed for uni/tn-Heroes/ap-Save_The_Planet/epg-web node 101 Heroes_FI-2A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;
- RESOLVED Heroes | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-Heroes/out-Heroes_external_corporate` | Configuration failed for uni/tn-Heroes/out-Heroes_external_corporate node 101 eth1/47 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- RESOLVED LAB-ACI | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-LAB-ACI/ap-ACI-BD1/epg-ACI-EPG1` | Configuration failed for uni/tn-LAB-ACI/ap-ACI-BD1/epg-ACI-EPG1 node 101 eth1/33 due to Invalid Path Configuration,Invalid VLAN Configuration, debug message: invalid-vlan: vlan-30 :Either the EpG is not associated with a domain or the domain does not have this vlan assigned to it;invalid-path: Eithe
- RESOLVED My-Lab-1 | Contract without subjects | `uni/tn-My-Lab-1/brc-WEB-TO-DB` | Contract has no subject, so it permits nothing.
- RESOLVED My-Lab-1 | Subject without filters | `uni/tn-My-Lab-1/brc-Web-to-DB/subj-DB-Access` | Contract subject has no filter, so it permits nothing.
- RESOLVED NKN-IT | BD VRF missing-target | `uni/tn-NKN-IT/BD-BD_IT` | BD points to VRF 'NKN-IT' which does not exist in tenant NKN-IT or in tenant common (state missing-target). The BD and every EPG in it cannot be deployed.
- RESOLVED NKN-IT | EPG chain broken (BD has no VRF) | `uni/tn-NKN-IT/ap-AP_IT/epg-EPG_APP` | EPG -> tn-NKN-IT/BD-BD_IT resolves, but that BD's VRF 'NKN-IT' is missing, so the EPG cannot be deployed (APIC fault F0523 'Context Not present').
- RESOLVED NKN-IT | EPG chain broken (BD has no VRF) | `uni/tn-NKN-IT/ap-AP_IT/epg-EPG_DB` | EPG -> tn-NKN-IT/BD-BD_IT resolves, but that BD's VRF 'NKN-IT' is missing, so the EPG cannot be deployed (APIC fault F0523 'Context Not present').
- RESOLVED NKN-IT | EPG chain broken (BD has no VRF) | `uni/tn-NKN-IT/ap-AP_IT/epg-EPG_WEB` | EPG -> tn-NKN-IT/BD-BD_IT resolves, but that BD's VRF 'NKN-IT' is missing, so the EPG cannot be deployed (APIC fault F0523 'Context Not present').
- RESOLVED NKN-IT | Subject without filters | `uni/tn-NKN-IT/brc-CON_APP_DB/subj-SUB_APP_DB` | Contract subject has no filter, so it permits nothing.
- RESOLVED PROD | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-PROD/ap-APP-PROFILE/epg-DB-EPG` | Configuration failed for uni/tn-PROD/ap-APP-PROFILE/epg-DB-EPG node 101 eth1/11 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name INT-GP-PO;
- RESOLVED PROD | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-PROD/ap-APP-PROFILE/epg-WEB-EPG` | Configuration failed for uni/tn-PROD/ap-APP-PROFILE/epg-WEB-EPG node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name INT-GP-PO;
- RESOLVED SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Chaos/epg-Database` | Configuration failed for uni/tn-SnV/ap-Chaos/epg-Database node 101 SnV_FI-1A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;
- RESOLVED SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Evolution_X/epg-Database` | Configuration failed for uni/tn-SnV/ap-Evolution_X/epg-Database node 101 SnV_FI-1A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;
- RESOLVED SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Power_Up/epg-Database` | Configuration failed for uni/tn-SnV/ap-Power_Up/epg-Database node 101 SnV_FI-1B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;
- RESOLVED SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Rescue/epg-Database` | Configuration failed for uni/tn-SnV/ap-Rescue/epg-Database node 101 SnV_FI-1B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;
- STILL BROKEN, reason changed: SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Chaos/epg-Web`
- STILL BROKEN, reason changed: SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Evolution_X/epg-Web`
- STILL BROKEN, reason changed: SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Power_Up/epg-Web`
- STILL BROKEN, reason changed: SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Rescue/epg-Web`

New critical faults:
- none

| Drift type | Baseline | Prev | Now | Delta | +vs baseline | -vs baseline |
|---|---:|---:|---:|---:|---:|---:|
| Tenant | 16 | 21 | 10 | -11 | 3 | 9 |
| VRF | 18 | 21 | 11 | -10 | 2 | 9 |
| BD | 23 | 19 | 10 | -9 | 2 | 15 |
| Subnet (BD) | 23 | 19 | 8 | -11 | 0 | 15 |
| AP | 16 | 23 | 11 | -12 | 2 | 7 |
| EPG | 33 | 37 | 19 | -18 | 4 | 18 |
