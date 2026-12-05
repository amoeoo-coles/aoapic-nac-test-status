# Changes since previous morning (2026-12-05-0835 -> 2026-12-06-0831)

Previous snapshot 2026-12-05 08:36:03 AEDT; current snapshot 2026-12-06 08:32:06 AEDT.

| Tests | Prev | Now | Delta |
|---|---:|---:|---:|
| integrity total | 154 | 49 | -105 |
| integrity passed | 148 | 48 | -100 |
| integrity failed | 6 | 1 | -5 |
| drift total | 129 | 129 | +0 |
| drift passed | 32 | 45 | +13 |
| drift failed | 97 | 84 | -13 |

Tenants: 13 -> 7; broken 6 -> 1
- added: DevNetty_byJaime
- removed: Ansible-PROD, Ansible-QA, LAB-IAC-CHAIN, LAB-IAC-ESG, LAB-IAC-USEG, LAB-IAC-VLANREUSE, TEST
- newly broken: none
- fixed: none

Broken relations: 13 -> 4
- RESOLVED LAB-IAC-CHAIN | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-LAB-IAC-CHAIN/ap-AP1/epg-EPG-SRV` | Configuration failed for uni/tn-LAB-IAC-CHAIN/ap-AP1/epg-EPG-SRV node 101 eth1/37 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- RESOLVED LAB-IAC-ESG | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-LAB-IAC-ESG/ap-AP1/epg-EPG-BASE` | Configuration failed for uni/tn-LAB-IAC-ESG/ap-AP1/epg-EPG-BASE node 101 eth1/38 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- RESOLVED LAB-IAC-USEG | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-BASE` | Configuration failed for uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-BASE node 101 eth1/38 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- RESOLVED LAB-IAC-VLANREUSE | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-A` | Configuration failed for uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-A node 101 eth1/39 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- RESOLVED LAB-IAC-VLANREUSE | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-B` | Configuration failed for uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-B node 101 eth1/40 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it;
- RESOLVED TEST | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-L3OUT_EPG` | Configuration failed for uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-L3OUT_EPG node 201 eth1/50 due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;
- RESOLVED TEST | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-__int_BGP_C9K_M0_M1_L3OUT_topo` | Configuration failed for uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-__int_BGP_C9K_M0_M1_L3OUT_topo node 201 eth1/50 due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;
- RESOLVED TEST | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-L3OUT_EPG` | Configuration failed for uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-L3OUT_EPG node 201 eth1/49 due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;
- RESOLVED TEST | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-__int_BGP_C9K_M1_L3OUT_topo` | Configuration failed for uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-__int_BGP_C9K_M1_L3OUT_topo node 201 eth1/49 due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist;

New critical faults:
- none

| Drift type | Baseline | Prev | Now | Delta | +vs baseline | -vs baseline |
|---|---:|---:|---:|---:|---:|---:|
| Tenant | 16 | 13 | 7 | -6 | 1 | 10 |
| VRF | 18 | 14 | 9 | -5 | 1 | 10 |
| BD | 23 | 30 | 7 | -23 | 1 | 17 |
| Subnet (BD) | 23 | 29 | 5 | -24 | 1 | 19 |
| AP | 16 | 18 | 8 | -10 | 0 | 8 |
| EPG | 33 | 47 | 13 | -34 | 0 | 20 |
