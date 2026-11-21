# Changes since previous morning (2026-11-18-0725 -> 2026-11-22-0924)

Previous snapshot 2026-11-18 07:26:22 AEDT; current snapshot 2026-11-22 09:25:11 AEDT.

| Tests | Prev | Now | Delta |
|---|---:|---:|---:|
| integrity total | 173 | 130 | -43 |
| integrity passed | 164 | 117 | -47 |
| integrity failed | 9 | 13 | +4 |
| drift total | 129 | 129 | +0 |
| drift passed | 42 | 56 | +14 |
| drift failed | 87 | 73 | -14 |

Tenants: 35 -> 21; broken 7 -> 8
- added: CCC-IT, Common, CORDELLISSIMO_NETLAB_Tenant, Demo1, Heroes, hocine_VRF, JaimeTenant, LAB-ACI, My-Lab-1, NKN-IT, python3--303, TN_TESTE, ULISE
- removed: aci_p03_tenant, aci_p03_vrf, charlie_terraform, Charlie_Test_Dev, DevNetAcademy, Jacob, Koushik, KoushikM, l3out-bfd, Lab1-TN, LAB_KK, Lab_Tenant_SAMBI_MTL, PRD, Pruebas, Pune-Tenants, RB-Tenant, SCADA, Sistemas, Suresh_Tenant, Tenant_DEVOPS, TENANT_PROD, TenantPython, TenantPython2, test, test-tenant, User-Applications, XYZ
- newly broken: DEV, Common (new), Heroes (new), LAB-ACI (new), My-Lab-1 (new), NKN-IT (new)
- fixed: none

Broken relations: 18 -> 25
- ADDED Common | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-Common/out-LOP` | Configuration failed for uni/tn-Common/out-LOP node 101 eth1/1 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- ADDED DEV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-DEV/out-DevLab` | Configuration failed for uni/tn-DEV/out-DevLab node 101 eth1/2 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- ADDED DEV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-DEV/out-DevTransit` | Configuration failed for uni/tn-DEV/out-DevTransit node 101 eth1/3 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- ADDED Heroes | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-Heroes/ap-Save_The_Planet/epg-app` | Configuration failed for uni/tn-Heroes/ap-Save_The_Planet/epg-app node 101 Heroes_FI-2B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;
- ADDED Heroes | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-Heroes/ap-Save_The_Planet/epg-db` | Configuration failed for uni/tn-Heroes/ap-Save_The_Planet/epg-db node 101 Heroes_FI-2B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;
- ADDED Heroes | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-Heroes/ap-Save_The_Planet/epg-web` | Configuration failed for uni/tn-Heroes/ap-Save_The_Planet/epg-web node 101 Heroes_FI-2A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;
- ADDED Heroes | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-Heroes/out-Heroes_external_corporate` | Configuration failed for uni/tn-Heroes/out-Heroes_external_corporate node 101 eth1/47 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- ADDED LAB-ACI | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-LAB-ACI/ap-ACI-BD1/epg-ACI-EPG1` | Configuration failed for uni/tn-LAB-ACI/ap-ACI-BD1/epg-ACI-EPG1 node 101 eth1/33 due to Invalid Path Configuration,Invalid VLAN Configuration, debug message: invalid-vlan: vlan-30 :Either the EpG is not associated with a domain or the domain does not have this vlan assigned to it;invalid-path: Eithe
- ADDED My-Lab-1 | Contract without subjects | `uni/tn-My-Lab-1/brc-WEB-TO-DB` | Contract has no subject, so it permits nothing.
- ADDED My-Lab-1 | Subject without filters | `uni/tn-My-Lab-1/brc-Web-to-DB/subj-DB-Access` | Contract subject has no filter, so it permits nothing.
- ADDED NKN-IT | BD VRF missing-target | `uni/tn-NKN-IT/BD-BD_IT` | BD points to VRF 'NKN-IT' which does not exist in tenant NKN-IT or in tenant common (state missing-target). The BD and every EPG in it cannot be deployed.
- ADDED NKN-IT | EPG chain broken (BD has no VRF) | `uni/tn-NKN-IT/ap-AP_IT/epg-EPG_APP` | EPG -> tn-NKN-IT/BD-BD_IT resolves, but that BD's VRF 'NKN-IT' is missing, so the EPG cannot be deployed (APIC fault F0523 'Context Not present').
- ADDED NKN-IT | EPG chain broken (BD has no VRF) | `uni/tn-NKN-IT/ap-AP_IT/epg-EPG_DB` | EPG -> tn-NKN-IT/BD-BD_IT resolves, but that BD's VRF 'NKN-IT' is missing, so the EPG cannot be deployed (APIC fault F0523 'Context Not present').
- ADDED NKN-IT | EPG chain broken (BD has no VRF) | `uni/tn-NKN-IT/ap-AP_IT/epg-EPG_WEB` | EPG -> tn-NKN-IT/BD-BD_IT resolves, but that BD's VRF 'NKN-IT' is missing, so the EPG cannot be deployed (APIC fault F0523 'Context Not present').
- ADDED NKN-IT | Subject without filters | `uni/tn-NKN-IT/brc-CON_APP_DB/subj-SUB_APP_DB` | Contract subject has no filter, so it permits nothing.
- ADDED PROD | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-PROD/ap-APP-PROFILE/epg-WEB-EPG` | Configuration failed for uni/tn-PROD/ap-APP-PROFILE/epg-WEB-EPG node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name INT-GP-PO;
- RESOLVED PROD | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-PROD/ap-APP-PROFILE/epg-TEST-EPG` | Configuration failed for uni/tn-PROD/ap-APP-PROFILE/epg-TEST-EPG node 102 eth1/43 due to Invalid Path Configuration, debug message: invalid-path: vlan-800 :There is no domain, associated with both EPG and Port, that has required VLAN;
- RESOLVED Pune-Tenants | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-Pune-Tenants/ap-PUNE-AP/epg-PUNE-EPG` | Configuration failed for uni/tn-Pune-Tenants/ap-PUNE-AP/epg-PUNE-EPG node 101 eth1/26 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- RESOLVED RB-Tenant | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-RB-Tenant/out-RB-L3-Out` | Configuration failed for uni/tn-RB-Tenant/out-RB-L3-Out node 102 eth1/48 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- RESOLVED User-Applications | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-User-Applications/ap-Jumpbox/epg-Jumpbox` | Configuration failed for uni/tn-User-Applications/ap-Jumpbox/epg-Jumpbox node 102 eth1/7 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- RESOLVED User-Applications | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-User-Applications/ap-Wordpress-Instace1/epg-Web-Tier` | Configuration failed for uni/tn-User-Applications/ap-Wordpress-Instace1/epg-Web-Tier node 102 eth1/8 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- RESOLVED XYZ | EPG domain missing-target | `uni/tn-XYZ/ap-LEGACY-XYZ-APP/epg-LEGACY-XYZ` | Domain uni/vmmp-VMware/dom-CCIE-XYZ does not exist (state missing-target).
- RESOLVED test-tenant | Contract without subjects | `uni/tn-test-tenant/brc-consumer` | Contract has no subject, so it permits nothing.
- RESOLVED test-tenant | Contract without subjects | `uni/tn-test-tenant/brc-provider` | Contract has no subject, so it permits nothing.
- RESOLVED test-tenant | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-test-tenant/out-l3out1` | Configuration failed for uni/tn-test-tenant/out-l3out1 node 102 IPG-VPC-DEV due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- STILL BROKEN, reason changed: PROD | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-PROD/ap-APP-PROFILE/epg-DB-EPG`
- STILL BROKEN, reason changed: SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Chaos/epg-Database`
- STILL BROKEN, reason changed: SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Chaos/epg-Web`
- STILL BROKEN, reason changed: SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Evolution_X/epg-Database`
- STILL BROKEN, reason changed: SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Evolution_X/epg-Web`
- STILL BROKEN, reason changed: SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Power_Up/epg-Database`
- STILL BROKEN, reason changed: SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Power_Up/epg-Web`
- STILL BROKEN, reason changed: SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Rescue/epg-Database`
- STILL BROKEN, reason changed: SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Rescue/epg-Web`

New critical faults:
- F0467 Common `uni/tn-Common/out-LOP`: Configuration failed for uni/tn-Common/out-LOP node 101 eth1/1 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- F0467 DEV `uni/tn-DEV/out-DevLab`: Configuration failed for uni/tn-DEV/out-DevLab node 101 eth1/2 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- F0467 DEV `uni/tn-DEV/out-DevTransit`: Configuration failed for uni/tn-DEV/out-DevTransit node 101 eth1/3 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- F0467 Heroes `uni/tn-Heroes/ap-Save_The_Planet/epg-app`: Configuration failed for uni/tn-Heroes/ap-Save_The_Planet/epg-app node 102 Heroes_FI-2B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;
- F0467 Heroes `uni/tn-Heroes/ap-Save_The_Planet/epg-db`: Configuration failed for uni/tn-Heroes/ap-Save_The_Planet/epg-db node 102 Heroes_FI-2B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;
- F0467 Heroes `uni/tn-Heroes/ap-Save_The_Planet/epg-web`: Configuration failed for uni/tn-Heroes/ap-Save_The_Planet/epg-web node 102 Heroes_FI-2B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;
- F0467 Heroes `uni/tn-Heroes/out-Heroes_external_corporate`: Configuration failed for uni/tn-Heroes/out-Heroes_external_corporate node 102 eth1/47 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- F0467 LAB-ACI `uni/tn-LAB-ACI/ap-ACI-BD1/epg-ACI-EPG1`: Configuration failed for uni/tn-LAB-ACI/ap-ACI-BD1/epg-ACI-EPG1 node 101 eth1/36 due to Invalid Path Configuration,Invalid VLAN Configuration, debug message: invalid-vlan: vlan-70 :Either the EpG is not associated with a domain or the domain does not have this vlan assigned to it;invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- F0467 PROD `uni/tn-PROD/ap-APP-PROFILE/epg-WEB-EPG`: Configuration failed for uni/tn-PROD/ap-APP-PROFILE/epg-WEB-EPG node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name INT-GP-PO;

| Drift type | Baseline | Prev | Now | Delta | +vs baseline | -vs baseline |
|---|---:|---:|---:|---:|---:|---:|
| Tenant | 16 | 35 | 21 | -14 | 14 | 9 |
| VRF | 18 | 30 | 21 | -9 | 12 | 9 |
| BD | 23 | 35 | 19 | -16 | 11 | 15 |
| Subnet (BD) | 23 | 30 | 19 | -11 | 11 | 15 |
| AP | 16 | 23 | 23 | +0 | 14 | 7 |
| EPG | 33 | 41 | 37 | -4 | 22 | 18 |
