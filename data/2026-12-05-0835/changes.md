# Changes since previous morning (2026-11-29-0835 -> 2026-12-05-0835)

Previous snapshot 2026-11-29 08:35:51 AEDT; current snapshot 2026-12-05 08:36:03 AEDT.

| Tests | Prev | Now | Delta |
|---|---:|---:|---:|
| integrity total | 96 | 154 | +58 |
| integrity passed | 94 | 148 | +54 |
| integrity failed | 2 | 6 | +4 |
| drift total | 129 | 129 | +0 |
| drift passed | 56 | 32 | -24 |
| drift failed | 73 | 97 | +24 |

Tenants: 14 -> 13; broken 2 -> 6
- added: Ansible-PROD, Ansible-QA, LAB-IAC-CHAIN, LAB-IAC-ESG, LAB-IAC-USEG, LAB-IAC-VLANREUSE, TEST
- removed: cursor_tenant_10, J_TEST_TENANT, Niyi_Lab_Tenant, RAD-TN, RJIO, ROR, suar, terraform_tenant_DT
- newly broken: LAB-IAC-CHAIN (new), LAB-IAC-ESG (new), LAB-IAC-USEG (new), LAB-IAC-VLANREUSE (new), TEST (new)
- fixed: none

Broken relations: 5 -> 13
- ADDED LAB-IAC-CHAIN | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-LAB-IAC-CHAIN/ap-AP1/epg-EPG-SRV` | Configuration failed for uni/tn-LAB-IAC-CHAIN/ap-AP1/epg-EPG-SRV node 101 eth1/37 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- ADDED LAB-IAC-ESG | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-LAB-IAC-ESG/ap-AP1/epg-EPG-BASE` | Configuration failed for uni/tn-LAB-IAC-ESG/ap-AP1/epg-EPG-BASE node 101 eth1/38 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- ADDED LAB-IAC-USEG | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-BASE` | Configuration failed for uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-BASE node 101 eth1/38 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- ADDED LAB-IAC-VLANREUSE | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-A` | Configuration failed for uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-A node 101 eth1/39 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- ADDED LAB-IAC-VLANREUSE | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-B` | Configuration failed for uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-B node 101 eth1/40 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- ADDED TEST | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-L3OUT_EPG` | Configuration failed for uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-L3OUT_EPG node 201 eth1/50 due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;
- ADDED TEST | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-__int_BGP_C9K_M0_M1_L3OUT_topo` | Configuration failed for uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-__int_BGP_C9K_M0_M1_L3OUT_topo node 201 eth1/50 due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;
- ADDED TEST | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-L3OUT_EPG` | Configuration failed for uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-L3OUT_EPG node 201 eth1/49 due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;
- ADDED TEST | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-__int_BGP_C9K_M1_L3OUT_topo` | Configuration failed for uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-__int_BGP_C9K_M1_L3OUT_topo node 201 eth1/49 due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;
- RESOLVED J_TEST_TENANT | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-J_TEST_TENANT/out-J_TEST_L3OUT` | Configuration failed for uni/tn-J_TEST_TENANT/out-J_TEST_L3OUT node 101 eth1/1 due to Interface Configured For Breakout, debug message: 

New critical faults:
- F0467 LAB-IAC-CHAIN `uni/tn-LAB-IAC-CHAIN/ap-AP1/epg-EPG-SRV`: Configuration failed for uni/tn-LAB-IAC-CHAIN/ap-AP1/epg-EPG-SRV node 101 eth1/37 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- F0467 LAB-IAC-ESG `uni/tn-LAB-IAC-ESG/ap-AP1/epg-EPG-BASE`: Configuration failed for uni/tn-LAB-IAC-ESG/ap-AP1/epg-EPG-BASE node 101 eth1/38 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- F0467 LAB-IAC-USEG `uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-BASE`: Configuration failed for uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-BASE node 101 eth1/38 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- F0467 LAB-IAC-VLANREUSE `uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-A`: Configuration failed for uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-A node 101 eth1/39 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- F0467 LAB-IAC-VLANREUSE `uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-B`: Configuration failed for uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-B node 101 eth1/40 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- F0467 TEST `uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-L3OUT_EPG`: Configuration failed for uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-L3OUT_EPG node 201 eth1/49 due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;
- F0467 TEST `uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-__int_BGP_C9K_M0_M1_L3OUT_topo`: Configuration failed for uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-__int_BGP_C9K_M0_M1_L3OUT_topo node 201 eth1/49 due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;
- F0467 TEST `uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-L3OUT_EPG`: Configuration failed for uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-L3OUT_EPG node 201 eth1/50 due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;
- F0467 TEST `uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-__int_BGP_C9K_M1_L3OUT_topo`: Configuration failed for uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-__int_BGP_C9K_M1_L3OUT_topo node 201 eth1/50 due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;

| Drift type | Baseline | Prev | Now | Delta | +vs baseline | -vs baseline |
|---|---:|---:|---:|---:|---:|---:|
| Tenant | 16 | 14 | 13 | -1 | 6 | 9 |
| VRF | 18 | 15 | 14 | -1 | 6 | 10 |
| BD | 23 | 14 | 30 | +16 | 24 | 17 |
| Subnet (BD) | 23 | 11 | 29 | +18 | 25 | 19 |
| AP | 16 | 14 | 18 | +4 | 10 | 8 |
| EPG | 33 | 24 | 47 | +23 | 34 | 20 |
