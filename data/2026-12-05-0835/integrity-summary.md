# ACI tenant logical-integrity report: 2026-12-05

## BROKEN RELATIONS FOUND - 13 broken, 61 warnings (6 of 13 tenants broken: LAB-IAC-CHAIN, LAB-IAC-ESG, LAB-IAC-USEG, LAB-IAC-VLANREUSE, SnV, TEST)

- APIC: https://sandboxapicdc.cisco.com (snapshot 2026-12-05 08:36:03 AEDT)
- Generated: 2026-12-05 08:36:58 AEDT
- Scope: 13 tenants on the APIC (7 in baseline, new: Ansible-PROD, Ansible-QA, LAB-IAC-CHAIN, LAB-IAC-ESG, LAB-IAC-USEG, LAB-IAC-VLANREUSE); infra checked for broken relations + critical/major faults only
- Graph: tenant -> VRF -> BD -> subnet -> AP -> EPG -> contract -> subject -> filter -> entry, plus vzAny, L3Out/external EPG, domains, service graphs, faults

- nac-test integrity suite (templates/tests/integrity): 154 tests, 148 passed, 6 failed

## Per-tenant scorecard

| Tenant | Baseline | VRF | BD | Subnet | AP | EPG | Contract | L3Out | Broken | Warn | Crit/Major faults | Score | Status |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Ansible-PROD | NEW | 0 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 4 | 0 | 88 | WARN |
| Ansible-QA | NEW | 0 | 0 | 0 | 2 | 5 | 0 | 0 | 0 | 10 | 0 | 70 | WARN |
| common | yes | 2 | 1 | 0 | 1 | 0 | 4 | 1 | 0 | 0 | 0 | 100 | HEALTHY |
| Heroes | yes | 1 | 1 | 2 | 1 | 3 | 0 | 1 | 0 | 0 | 0 | 100 | HEALTHY |
| infra | yes | 2 | 2 | 1 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 100 | HEALTHY |
| LAB-IAC-CHAIN | NEW | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 1 | 1 | 87 | BROKEN |
| LAB-IAC-ESG | NEW | 1 | 1 | 1 | 1 | 1 | 2 | 0 | 1 | 1 | 1 | 87 | BROKEN |
| LAB-IAC-USEG | NEW | 1 | 1 | 1 | 1 | 4 | 2 | 0 | 1 | 1 | 1 | 87 | BROKEN |
| LAB-IAC-VLANREUSE | NEW | 1 | 2 | 2 | 1 | 2 | 0 | 0 | 2 | 2 | 2 | 74 | BROKEN |
| mgmt | yes | 2 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 94 | WARN |
| oneaciapp | yes | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 97 | WARN |
| SnV | yes | 1 | 1 | 1 | 4 | 8 | 2 | 0 | 4 | 1 | 4 | 57 | BROKEN |
| TEST | yes | 2 | 19 | 22 | 3 | 19 | 5 | 5 | 4 | 38 | 8 | 0 | BROKEN |

## Broken relations (13)

| Tenant | Check | Object DN | Why | Fix |
|---|---|---|---|---|
| LAB-IAC-CHAIN | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-LAB-IAC-CHAIN/ap-AP1/epg-EPG-SRV` | Configuration failed for uni/tn-LAB-IAC-CHAIN/ap-AP1/epg-EPG-SRV node 101 eth1/37 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| LAB-IAC-ESG | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-LAB-IAC-ESG/ap-AP1/epg-EPG-BASE` | Configuration failed for uni/tn-LAB-IAC-ESG/ap-AP1/epg-EPG-BASE node 101 eth1/38 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| LAB-IAC-USEG | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-BASE` | Configuration failed for uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-BASE node 101 eth1/38 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| LAB-IAC-VLANREUSE | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-A` | Configuration failed for uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-A node 101 eth1/39 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| LAB-IAC-VLANREUSE | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-B` | Configuration failed for uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-B node 101 eth1/40 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Chaos/epg-Web` | Configuration failed for uni/tn-SnV/ap-Chaos/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name SnV_FI-1B; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Evolution_X/epg-Web` | Configuration failed for uni/tn-SnV/ap-Evolution_X/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name SnV_FI-1B; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Power_Up/epg-Web` | Configuration failed for uni/tn-SnV/ap-Power_Up/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name SnV_FI-1B; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Rescue/epg-Web` | Configuration failed for uni/tn-SnV/ap-Rescue/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name SnV_FI-1B; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| TEST | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-L3OUT_EPG` | Configuration failed for uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-L3OUT_EPG node 201 eth1/50 due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| TEST | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-__int_BGP_C9K_M0_M1_L3OUT_topo` | Configuration failed for uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-__int_BGP_C9K_M0_M1_L3OUT_topo node 201 eth1/50 due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| TEST | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-L3OUT_EPG` | Configuration failed for uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-L3OUT_EPG node 201 eth1/49 due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| TEST | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-__int_BGP_C9K_M1_L3OUT_topo` | Configuration failed for uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-__int_BGP_C9K_M1_L3OUT_topo node 201 eth1/49 due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |

## Warnings (61)

| Tenant | Check | Object DN | Why | Fix |
|---|---|---|---|---|
| Ansible-PROD | EPG BD fallback to common | `uni/tn-Ansible-PROD/ap-Hypervisors/epg-Subnet-192-168-1-0` | EPG has no BD name and falls back to tn-common/BD-default. | Set the BD explicitly on the EPG. |
| Ansible-PROD | EPG BD fallback to common | `uni/tn-Ansible-PROD/ap-Hypervisors/epg-Subnet-192-168-2-0` | EPG has no BD name and falls back to tn-common/BD-default. | Set the BD explicitly on the EPG. |
| Ansible-PROD | EPG isolated (no contracts) | `uni/tn-Ansible-PROD/ap-Hypervisors/epg-Subnet-192-168-1-0` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| Ansible-PROD | EPG isolated (no contracts) | `uni/tn-Ansible-PROD/ap-Hypervisors/epg-Subnet-192-168-2-0` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| Ansible-QA | EPG BD fallback to common | `uni/tn-Ansible-QA/ap-Bare-Metals/epg-Subnet-192-168-13-0` | EPG has no BD name and falls back to tn-common/BD-default. | Set the BD explicitly on the EPG. |
| Ansible-QA | EPG BD fallback to common | `uni/tn-Ansible-QA/ap-Bare-Metals/epg-Subnet-192-168-14-0` | EPG has no BD name and falls back to tn-common/BD-default. | Set the BD explicitly on the EPG. |
| Ansible-QA | EPG BD fallback to common | `uni/tn-Ansible-QA/ap-Bare-Metals/epg-Subnet-192-168-15-0` | EPG has no BD name and falls back to tn-common/BD-default. | Set the BD explicitly on the EPG. |
| Ansible-QA | EPG BD fallback to common | `uni/tn-Ansible-QA/ap-Hypervisors/epg-Subnet-192-168-11-0` | EPG has no BD name and falls back to tn-common/BD-default. | Set the BD explicitly on the EPG. |
| Ansible-QA | EPG BD fallback to common | `uni/tn-Ansible-QA/ap-Hypervisors/epg-Subnet-192-168-12-0` | EPG has no BD name and falls back to tn-common/BD-default. | Set the BD explicitly on the EPG. |
| Ansible-QA | EPG isolated (no contracts) | `uni/tn-Ansible-QA/ap-Bare-Metals/epg-Subnet-192-168-13-0` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| Ansible-QA | EPG isolated (no contracts) | `uni/tn-Ansible-QA/ap-Bare-Metals/epg-Subnet-192-168-14-0` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| Ansible-QA | EPG isolated (no contracts) | `uni/tn-Ansible-QA/ap-Bare-Metals/epg-Subnet-192-168-15-0` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| Ansible-QA | EPG isolated (no contracts) | `uni/tn-Ansible-QA/ap-Hypervisors/epg-Subnet-192-168-11-0` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| Ansible-QA | EPG isolated (no contracts) | `uni/tn-Ansible-QA/ap-Hypervisors/epg-Subnet-192-168-12-0` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| LAB-IAC-CHAIN | EPG isolated (no contracts) | `uni/tn-LAB-IAC-CHAIN/ap-AP1/epg-EPG-SRV` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| LAB-IAC-ESG | EPG isolated (no contracts) | `uni/tn-LAB-IAC-ESG/ap-AP1/epg-EPG-BASE` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| LAB-IAC-USEG | EPG isolated (no contracts) | `uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-BASE` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| LAB-IAC-VLANREUSE | EPG isolated (no contracts) | `uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-A` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| LAB-IAC-VLANREUSE | EPG isolated (no contracts) | `uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-B` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| SnV | Contract provided, never consumed | `uni/tn-SnV/brc-web` | Provided by 4 object(s) (e.g. tn-SnV/ap-Chaos/epg-Web) but no consumer, so it permits no flow. | Add the consumer EPG(s) or remove the provider relation. |
| TEST | Config fault F1038 | `uni/tn-TEST/out-BGP_C9K_M0_M2_L3OUT/prof-default-import/ctx-M2_BGP_LOCAL_PATH_99/scp/rsScopeToAttrP` | Failed to form relation to MO attr-LOCAL_PREF_99 of class rtctrlAttrP in context  | See the APIC fault description and resolve the referenced object. |
| TEST | Config fault F1038 | `uni/tn-TEST/prof-BGP_M1-Prepend_and_Tag/ctx-M2-Tag/scp/rsScopeToAttrP` | Failed to form relation to MO attr-Route-Tag of class rtctrlAttrP in context  | See the APIC fault description and resolve the referenced object. |
| TEST | Config fault F1038 | `uni/tn-TEST/prof-BGP_M2-Prepend_and_Tag/ctx-M1-Tag/scp/rsScopeToAttrP` | Failed to form relation to MO attr-Route-Tag of class rtctrlAttrP in context  | See the APIC fault description and resolve the referenced object. |
| TEST | Config fault F1298 | `uni/tn-TEST/ap-TEST_M0_ANP/epg-TEST_COMPUTE_NFS_EPG` | For tenant TEST, application profile TEST_M0_ANP, deployment of application EPG TEST_COMPUTE_NFS_EPG failed on node 316. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| TEST | Config fault F1298 | `uni/tn-TEST/ap-TEST_M0_ANP/epg-TEST_VCENTER_EPG` | For tenant TEST, application profile TEST_M0_ANP, deployment of application EPG TEST_VCENTER_EPG failed on node 311. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| TEST | Config fault F1298 | `uni/tn-TEST/ap-TEST_M1_ANP/epg-TEST_BACKUP_FRONTEND_EPG` | For tenant TEST, application profile TEST_M1_ANP, deployment of application EPG TEST_BACKUP_FRONTEND_EPG failed on node 314. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| TEST | Config fault F1298 | `uni/tn-TEST/ap-TEST_M1_ANP/epg-TEST_COMPUTE_HOST_EPG` | For tenant TEST, application profile TEST_M1_ANP, deployment of application EPG TEST_COMPUTE_HOST_EPG failed on node 311. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| TEST | Config fault F1298 | `uni/tn-TEST/ap-TEST_M1_ANP/epg-TEST_COMPUTE_NFS_EPG` | For tenant TEST, application profile TEST_M1_ANP, deployment of application EPG TEST_COMPUTE_NFS_EPG failed on node 303. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| TEST | Config fault F1298 | `uni/tn-TEST/ap-TEST_M1_ANP/epg-TEST_COMPUTE_UCS_EPG` | For tenant TEST, application profile TEST_M1_ANP, deployment of application EPG TEST_COMPUTE_UCS_EPG failed on node 311. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| TEST | Config fault F1298 | `uni/tn-TEST/ap-TEST_M1_ANP/epg-TEST_COMPUTE_VMOTION_EPG` | For tenant TEST, application profile TEST_M1_ANP, deployment of application EPG TEST_COMPUTE_VMOTION_EPG failed on node 312. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| TEST | Config fault F1298 | `uni/tn-TEST/ap-TEST_M1_ANP/epg-TEST_GENERAL_LOM_EPG` | For tenant TEST, application profile TEST_M1_ANP, deployment of application EPG TEST_GENERAL_LOM_EPG failed on node 311. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| TEST | Config fault F1298 | `uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-__int_BGP_C9K_M0_M1_L3OUT_topo` | For tenant TEST, outside BGP_C9K_M0_M1_L3OUT, deployment of external EPG __int_BGP_C9K_M0_M1_L3OUT_topo failed on node 202. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| TEST | Config fault F1298 | `uni/tn-TEST/out-BGP_C9K_M0_M2_L3OUT/instP-__int_BGP_C9K_M0_M2_L3OUT_topo` | For tenant TEST, outside BGP_C9K_M0_M2_L3OUT, deployment of external EPG __int_BGP_C9K_M0_M2_L3OUT_topo failed on node 1202. Reason Node Cannot Deploy EPG,Node belongs to different POD | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| TEST | Config fault F1298 | `uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-L3OUT_EPG` | For tenant TEST, outside BGP_C9K_M1_L3OUT, deployment of external EPG L3OUT_EPG failed on node 202. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| TEST | Config fault F1298 | `uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-__int_BGP_C9K_M1_L3OUT_topo` | For tenant TEST, outside BGP_C9K_M1_L3OUT, deployment of external EPG __int_BGP_C9K_M1_L3OUT_topo failed on node 202. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| TEST | Config fault F1298 | `uni/tn-TEST/out-New_BGP_N9K_M0_L3OUT/instP-__int_New_BGP_N9K_M0_L3OUT_topo` | For tenant TEST, outside New_BGP_N9K_M0_L3OUT, deployment of external EPG __int_New_BGP_N9K_M0_L3OUT_topo failed on node 202. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| TEST | Config fault F1298 | `uni/tn-TEST/out-New_BGP_N9K_M1_M2_L3OUT/instP-__int_New_BGP_N9K_M1_M2_L3OUT_topo` | For tenant TEST, outside New_BGP_N9K_M1_M2_L3OUT, deployment of external EPG __int_New_BGP_N9K_M1_M2_L3OUT_topo failed on node 1202. Reason Node Cannot Deploy EPG,Node belongs to different POD | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| TEST | Contract provided, never consumed | `uni/tn-TEST/brc-L3OUT_M2_CONTRACT` | Provided by 8 object(s) (e.g. tn-TEST/ap-TEST_M2_ANP/epg-TEST_COMPUTE_NFS_EPG) but no consumer, so it permits no flow. | Add the consumer EPG(s) or remove the provider relation. |
| TEST | External EPG without contracts | `uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-L3OUT_EPG` | External EPG has no contracts, so no traffic is permitted between the outside and internal EPGs. | Provide/consume the contracts for the external flows. |
| TEST | External EPG without contracts | `uni/tn-TEST/out-BGP_C9K_M0_M2_L3OUT/instP-L3OUT_EPG` | External EPG has no contracts, so no traffic is permitted between the outside and internal EPGs. | Provide/consume the contracts for the external flows. |
| TEST | External EPG without contracts | `uni/tn-TEST/out-New_BGP_N9K_M0_L3OUT/instP-L3OUT_EPG` | External EPG has no contracts, so no traffic is permitted between the outside and internal EPGs. | Provide/consume the contracts for the external flows. |
| TEST | External EPG without contracts | `uni/tn-TEST/out-New_BGP_N9K_M1_M2_L3OUT/instP-L3OUT_EPG` | External EPG has no contracts, so no traffic is permitted between the outside and internal EPGs. | Provide/consume the contracts for the external flows. |
| TEST | Permit-any filter | `uni/tn-TEST/brc-L3OUT_M1_CONTRACT` | Contract permits ALL traffic via tn-TEST/flt-PERMIT_ANY entry ANY (etherType/protocol unspecified). | Replace with specific filters (protocol + destination port), e.g. tcp/443; keep 'common/default' for lab use only. |
| TEST | Permit-any filter | `uni/tn-TEST/brc-L3OUT_M2_CONTRACT` | Contract permits ALL traffic via tn-TEST/flt-PERMIT_ANY entry ANY (etherType/protocol unspecified). | Replace with specific filters (protocol + destination port), e.g. tcp/443; keep 'common/default' for lab use only. |
| TEST | Permit-any filter | `uni/tn-TEST/brc-M0_CONTRACT` | Contract permits ALL traffic via tn-TEST/flt-PERMIT_ANY entry ANY (etherType/protocol unspecified). | Replace with specific filters (protocol + destination port), e.g. tcp/443; keep 'common/default' for lab use only. |
| TEST | Permit-any filter | `uni/tn-TEST/brc-M0_TO_M1M2` | Contract permits ALL traffic via tn-TEST/flt-PERMIT_ANY entry ANY (etherType/protocol unspecified). | Replace with specific filters (protocol + destination port), e.g. tcp/443; keep 'common/default' for lab use only. |
| TEST | Permit-any filter | `uni/tn-TEST/brc-M1M2_CONTRACT` | Contract permits ALL traffic via tn-TEST/flt-PERMIT_ANY entry ANY (etherType/protocol unspecified). | Replace with specific filters (protocol + destination port), e.g. tcp/443; keep 'common/default' for lab use only. |
| TEST | Preferred group enabled | `uni/tn-TEST/ctx-TEST_M0_VRF` | Preferred group is enabled on vzAny; 0 member EPG(s) talk to each other without contracts. | Use preferred groups only for migration; replace with explicit contracts and keep the member list small. |
| TEST | Preferred group enabled | `uni/tn-TEST/ctx-TEST_M1_M2_VRF` | Preferred group is enabled on vzAny; 0 member EPG(s) talk to each other without contracts. | Use preferred groups only for migration; replace with explicit contracts and keep the member list small. |
| TEST | Relation fallback F0756 | `uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/lnodep-BL201-202/lifp-INT49-50/bfdIfP/rsIfPol` | Could not resolve the target bfdIfPol-BGP_BFD to form a named relationship. Using a default target uni/tn-common/bfdIfPol-default instead | Create the named target policy (or correct its name); the object is silently using a tn-common default. |
| TEST | Relation fallback F0756 | `uni/tn-TEST/out-BGP_C9K_M0_M2_L3OUT/lnodep-BL1201-1202/lifp-INT49-50/bfdIfP/rsIfPol` | Could not resolve the target bfdIfPol-BGP_BFD to form a named relationship. Using a default target uni/tn-common/bfdIfPol-default instead | Create the named target policy (or correct its name); the object is silently using a tn-common default. |
| TEST | Relation fallback F0756 | `uni/tn-TEST/out-BGP_C9K_M1_L3OUT/lnodep-BL201-202/lifp-INT49-50/bfdIfP/rsIfPol` | Could not resolve the target bfdIfPol-BGP_BFD to form a named relationship. Using a default target uni/tn-common/bfdIfPol-default instead | Create the named target policy (or correct its name); the object is silently using a tn-common default. |
| TEST | Relation fallback F0756 | `uni/tn-TEST/out-New_BGP_N9K_M0_L3OUT/lnodep-BL1201-1202/lifp-INT51-52/bfdIfP/rsIfPol` | Could not resolve the target bfdIfPol-BGP_BFD to form a named relationship. Using a default target uni/tn-common/bfdIfPol-default instead | Create the named target policy (or correct its name); the object is silently using a tn-common default. |
| TEST | Relation fallback F0756 | `uni/tn-TEST/out-New_BGP_N9K_M0_L3OUT/lnodep-BL201-202/lifp-INT51-52/bfdIfP/rsIfPol` | Could not resolve the target bfdIfPol-BGP_BFD to form a named relationship. Using a default target uni/tn-common/bfdIfPol-default instead | Create the named target policy (or correct its name); the object is silently using a tn-common default. |
| TEST | Relation fallback F0756 | `uni/tn-TEST/out-New_BGP_N9K_M1_M2_L3OUT/lnodep-BL1201-1202/lifp-INT51-52/bfdIfP/rsIfPol` | Could not resolve the target bfdIfPol-BGP_BFD to form a named relationship. Using a default target uni/tn-common/bfdIfPol-default instead | Create the named target policy (or correct its name); the object is silently using a tn-common default. |
| TEST | Relation fallback F0756 | `uni/tn-TEST/out-New_BGP_N9K_M1_M2_L3OUT/lnodep-BL201-202/lifp-INT51-52/bfdIfP/rsIfPol` | Could not resolve the target bfdIfPol-BGP_BFD to form a named relationship. Using a default target uni/tn-common/bfdIfPol-default instead | Create the named target policy (or correct its name); the object is silently using a tn-common default. |
| TEST | vzAny contract | `uni/tn-TEST/ctx-TEST_M0_VRF` | vzAny provides 1 / consumes 1 contract(s) (M0_CONTRACT); this applies to EVERY EPG and external EPG in the VRF. | Confirm the vzAny relation is intended (common for shared services such as DNS/NTP/ICMP); keep its filters specific. |
| TEST | vzAny contract | `uni/tn-TEST/ctx-TEST_M1_M2_VRF` | vzAny provides 1 / consumes 2 contract(s) (M0_TO_M1M2, M1M2_CONTRACT); this applies to EVERY EPG and external EPG in the VRF. | Confirm the vzAny relation is intended (common for shared services such as DNS/NTP/ICMP); keep its filters specific. |
| mgmt | Config fault F1298 | `uni/tn-mgmt/mgmtp-default/inb-INB_EPG` | For tenant mgmt, management profile default, deployment of in-band EPG INB_EPG failed on node 1301. Reason Node Cannot Deploy EPG,Node belongs to different POD | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| mgmt | Config fault F1298 | `uni/tn-mgmt/mgmtp-default/oob-default` | For tenant mgmt, management profile default, deployment of out-band EPG default failed on node 303. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| oneaciapp | Tenant empty | `uni/tn-oneaciapp` | Tenant has no VRF, BD, application profile, contract or L3Out. | Delete the tenant if it is no longer needed, or bring it under NaC with its intended objects. |

## Recommendations to look good

1. **Fix the broken relations first** - found: 13 broken relation(s) in 6 tenant(s): Critical fault F0467 (EPG deployment on path failed) (13)  
   Do: Create the missing targets (VRF, domain, L3Out, device context) or remove the stale relations; missing-target objects never deploy and APIC may silently fall back to tn-common defaults.
2. **Contract design: no permit-any, keep vzAny/preferred groups deliberate** - found: Permit-any filter: 6 (e.g. tn-TEST/brc-L3OUT_M1_CONTRACT, tn-TEST/brc-L3OUT_M2_CONTRACT); vzAny contract: 2 (e.g. tn-TEST/ctx-TEST_M0_VRF, tn-TEST/ctx-TEST_M1_M2_VRF); Preferred group enabled: 2 (e.g. tn-TEST/ctx-TEST_M0_VRF, tn-TEST/ctx-TEST_M1_M2_VRF)  
   Do: Use specific filters (protocol + destination port, stateful where possible) instead of common/default or 'ip any'; reserve vzAny for shared services (DNS/NTP/ICMP) with narrow filters; keep every VRF enforced; avoid preferred groups except for migrations.
3. **Every contract needs both a provider and a consumer; remove dead/duplicate contracts** - found: Contract provided, never consumed: 2 (e.g. tn-SnV/brc-web, tn-TEST/brc-L3OUT_M2_CONTRACT); Contract unused: 1 (e.g. tn-common/brc-default); EPG isolated (no contracts): 12 (e.g. tn-Ansible-PROD/ap-Hypervisors/epg-Subnet-192-168-1-0, tn-Ansible-PROD/ap-Hypervisors/epg-Subnet-192-168-2-0); External EPG without contracts: 4 (e.g. tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-L3OUT_EPG, tn-TEST/out-BGP_C9K_M0_M2_L3OUT/instP-L3OUT_EPG)  
   Do: Model each flow as provider (server side) + consumer (client side) in NaC; delete unused and duplicate contracts (e.g. *-OLD) so the policy matches the intent.
4. **Make BD settings match their role (L2 vs L3)** - found: L3 BD without subnet: 1 (e.g. tn-common/BD-default); L3 BD flooding: 20 (e.g. tn-TEST/BD-TEST_M0_COMPUTE_NFS_BD, tn-TEST/BD-TEST_M0_TEST_BD)  
   Do: L3 BD: unicast routing + gateway subnet, hardware proxy, ARP flooding off, limit IP learning to subnet. L2 BD: unicast routing off, ARP flooding on, unknown unicast flood, no subnets.
5. **Clean up unused objects** - found: Tenant empty: 1; VRF unused: 2; AP without EPGs: 1; Filter unused: 3; L3Out without external EPG: 1  
   Do: Delete leftovers or bring them under NaC; unused objects hide real intent and drift.
6. **Add descriptions** - found: 99 of 127 VRF/BD/AP/EPG/contract/filter/L3Out objects have no description.  
   Do: Set descr on every object (NaC: description:) - owner, purpose, ticket/change ID.
7. **Tag ownership (annotations) for NaC** - found: 33 of 127 objects have no annotation; in use: 'orchestrator:terraform' x55, 'orchestrator:ansible-sandbox-iac' x29, 'orchestrator:ansible' x10.  
   Do: Push everything through NaC/Terraform so objects carry 'orchestrator:terraform' (or a tag such as nac:owner=<team>); objects without it are hand-made and drift-prone.
8. **Adopt one naming convention** - found: name styles in use: Mixed 29, UPPER_SNAKE 81, lower 17; 45 generic/VLAN/IP-style names (e.g. tn-TEST/BD-TEST_M0_COMPUTE_NFS_BD, tn-TEST/BD-TEST_M0_TEST_BD, tn-TEST/BD-TEST_M0_VCENTER_BD, tn-TEST/BD-TEST_M1_BACKUP_FRONTEND_BD, tn-TEST/BD-TEST_M1_COMPUTE_HOST_BD).  
   Do: e.g. <app>_VRF, <app>_<tier>_BD, <app>_AP, <tier>_EPG, <consumer>-to-<provider>_CON, <proto>-<port>_FLT; enforce it in the NaC schema/linting.
9. **Bind EPGs to a domain** - found: no domain: 7, missing domain: 0  
   Do: Every EPG that should carry endpoints needs a physical/VMM domain whose VLAN pool covers the encap.

## Informational (66)

| Tenant | Check | Object DN | Note |
|---|---|---|---|
| Ansible-PROD | EPG without domain | `uni/tn-Ansible-PROD/ap-Hypervisors/epg-Subnet-192-168-1-0` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| Ansible-PROD | EPG without domain | `uni/tn-Ansible-PROD/ap-Hypervisors/epg-Subnet-192-168-2-0` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| Ansible-PROD | EPG without static path | `uni/tn-Ansible-PROD/ap-Hypervisors/epg-Subnet-192-168-1-0` | No static path bindings (fvRsPathAtt). |
| Ansible-PROD | EPG without static path | `uni/tn-Ansible-PROD/ap-Hypervisors/epg-Subnet-192-168-2-0` | No static path bindings (fvRsPathAtt). |
| Ansible-QA | EPG without domain | `uni/tn-Ansible-QA/ap-Bare-Metals/epg-Subnet-192-168-13-0` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| Ansible-QA | EPG without domain | `uni/tn-Ansible-QA/ap-Bare-Metals/epg-Subnet-192-168-14-0` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| Ansible-QA | EPG without domain | `uni/tn-Ansible-QA/ap-Bare-Metals/epg-Subnet-192-168-15-0` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| Ansible-QA | EPG without domain | `uni/tn-Ansible-QA/ap-Hypervisors/epg-Subnet-192-168-11-0` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| Ansible-QA | EPG without domain | `uni/tn-Ansible-QA/ap-Hypervisors/epg-Subnet-192-168-12-0` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| Ansible-QA | EPG without static path | `uni/tn-Ansible-QA/ap-Bare-Metals/epg-Subnet-192-168-13-0` | No static path bindings (fvRsPathAtt). |
| Ansible-QA | EPG without static path | `uni/tn-Ansible-QA/ap-Bare-Metals/epg-Subnet-192-168-14-0` | No static path bindings (fvRsPathAtt). |
| Ansible-QA | EPG without static path | `uni/tn-Ansible-QA/ap-Bare-Metals/epg-Subnet-192-168-15-0` | No static path bindings (fvRsPathAtt). |
| Ansible-QA | EPG without static path | `uni/tn-Ansible-QA/ap-Hypervisors/epg-Subnet-192-168-11-0` | No static path bindings (fvRsPathAtt). |
| Ansible-QA | EPG without static path | `uni/tn-Ansible-QA/ap-Hypervisors/epg-Subnet-192-168-12-0` | No static path bindings (fvRsPathAtt). |
| Heroes | EPG uses common contract | `uni/tn-Heroes/ap-Save_The_Planet/epg-app` | EPG provides 'power_up' resolved to tn-common/brc-power_up. |
| Heroes | EPG uses common contract | `uni/tn-Heroes/ap-Save_The_Planet/epg-app` | EPG consumes 'sql' resolved to tn-common/brc-sql. |
| Heroes | EPG uses common contract | `uni/tn-Heroes/ap-Save_The_Planet/epg-db` | EPG provides 'sql' resolved to tn-common/brc-sql. |
| Heroes | EPG uses common contract | `uni/tn-Heroes/ap-Save_The_Planet/epg-web` | EPG provides 'web' resolved to tn-common/brc-web. |
| Heroes | EPG uses common contract | `uni/tn-Heroes/ap-Save_The_Planet/epg-web` | EPG consumes 'sql' resolved to tn-common/brc-sql. |
| LAB-IAC-USEG | EPG without static path | `uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-APP` | No static path bindings (fvRsPathAtt). |
| LAB-IAC-USEG | EPG without static path | `uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-DB` | No static path bindings (fvRsPathAtt). |
| LAB-IAC-USEG | EPG without static path | `uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-WEB` | No static path bindings (fvRsPathAtt). |
| SnV | Contract scope limits pairs | `uni/tn-SnV/brc-database` | Scope 'application-profile' blocks 12 of 16 provider/consumer combinations (e.g. tn-SnV/ap-Power_Up/epg-Database -> tn-SnV/ap-Chaos/epg-Web); every user still has an in-scope partner. |
| TEST | EPG without static path | `uni/tn-TEST/ap-TEST_M0_ANP/epg-TEST_TEST_EPG` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-TEST_M1_ANP/epg-TEST_TEST_EPG` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-TEST_M1_ANP/epg-TEST_VMGUEST_1_EPG` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-TEST_M2_ANP/epg-TEST_BACKUP_FRONTEND_EPG` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-TEST_M2_ANP/epg-TEST_COMPUTE_HOST_EPG` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-TEST_M2_ANP/epg-TEST_COMPUTE_NFS_EPG` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-TEST_M2_ANP/epg-TEST_COMPUTE_UCS_EPG` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-TEST_M2_ANP/epg-TEST_COMPUTE_VMOTION_EPG` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-TEST_M2_ANP/epg-TEST_GENERAL_LOM_EPG` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-TEST_M2_ANP/epg-TEST_TEST_EPG` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-TEST_M2_ANP/epg-TEST_VMGUEST_1_EPG` | No static path bindings (fvRsPathAtt). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-TEST_M0_COMPUTE_NFS_BD` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-TEST_M0_TEST_BD` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-TEST_M0_VCENTER_BD` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-TEST_M1_BACKUP_FRONTEND_BD` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-TEST_M1_COMPUTE_HOST_BD` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-TEST_M1_COMPUTE_NFS_BD` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-TEST_M1_COMPUTE_UCS_BD` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-TEST_M1_COMPUTE_VMOTION_BD` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-TEST_M1_GENERAL_LOM_BD` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-TEST_M1_TEST_BD` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-TEST_M1_VMGUEST_1_BD` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-TEST_M2_BACKUP_FRONTEND_BD` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-TEST_M2_COMPUTE_HOST_BD` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-TEST_M2_COMPUTE_NFS_BD` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-TEST_M2_COMPUTE_UCS_BD` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-TEST_M2_COMPUTE_VMOTION_BD` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-TEST_M2_GENERAL_LOM_BD` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-TEST_M2_TEST_BD` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-TEST_M2_VMGUEST_1_BD` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| common | AP without EPGs | `uni/tn-common/ap-default` | Application profile contains no EPG. (APIC system default object - informational) |
| common | BD VRF fallback to common | `uni/tn-common/BD-default` | BD has no VRF name (tnFvCtxName empty) and silently falls back to tn-common/ctx-default. (APIC system default object - informational) |
| common | Contract unused | `uni/tn-common/brc-default` | Contract is neither provided nor consumed. (APIC system default object - informational) |
| common | Filter unused | `uni/tn-common/flt-arp` | Filter is not referenced by any contract subject. |
| common | Filter unused | `uni/tn-common/flt-est` | Filter is not referenced by any contract subject. |
| common | Filter unused | `uni/tn-common/flt-icmp` | Filter is not referenced by any contract subject. |
| common | L3 BD without subnet | `uni/tn-common/BD-default` | Unicast routing is enabled but the BD has no subnet (no gateway; IP learning without a subnet). (APIC system default object - informational) |
| common | L3Out VRF fallback to common | `uni/tn-common/out-default` | L3Out has no VRF name and falls back to tn-common/ctx-default. (APIC system default object - informational) |
| common | L3Out without external EPG | `uni/tn-common/out-default` | L3Out has no external EPG (l3extInstP), so no external prefix is classified and no contract can apply. (APIC system default object - informational) |
| common | Permit-any filter | `uni/tn-common/brc-default` | Contract permits ALL traffic via tn-common/flt-default entry default (etherType/protocol unspecified). (APIC system default object - informational) |
| common | VRF unused | `uni/tn-common/ctx-copy` | No bridge domain or L3Out is attached to this VRF. (APIC system default object - informational) |
| mgmt | L3 BD flooding | `uni/tn-mgmt/BD-inb` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| mgmt | VRF unused | `uni/tn-mgmt/ctx-oob` | No bridge domain or L3Out is attached to this VRF. (APIC system default object - informational) |

## nac-test integrity failures

| Suite | Test | Reason |
|---|---|---|
| LAB-IAC-CHAIN | Integrity LAB-IAC-CHAIN: no critical or major faults | Critical/major faults: ['F0467 critical: Configuration failed for uni/tn-LAB-IAC-CHAIN/ap-AP1/epg-EPG-SRV node 101 eth1/37 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG'] |
| LAB-IAC-ESG | Integrity LAB-IAC-ESG: no critical or major faults | Critical/major faults: ['F0467 critical: Configuration failed for uni/tn-LAB-IAC-ESG/ap-AP1/epg-EPG-BASE node 101 eth1/38 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/'] |
| LAB-IAC-USEG | Integrity LAB-IAC-USEG: no critical or major faults | Critical/major faults: ['F0467 critical: Configuration failed for uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-BASE node 101 eth1/38 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG'] |
| LAB-IAC-VLANREUSE | Integrity LAB-IAC-VLANREUSE: no critical or major faults | Critical/major faults: ['F0467 critical: Configuration failed for uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-A node 101 eth1/39 due to Invalid Path Configuration, debug message: invalid-path: Either the E', 'F0467 critical: Configuration failed for uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-B node 101 eth1/40 due to Invalid Path Configuration, debug message: invalid-path: Either the E'] |
| SnV | Integrity SnV: no critical or major faults | Critical/major faults: ['F0467 critical: Configuration failed for uni/tn-SnV/ap-Chaos/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is p', 'F0467 critical: Configuration failed for uni/tn-SnV/ap-Evolution_X/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Por', 'F0467 critical: |
| TEST | Integrity TEST: no critical or major faults | Critical/major faults: ['F0467 critical: Configuration failed for uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-L3OUT_EPG node 201 eth1/49 due to Invalid Path Configuration, debug message: invalid-path: In', 'F0467 critical: Configuration failed for uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-L3OUT_EPG node 201 eth1/50 due to Invalid Path Configuration, debug message: invalid-path: In', 'F0467 critical: |

## Tenant faults (faultInst)

By severity: minor 131, warning 31, critical 17; TCA/threshold faults (context only): 28

| Tenant | Sev | Code | Affected | Description |
|---|---|---|---|---|
| SnV | critical | F0467 | `uni/tn-SnV/ap-Chaos/epg-Web` | Configuration failed for uni/tn-SnV/ap-Chaos/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name SnV_FI-1 |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Evolution_X/epg-Web` | Configuration failed for uni/tn-SnV/ap-Evolution_X/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name Sn |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Power_Up/epg-Web` | Configuration failed for uni/tn-SnV/ap-Power_Up/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name SnV_F |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Rescue/epg-Web` | Configuration failed for uni/tn-SnV/ap-Rescue/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name SnV_FI- |
| LAB-IAC-VLANREUSE | critical | F0467 | `uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-A` | Configuration failed for uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-A node 101 eth1/39 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain |
| LAB-IAC-CHAIN | critical | F0467 | `uni/tn-LAB-IAC-CHAIN/ap-AP1/epg-EPG-SRV` | Configuration failed for uni/tn-LAB-IAC-CHAIN/ap-AP1/epg-EPG-SRV node 101 eth1/37 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain o |
| LAB-IAC-ESG | critical | F0467 | `uni/tn-LAB-IAC-ESG/ap-AP1/epg-EPG-BASE` | Configuration failed for uni/tn-LAB-IAC-ESG/ap-AP1/epg-EPG-BASE node 101 eth1/38 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or |
| LAB-IAC-USEG | critical | F0467 | `uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-BASE` | Configuration failed for uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-BASE node 101 eth1/38 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain o |
| LAB-IAC-VLANREUSE | critical | F0467 | `uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-B` | Configuration failed for uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-B node 101 eth1/40 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain |
| TEST | critical | F0467 | `uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-L3OUT_EPG` | Configuration failed for uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-L3OUT_EPG node 201 eth1/49 due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| TEST | critical | F0467 | `uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-__int_BGP_C9K_M1_L3OUT_topo` | Configuration failed for uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-__int_BGP_C9K_M1_L3OUT_topo node 201 eth1/49 due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| TEST | critical | F0467 | `uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-L3OUT_EPG` | Configuration failed for uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-L3OUT_EPG node 201 eth1/50 due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| TEST | critical | F0467 | `uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-__int_BGP_C9K_M0_M1_L3OUT_topo` | Configuration failed for uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-__int_BGP_C9K_M0_M1_L3OUT_topo node 201 eth1/50 due to Invalid Path Configuration, debug message: invalid-path: Interface does not ex |
| TEST | critical | F0467 | `uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-L3OUT_EPG` | Configuration failed for uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-L3OUT_EPG node 201 eth1/49 due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| TEST | critical | F0467 | `uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-__int_BGP_C9K_M0_M1_L3OUT_topo` | Configuration failed for uni/tn-TEST/out-BGP_C9K_M0_M1_L3OUT/instP-__int_BGP_C9K_M0_M1_L3OUT_topo node 201 eth1/49 due to Invalid Path Configuration, debug message: invalid-path: Interface does not ex |
| TEST | critical | F0467 | `uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-L3OUT_EPG` | Configuration failed for uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-L3OUT_EPG node 201 eth1/50 due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| TEST | critical | F0467 | `uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-__int_BGP_C9K_M1_L3OUT_topo` | Configuration failed for uni/tn-TEST/out-BGP_C9K_M1_L3OUT/instP-__int_BGP_C9K_M1_L3OUT_topo node 201 eth1/50 due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |

Read-only check (aaaLogin + GET). Score = 100 - 10 x broken - 3 x warnings (min 0).
