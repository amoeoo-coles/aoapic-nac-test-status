# ACI tenant logical-integrity report: 2026-11-22

## BROKEN RELATIONS FOUND - 25 broken, 50 warnings (8 of 21 tenants broken: Common, DEV, Heroes, LAB-ACI, My-Lab-1, NKN-IT, PROD, SnV)

- APIC: https://sandboxapicdc.cisco.com (snapshot 2026-11-22 09:25:11 AEDT)
- Generated: 2026-11-22 09:25:23 AEDT
- Scope: 21 tenants on the APIC (7 in baseline, new: CCC-IT, Common, CORDELLISSIMO_NETLAB_Tenant, Demo1, DEV, hocine_VRF, JaimeTenant, LAB-ACI, My-Lab-1, NKN-IT, PROD, python3--303, TN_TESTE, ULISE); infra checked for broken relations + critical/major faults only
- Graph: tenant -> VRF -> BD -> subnet -> AP -> EPG -> contract -> subject -> filter -> entry, plus vzAny, L3Out/external EPG, domains, service graphs, faults

- nac-test integrity suite (templates/tests/integrity): 130 tests, 117 passed, 13 failed

## Per-tenant scorecard

| Tenant | Baseline | VRF | BD | Subnet | AP | EPG | Contract | L3Out | Broken | Warn | Crit/Major faults | Score | Status |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| CCC-IT | NEW | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 97 | WARN |
| common | yes | 2 | 2 | 1 | 3 | 0 | 5 | 1 | 0 | 3 | 0 | 91 | WARN |
| Common | NEW | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 87 | BROKEN |
| CORDELLISSIMO_NETLAB_Tenant | NEW | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 97 | WARN |
| Demo1 | NEW | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 97 | WARN |
| DEV | NEW | 1 | 0 | 0 | 1 | 0 | 0 | 2 | 2 | 1 | 2 | 77 | BROKEN |
| Heroes | yes | 1 | 1 | 2 | 1 | 3 | 0 | 1 | 4 | 0 | 12 | 60 | BROKEN |
| hocine_VRF | NEW | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 97 | WARN |
| infra | yes | 2 | 2 | 1 | 2 | 3 | 0 | 0 | 0 | 0 | 0 | 100 | HEALTHY |
| JaimeTenant | NEW | 1 | 1 | 1 | 3 | 7 | 0 | 0 | 0 | 17 | 0 | 49 | WARN |
| LAB-ACI | NEW | 2 | 3 | 3 | 2 | 4 | 0 | 0 | 1 | 6 | 4 | 72 | BROKEN |
| mgmt | yes | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 94 | WARN |
| My-Lab-1 | NEW | 1 | 1 | 1 | 1 | 2 | 2 | 0 | 2 | 1 | 0 | 77 | BROKEN |
| NKN-IT | NEW | 1 | 1 | 1 | 1 | 3 | 3 | 0 | 5 | 4 | 0 | 38 | BROKEN |
| oneaciapp | yes | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 97 | WARN |
| PROD | NEW | 1 | 2 | 2 | 1 | 2 | 1 | 0 | 2 | 3 | 2 | 71 | BROKEN |
| python3--303 | NEW | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 97 | WARN |
| ROR | yes | 2 | 3 | 5 | 1 | 3 | 3 | 0 | 0 | 4 | 0 | 88 | WARN |
| SnV | yes | 1 | 1 | 1 | 4 | 8 | 2 | 0 | 8 | 1 | 36 | 17 | BROKEN |
| TN_TESTE | NEW | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 100 | HEALTHY |
| ULISE | NEW | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 97 | WARN |

## Broken relations (25)

| Tenant | Check | Object DN | Why | Fix |
|---|---|---|---|---|
| Common | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-Common/out-LOP` | Configuration failed for uni/tn-Common/out-LOP node 101 eth1/1 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| DEV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-DEV/out-DevLab` | Configuration failed for uni/tn-DEV/out-DevLab node 101 eth1/2 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| DEV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-DEV/out-DevTransit` | Configuration failed for uni/tn-DEV/out-DevTransit node 101 eth1/3 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| Heroes | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-Heroes/ap-Save_The_Planet/epg-app` | Configuration failed for uni/tn-Heroes/ap-Save_The_Planet/epg-app node 101 Heroes_FI-2B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| Heroes | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-Heroes/ap-Save_The_Planet/epg-db` | Configuration failed for uni/tn-Heroes/ap-Save_The_Planet/epg-db node 101 Heroes_FI-2B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| Heroes | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-Heroes/ap-Save_The_Planet/epg-web` | Configuration failed for uni/tn-Heroes/ap-Save_The_Planet/epg-web node 101 Heroes_FI-2A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| Heroes | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-Heroes/out-Heroes_external_corporate` | Configuration failed for uni/tn-Heroes/out-Heroes_external_corporate node 101 eth1/47 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| LAB-ACI | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-LAB-ACI/ap-ACI-BD1/epg-ACI-EPG1` | Configuration failed for uni/tn-LAB-ACI/ap-ACI-BD1/epg-ACI-EPG1 node 101 eth1/33 due to Invalid Path Configuration,Invalid VLAN Configuration, debug message: invalid-vlan: vlan-30 :Either the EpG is not associated with a domain or the domain does not have this vlan assigned to it;invalid-path: Eithe | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| My-Lab-1 | Contract without subjects | `uni/tn-My-Lab-1/brc-WEB-TO-DB` | Contract has no subject, so it permits nothing. | Add a subject with specific filters, or delete the contract. |
| My-Lab-1 | Subject without filters | `uni/tn-My-Lab-1/brc-Web-to-DB/subj-DB-Access` | Contract subject has no filter, so it permits nothing. | Attach specific filters to the subject. |
| NKN-IT | BD VRF missing-target | `uni/tn-NKN-IT/BD-BD_IT` | BD points to VRF 'NKN-IT' which does not exist in tenant NKN-IT or in tenant common (state missing-target). The BD and every EPG in it cannot be deployed. | Create VRF 'NKN-IT' in NKN-IT (or common), or point the BD to an existing VRF. |
| NKN-IT | EPG chain broken (BD has no VRF) | `uni/tn-NKN-IT/ap-AP_IT/epg-EPG_APP` | EPG -> tn-NKN-IT/BD-BD_IT resolves, but that BD's VRF 'NKN-IT' is missing, so the EPG cannot be deployed (APIC fault F0523 'Context Not present'). | Fix the VRF of tn-NKN-IT/BD-BD_IT first; the EPG recovers automatically. |
| NKN-IT | EPG chain broken (BD has no VRF) | `uni/tn-NKN-IT/ap-AP_IT/epg-EPG_DB` | EPG -> tn-NKN-IT/BD-BD_IT resolves, but that BD's VRF 'NKN-IT' is missing, so the EPG cannot be deployed (APIC fault F0523 'Context Not present'). | Fix the VRF of tn-NKN-IT/BD-BD_IT first; the EPG recovers automatically. |
| NKN-IT | EPG chain broken (BD has no VRF) | `uni/tn-NKN-IT/ap-AP_IT/epg-EPG_WEB` | EPG -> tn-NKN-IT/BD-BD_IT resolves, but that BD's VRF 'NKN-IT' is missing, so the EPG cannot be deployed (APIC fault F0523 'Context Not present'). | Fix the VRF of tn-NKN-IT/BD-BD_IT first; the EPG recovers automatically. |
| NKN-IT | Subject without filters | `uni/tn-NKN-IT/brc-CON_APP_DB/subj-SUB_APP_DB` | Contract subject has no filter, so it permits nothing. | Attach specific filters to the subject. |
| PROD | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-PROD/ap-APP-PROFILE/epg-DB-EPG` | Configuration failed for uni/tn-PROD/ap-APP-PROFILE/epg-DB-EPG node 101 eth1/11 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name INT-GP-PO; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| PROD | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-PROD/ap-APP-PROFILE/epg-WEB-EPG` | Configuration failed for uni/tn-PROD/ap-APP-PROFILE/epg-WEB-EPG node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name INT-GP-PO; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Chaos/epg-Database` | Configuration failed for uni/tn-SnV/ap-Chaos/epg-Database node 101 SnV_FI-1A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Chaos/epg-Web` | Configuration failed for uni/tn-SnV/ap-Chaos/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name INT-GP-PO; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Evolution_X/epg-Database` | Configuration failed for uni/tn-SnV/ap-Evolution_X/epg-Database node 101 SnV_FI-1A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Evolution_X/epg-Web` | Configuration failed for uni/tn-SnV/ap-Evolution_X/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name INT-GP-PO; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Power_Up/epg-Database` | Configuration failed for uni/tn-SnV/ap-Power_Up/epg-Database node 101 SnV_FI-1B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Power_Up/epg-Web` | Configuration failed for uni/tn-SnV/ap-Power_Up/epg-Web node 101 SnV_FI-1A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Rescue/epg-Database` | Configuration failed for uni/tn-SnV/ap-Rescue/epg-Database node 101 SnV_FI-1B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Rescue/epg-Web` | Configuration failed for uni/tn-SnV/ap-Rescue/epg-Web node 101 SnV_FI-1A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |

## Warnings (50)

| Tenant | Check | Object DN | Why | Fix |
|---|---|---|---|---|
| CCC-IT | EPG isolated (no contracts) | `uni/tn-CCC-IT/ap-AP_BMS/epg-EPG_APP_BMS` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| CORDELLISSIMO_NETLAB_Tenant | Tenant empty | `uni/tn-CORDELLISSIMO_NETLAB_Tenant` | Tenant has no VRF, BD, application profile, contract or L3Out. | Delete the tenant if it is no longer needed, or bring it under NaC with its intended objects. |
| Common | External EPG without contracts | `uni/tn-Common/out-LOP/instP-LOP_L3OUT` | External EPG has no contracts, so no traffic is permitted between the outside and internal EPGs. | Provide/consume the contracts for the external flows. |
| DEV | AP without EPGs | `uni/tn-DEV/ap-Dev-AP` | Application profile contains no EPG. | Remove the empty application profile or add its EPGs. |
| Demo1 | AP without EPGs | `uni/tn-Demo1/ap-app-demo1` | Application profile contains no EPG. | Remove the empty application profile or add its EPGs. |
| JaimeTenant | AP without EPGs | `uni/tn-JaimeTenant/ap-TELEMETRY` | Application profile contains no EPG. | Remove the empty application profile or add its EPGs. |
| JaimeTenant | AP without EPGs | `uni/tn-JaimeTenant/ap-WEBSITE` | Application profile contains no EPG. | Remove the empty application profile or add its EPGs. |
| JaimeTenant | BD unused | `uni/tn-JaimeTenant/BD-Task_122_BD` | No EPG is attached to this bridge domain. | Remove the BD or attach the intended EPGs. |
| JaimeTenant | EPG BD fallback to common | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-Associate` | EPG has no BD name and falls back to tn-common/BD-default. | Set the BD explicitly on the EPG. |
| JaimeTenant | EPG BD fallback to common | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-Expert` | EPG has no BD name and falls back to tn-common/BD-default. | Set the BD explicitly on the EPG. |
| JaimeTenant | EPG BD fallback to common | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-Professional` | EPG has no BD name and falls back to tn-common/BD-default. | Set the BD explicitly on the EPG. |
| JaimeTenant | EPG BD fallback to common | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-Specialist` | EPG has no BD name and falls back to tn-common/BD-default. | Set the BD explicitly on the EPG. |
| JaimeTenant | EPG BD fallback to common | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-USER_epg` | EPG has no BD name and falls back to tn-common/BD-default. | Set the BD explicitly on the EPG. |
| JaimeTenant | EPG BD fallback to common | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-app_epg` | EPG has no BD name and falls back to tn-common/BD-default. | Set the BD explicitly on the EPG. |
| JaimeTenant | EPG BD fallback to common | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-web_epg` | EPG has no BD name and falls back to tn-common/BD-default. | Set the BD explicitly on the EPG. |
| JaimeTenant | EPG isolated (no contracts) | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-Associate` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| JaimeTenant | EPG isolated (no contracts) | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-Expert` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| JaimeTenant | EPG isolated (no contracts) | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-Professional` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| JaimeTenant | EPG isolated (no contracts) | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-Specialist` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| JaimeTenant | EPG isolated (no contracts) | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-USER_epg` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| JaimeTenant | EPG isolated (no contracts) | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-app_epg` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| JaimeTenant | EPG isolated (no contracts) | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-web_epg` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| LAB-ACI | BD unused | `uni/tn-LAB-ACI/BD-Lab-Web-BD` | No EPG is attached to this bridge domain. | Remove the BD or attach the intended EPGs. |
| LAB-ACI | EPG isolated (no contracts) | `uni/tn-LAB-ACI/ap-ACI-BD1/epg-ACI-EPG1` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| LAB-ACI | EPG isolated (no contracts) | `uni/tn-LAB-ACI/ap-ACI-BD1/epg-LAB-EPG2` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| LAB-ACI | EPG isolated (no contracts) | `uni/tn-LAB-ACI/ap-LAB-AP02/epg-LAB-EPG3` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| LAB-ACI | EPG isolated (no contracts) | `uni/tn-LAB-ACI/ap-LAB-AP02/epg-LAB-EPG4` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| LAB-ACI | L3 BD without subnet | `uni/tn-LAB-ACI/BD-LAB-BD2` | Unicast routing is enabled but the BD has no subnet (no gateway; IP learning without a subnet). | Add the gateway subnet, or disable unicast routing if the BD is meant to be Layer-2 only. |
| My-Lab-1 | Contract unused | `uni/tn-My-Lab-1/brc-WEB-TO-DB` | Contract is neither provided nor consumed. | Delete it or attach it to the intended provider and consumer EPGs. |
| NKN-IT | Contract unused | `uni/tn-NKN-IT/brc-CON-APP-DB` | Contract is neither provided nor consumed. | Delete it or attach it to the intended provider and consumer EPGs. |
| NKN-IT | Contract unused | `uni/tn-NKN-IT/brc-CON_APP_DB` | Contract is neither provided nor consumed. | Delete it or attach it to the intended provider and consumer EPGs. |
| NKN-IT | EPG isolated (no contracts) | `uni/tn-NKN-IT/ap-AP_IT/epg-EPG_DB` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| NKN-IT | VRF unused | `uni/tn-NKN-IT/ctx-VRF-IT` | No bridge domain or L3Out is attached to this VRF. | Remove the VRF or attach the BDs that should live in it. |
| PROD | Contract provided, never consumed | `uni/tn-PROD/brc-WEB-TO-DB` | Provided by 1 object(s) (e.g. tn-PROD/ap-APP-PROFILE/epg-DB-EPG) but no consumer, so it permits no flow. | Add the consumer EPG(s) or remove the provider relation. |
| PROD | EPG isolated (no contracts) | `uni/tn-PROD/ap-APP-PROFILE/epg-WEB-EPG` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| PROD | Permit-any filter | `uni/tn-PROD/brc-WEB-TO-DB` | Contract permits ALL traffic via tn-PROD/flt-WEB-DB-FILTER entry ALLOW-IP (etherType/protocol unspecified). | Replace with specific filters (protocol + destination port), e.g. tcp/443; keep 'common/default' for lab use only. |
| ROR | Contract provided, never consumed | `uni/tn-ROR/brc-ALLOW_ICMP_Ct` | Provided by 1 object(s) (e.g. tn-ROR/ctx-ROR_VRF/any) but no consumer, so it permits no flow. | Add the consumer EPG(s) or remove the provider relation. |
| ROR | Contract provided, never consumed | `uni/tn-ROR/brc-WEB_TO_OUTSIDE` | Provided by 1 object(s) (e.g. tn-ROR/ap-ROR_WEB_AP/epg-ROR_WEB_EPG) but no consumer, so it permits no flow. | Add the consumer EPG(s) or remove the provider relation. |
| ROR | EPG isolated (no contracts) | `uni/tn-ROR/ap-ROR_WEB_AP/epg-VLAN_10` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| ROR | vzAny contract | `uni/tn-ROR/ctx-ROR_VRF` | vzAny provides 1 / consumes 0 contract(s) (ALLOW_ICMP_Ct); this applies to EVERY EPG and external EPG in the VRF. | Confirm the vzAny relation is intended (common for shared services such as DNS/NTP/ICMP); keep its filters specific. |
| SnV | Contract provided, never consumed | `uni/tn-SnV/brc-web` | Provided by 4 object(s) (e.g. tn-SnV/ap-Chaos/epg-Web) but no consumer, so it permits no flow. | Add the consumer EPG(s) or remove the provider relation. |
| ULISE | VRF unused | `uni/tn-ULISE/ctx-vrf1` | No bridge domain or L3Out is attached to this VRF. | Remove the VRF or attach the BDs that should live in it. |
| common | AP without EPGs | `uni/tn-common/ap-kyletesting` | Application profile contains no EPG. | Remove the empty application profile or add its EPGs. |
| common | AP without EPGs | `uni/tn-common/ap-testingnew` | Application profile contains no EPG. | Remove the empty application profile or add its EPGs. |
| common | Permit-any filter | `uni/tn-common/brc-transit_Dev_contract` | Contract permits ALL traffic via tn-common/flt-default entry default (etherType/protocol unspecified). | Replace with specific filters (protocol + destination port), e.g. tcp/443; keep 'common/default' for lab use only. |
| hocine_VRF | Tenant empty | `uni/tn-hocine_VRF` | Tenant has no VRF, BD, application profile, contract or L3Out. | Delete the tenant if it is no longer needed, or bring it under NaC with its intended objects. |
| mgmt | BD unused | `uni/tn-mgmt/BD-inb` | No EPG is attached to this bridge domain. | Remove the BD or attach the intended EPGs. |
| mgmt | L3 BD without subnet | `uni/tn-mgmt/BD-inb` | Unicast routing is enabled but the BD has no subnet (no gateway; IP learning without a subnet). | Add the gateway subnet, or disable unicast routing if the BD is meant to be Layer-2 only. |
| oneaciapp | Tenant empty | `uni/tn-oneaciapp` | Tenant has no VRF, BD, application profile, contract or L3Out. | Delete the tenant if it is no longer needed, or bring it under NaC with its intended objects. |
| python3--303 | VRF unused | `uni/tn-python3--303/ctx-python3--303` | No bridge domain or L3Out is attached to this VRF. | Remove the VRF or attach the BDs that should live in it. |

## Recommendations to look good

1. **Fix the broken relations first** - found: 25 broken relation(s) in 8 tenant(s): Critical fault F0467 (EPG deployment on path failed) (18); EPG chain broken (BD has no VRF) (3); Subject without filters (2); Contract without subjects (1); BD VRF missing-target (1)  
   Do: Create the missing targets (VRF, domain, L3Out, device context) or remove the stale relations; missing-target objects never deploy and APIC may silently fall back to tn-common defaults.
2. **Contract design: no permit-any, keep vzAny/preferred groups deliberate** - found: Permit-any filter: 3 (e.g. tn-PROD/brc-WEB-TO-DB, tn-common/brc-transit_Dev_contract); vzAny contract: 1 (e.g. tn-ROR/ctx-ROR_VRF)  
   Do: Use specific filters (protocol + destination port, stateful where possible) instead of common/default or 'ip any'; reserve vzAny for shared services (DNS/NTP/ICMP) with narrow filters; keep every VRF enforced; avoid preferred groups except for migrations.
3. **Every contract needs both a provider and a consumer; remove dead/duplicate contracts** - found: Contract provided, never consumed: 5 (e.g. tn-PROD/brc-WEB-TO-DB, tn-ROR/brc-ALLOW_ICMP_Ct); Contract unused: 3 (e.g. tn-My-Lab-1/brc-WEB-TO-DB, tn-NKN-IT/brc-CON-APP-DB); EPG isolated (no contracts): 15 (e.g. tn-CCC-IT/ap-AP_BMS/epg-EPG_APP_BMS, tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-Associate); External EPG without contracts: 1 (e.g. tn-Common/out-LOP/instP-LOP_L3OUT)  
   Do: Model each flow as provider (server side) + consumer (client side) in NaC; delete unused and duplicate contracts (e.g. *-OLD) so the policy matches the intent.
4. **Match contract scope to real usage** - found: scope mismatch: 0, wider than needed: 1  
   Do: Use 'context' by default, 'tenant'/'global' only for inter-VRF/tenant flows (with shared subnets).
5. **Make BD settings match their role (L2 vs L3)** - found: L3 BD without subnet: 3 (e.g. tn-LAB-ACI/BD-LAB-BD2, tn-mgmt/BD-inb); L3 BD flooding: 8 (e.g. tn-CCC-IT/BD-BD_BMS, tn-My-Lab-1/BD-VRF-1)  
   Do: L3 BD: unicast routing + gateway subnet, hardware proxy, ARP flooding off, limit IP learning to subnet. L2 BD: unicast routing off, ARP flooding on, unknown unicast flood, no subnets.
6. **Clean up unused objects** - found: Tenant empty: 3; VRF unused: 5; BD unused: 3; AP without EPGs: 7; Filter unused: 3; L3Out without external EPG: 1  
   Do: Delete leftovers or bring them under NaC; unused objects hide real intent and drift.
7. **Add descriptions** - found: 101 of 118 VRF/BD/AP/EPG/contract/filter/L3Out objects have no description.  
   Do: Set descr on every object (NaC: description:) - owner, purpose, ticket/change ID.
8. **Tag ownership (annotations) for NaC** - found: 106 of 118 objects have no annotation; in use: 'orchestrator:terraform' x12.  
   Do: Push everything through NaC/Terraform so objects carry 'orchestrator:terraform' (or a tag such as nac:owner=<team>); objects without it are hand-made and drift-prone.
9. **Adopt one naming convention** - found: name styles in use: Mixed 41, UPPER_SNAKE 53, lower 24; 1 generic/VLAN/IP-style names (e.g. tn-common/ap-testingnew).  
   Do: e.g. <app>_VRF, <app>_<tier>_BD, <app>_AP, <tier>_EPG, <consumer>-to-<provider>_CON, <proto>-<port>_FLT; enforce it in the NaC schema/linting.
10. **Bind EPGs to a domain** - found: no domain: 17, missing domain: 0  
   Do: Every EPG that should carry endpoints needs a physical/VMM domain whose VLAN pool covers the encap.

## Informational (65)

| Tenant | Check | Object DN | Note |
|---|---|---|---|
| CCC-IT | EPG without domain | `uni/tn-CCC-IT/ap-AP_BMS/epg-EPG_APP_BMS` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| CCC-IT | EPG without static path | `uni/tn-CCC-IT/ap-AP_BMS/epg-EPG_APP_BMS` | No static path bindings (fvRsPathAtt). |
| CCC-IT | L3 BD flooding | `uni/tn-CCC-IT/BD-BD_BMS` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| Heroes | EPG uses common contract | `uni/tn-Heroes/ap-Save_The_Planet/epg-app` | EPG provides 'power_up' resolved to tn-common/brc-power_up. |
| Heroes | EPG uses common contract | `uni/tn-Heroes/ap-Save_The_Planet/epg-app` | EPG consumes 'sql' resolved to tn-common/brc-sql. |
| Heroes | EPG uses common contract | `uni/tn-Heroes/ap-Save_The_Planet/epg-db` | EPG provides 'sql' resolved to tn-common/brc-sql. |
| Heroes | EPG uses common contract | `uni/tn-Heroes/ap-Save_The_Planet/epg-web` | EPG provides 'web' resolved to tn-common/brc-web. |
| Heroes | EPG uses common contract | `uni/tn-Heroes/ap-Save_The_Planet/epg-web` | EPG consumes 'sql' resolved to tn-common/brc-sql. |
| JaimeTenant | EPG without domain | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-Associate` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| JaimeTenant | EPG without domain | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-Expert` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| JaimeTenant | EPG without domain | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-Professional` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| JaimeTenant | EPG without domain | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-Specialist` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| JaimeTenant | EPG without domain | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-USER_epg` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| JaimeTenant | EPG without domain | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-app_epg` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| JaimeTenant | EPG without domain | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-web_epg` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| JaimeTenant | EPG without static path | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-Associate` | No static path bindings (fvRsPathAtt). |
| JaimeTenant | EPG without static path | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-Expert` | No static path bindings (fvRsPathAtt). |
| JaimeTenant | EPG without static path | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-Professional` | No static path bindings (fvRsPathAtt). |
| JaimeTenant | EPG without static path | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-Specialist` | No static path bindings (fvRsPathAtt). |
| JaimeTenant | EPG without static path | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-USER_epg` | No static path bindings (fvRsPathAtt). |
| JaimeTenant | EPG without static path | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-app_epg` | No static path bindings (fvRsPathAtt). |
| JaimeTenant | EPG without static path | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-web_epg` | No static path bindings (fvRsPathAtt). |
| LAB-ACI | EPG without domain | `uni/tn-LAB-ACI/ap-LAB-AP02/epg-LAB-EPG3` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| LAB-ACI | EPG without static path | `uni/tn-LAB-ACI/ap-ACI-BD1/epg-LAB-EPG2` | No static path bindings (fvRsPathAtt). |
| LAB-ACI | EPG without static path | `uni/tn-LAB-ACI/ap-LAB-AP02/epg-LAB-EPG3` | No static path bindings (fvRsPathAtt). |
| LAB-ACI | EPG without static path | `uni/tn-LAB-ACI/ap-LAB-AP02/epg-LAB-EPG4` | No static path bindings (fvRsPathAtt). |
| My-Lab-1 | EPG without domain | `uni/tn-My-Lab-1/ap-App/epg-DB-EPG` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| My-Lab-1 | EPG without domain | `uni/tn-My-Lab-1/ap-App/epg-Web-EPG` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| My-Lab-1 | EPG without static path | `uni/tn-My-Lab-1/ap-App/epg-DB-EPG` | No static path bindings (fvRsPathAtt). |
| My-Lab-1 | EPG without static path | `uni/tn-My-Lab-1/ap-App/epg-Web-EPG` | No static path bindings (fvRsPathAtt). |
| My-Lab-1 | L3 BD flooding | `uni/tn-My-Lab-1/BD-VRF-1` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| NKN-IT | EPG without domain | `uni/tn-NKN-IT/ap-AP_IT/epg-EPG_APP` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| NKN-IT | EPG without domain | `uni/tn-NKN-IT/ap-AP_IT/epg-EPG_DB` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| NKN-IT | EPG without domain | `uni/tn-NKN-IT/ap-AP_IT/epg-EPG_WEB` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| NKN-IT | EPG without static path | `uni/tn-NKN-IT/ap-AP_IT/epg-EPG_APP` | No static path bindings (fvRsPathAtt). |
| NKN-IT | EPG without static path | `uni/tn-NKN-IT/ap-AP_IT/epg-EPG_DB` | No static path bindings (fvRsPathAtt). |
| NKN-IT | EPG without static path | `uni/tn-NKN-IT/ap-AP_IT/epg-EPG_WEB` | No static path bindings (fvRsPathAtt). |
| NKN-IT | L3 BD flooding | `uni/tn-NKN-IT/BD-BD_IT` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-BD-DB` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-BD-WEB` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| ROR | EPG without domain | `uni/tn-ROR/ap-ROR_WEB_AP/epg-ROR_DB_EPG` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| ROR | EPG without domain | `uni/tn-ROR/ap-ROR_WEB_AP/epg-ROR_WEB_EPG` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| ROR | EPG without domain | `uni/tn-ROR/ap-ROR_WEB_AP/epg-VLAN_10` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| ROR | EPG without static path | `uni/tn-ROR/ap-ROR_WEB_AP/epg-ROR_DB_EPG` | No static path bindings (fvRsPathAtt). |
| ROR | EPG without static path | `uni/tn-ROR/ap-ROR_WEB_AP/epg-ROR_WEB_EPG` | No static path bindings (fvRsPathAtt). |
| ROR | EPG without static path | `uni/tn-ROR/ap-ROR_WEB_AP/epg-VLAN_10` | No static path bindings (fvRsPathAtt). |
| ROR | L3 BD flooding | `uni/tn-ROR/BD-BG_OUT` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| ROR | L3 BD flooding | `uni/tn-ROR/BD-ROR_DB_BD` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| ROR | L3 BD flooding | `uni/tn-ROR/BD-ROR_WEB_BD` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| SnV | Contract scope limits pairs | `uni/tn-SnV/brc-database` | Scope 'application-profile' blocks 12 of 16 provider/consumer combinations (e.g. tn-SnV/ap-Power_Up/epg-Database -> tn-SnV/ap-Chaos/epg-Web); every user still has an in-scope partner. |
| TN_TESTE | EPG uses common contract | `uni/tn-TN_TESTE/ap-APP_TESTE/epg-EPG_TESTE` | EPG provides 'default' resolved to tn-common/brc-default. |
| TN_TESTE | EPG without static path | `uni/tn-TN_TESTE/ap-APP_TESTE/epg-EPG_TESTE` | No static path bindings (fvRsPathAtt). |
| common | AP without EPGs | `uni/tn-common/ap-default` | Application profile contains no EPG. (APIC system default object - informational) |
| common | BD VRF fallback to common | `uni/tn-common/BD-default` | BD has no VRF name (tnFvCtxName empty) and silently falls back to tn-common/ctx-default. (APIC system default object - informational) |
| common | Contract provided, never consumed | `uni/tn-common/brc-default` | Provided by 1 object(s) (e.g. tn-TN_TESTE/ap-APP_TESTE/epg-EPG_TESTE) but no consumer, so it permits no flow. (APIC system default object - informational) |
| common | Contract scope wider than used | `uni/tn-common/brc-transit_Dev_contract` | Scope 'global' but all users are in one VRF (tn-DEV/ctx-Dev). |
| common | Filter unused | `uni/tn-common/flt-arp` | Filter is not referenced by any contract subject. |
| common | Filter unused | `uni/tn-common/flt-est` | Filter is not referenced by any contract subject. |
| common | Filter unused | `uni/tn-common/flt-icmp` | Filter is not referenced by any contract subject. |
| common | L3 BD without subnet | `uni/tn-common/BD-default` | Unicast routing is enabled but the BD has no subnet (no gateway; IP learning without a subnet). (APIC system default object - informational) |
| common | L3Out VRF fallback to common | `uni/tn-common/out-default` | L3Out has no VRF name and falls back to tn-common/ctx-default. (APIC system default object - informational) |
| common | L3Out without external EPG | `uni/tn-common/out-default` | L3Out has no external EPG (l3extInstP), so no external prefix is classified and no contract can apply. (APIC system default object - informational) |
| common | Permit-any filter | `uni/tn-common/brc-default` | Contract permits ALL traffic via tn-common/flt-default entry default (etherType/protocol unspecified). (APIC system default object - informational) |
| common | VRF unused | `uni/tn-common/ctx-copy` | No bridge domain or L3Out is attached to this VRF. (APIC system default object - informational) |
| mgmt | VRF unused | `uni/tn-mgmt/ctx-oob` | No bridge domain or L3Out is attached to this VRF. (APIC system default object - informational) |

## nac-test integrity failures

| Suite | Test | Reason |
|---|---|---|
| DEV | Integrity DEV: no critical or major faults | Critical/major faults: ['F0467 critical: Configuration failed for uni/tn-DEV/out-DevLab node 101 eth1/2 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not assoc', 'F0467 critical: Configuration failed for uni/tn-DEV/out-DevTransit node 101 eth1/3 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not a'] |
| Heroes | Integrity Heroes: no critical or major faults | Critical/major faults: ['F0467 critical: Configuration failed for uni/tn-Heroes/ap-Save_The_Planet/epg-app node 101 Heroes_FI-2B due to Invalid Path Configuration, debug message: invalid-path: Interfac', 'F0467 critical: Configuration failed for uni/tn-Heroes/ap-Save_The_Planet/epg-app node 102 Heroes_FI-2B due to Invalid Path Configuration, debug message: invalid-path: Interfac', 'F0467 critical: |
| LAB-ACI | Integrity LAB-ACI: no critical or major faults | Critical/major faults: ['F0467 critical: Configuration failed for uni/tn-LAB-ACI/ap-ACI-BD1/epg-ACI-EPG1 node 101 eth1/33 due to Invalid Path Configuration,Invalid VLAN Configuration, debug message: in', 'F0467 critical: Configuration failed for uni/tn-LAB-ACI/ap-ACI-BD1/epg-ACI-EPG1 node 101 eth1/34 due to Invalid Path Configuration,Invalid VLAN Configuration, debug message: in', 'F0467 critical: |
| My-Lab-1 | Integrity contract My-Lab-1/Web-to-DB: subjects and filters | Subjects without filters: ['uni/tn-My-Lab-1/brc-Web-to-DB/subj-DB-Access'] |
| My-Lab-1 | Integrity contract My-Lab-1/WEB-TO-DB: subjects and filters | Contract uni/tn-My-Lab-1/brc-WEB-TO-DB has no subjects (permits nothing) |
| NKN-IT | Integrity NKN-IT: all named relations resolve | Unresolved relations: ['uni/tn-NKN-IT/BD-BD_IT/rsctx (state=missing-target, stateQual=none, tDn=-)'] |
| NKN-IT | Integrity BD NKN-IT/BD_IT: VRF resolves | uni/tn-NKN-IT/BD-BD_IT/rsctx is 'missing-target' (target fvCtx not found): missing-target != formed |
| NKN-IT | Integrity EPG NKN-IT/AP_IT/EPG_WEB: BD and VRF chain resolves | uni/tn-NKN-IT/BD-BD_IT/rsctx is 'missing-target' (target fvCtx not found): missing-target != formed |
| NKN-IT | Integrity EPG NKN-IT/AP_IT/EPG_APP: BD and VRF chain resolves | uni/tn-NKN-IT/BD-BD_IT/rsctx is 'missing-target' (target fvCtx not found): missing-target != formed |
| NKN-IT | Integrity EPG NKN-IT/AP_IT/EPG_DB: BD and VRF chain resolves | uni/tn-NKN-IT/BD-BD_IT/rsctx is 'missing-target' (target fvCtx not found): missing-target != formed |
| NKN-IT | Integrity contract NKN-IT/CON_APP_DB: subjects and filters | Subjects without filters: ['uni/tn-NKN-IT/brc-CON_APP_DB/subj-SUB_APP_DB'] |
| PROD | Integrity PROD: no critical or major faults | Critical/major faults: ['F0467 critical: Configuration failed for uni/tn-PROD/ap-APP-PROFILE/epg-DB-EPG node 101 eth1/11 due to Port is Member of Port Channel, debug message: port-part-of-port-channel:', 'F0467 critical: Configuration failed for uni/tn-PROD/ap-APP-PROFILE/epg-WEB-EPG node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel'] |
| SnV | Integrity SnV: no critical or major faults | Critical/major faults: ['F0467 critical: Configuration failed for uni/tn-SnV/ap-Chaos/epg-Database node 101 SnV_FI-1A due to Invalid Path Configuration, debug message: invalid-path: Interface does not ', 'F0467 critical: Configuration failed for uni/tn-SnV/ap-Chaos/epg-Database node 101 SnV_FI-1B due to Invalid Path Configuration, debug message: invalid-path: Interface does not ', 'F0467 critical: |

## Tenant faults (faultInst)

By severity: warning 1, minor 3, critical 57; TCA/threshold faults (context only): 0

| Tenant | Sev | Code | Affected | Description |
|---|---|---|---|---|
| SnV | critical | F0467 | `uni/tn-SnV/ap-Chaos/epg-Database` | Configuration failed for uni/tn-SnV/ap-Chaos/epg-Database node 101 SnV_FI-1A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Rescue/epg-Web` | Configuration failed for uni/tn-SnV/ap-Rescue/epg-Web node 101 SnV_FI-1A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| DEV | critical | F0467 | `uni/tn-DEV/out-DevLab` | Configuration failed for uni/tn-DEV/out-DevLab node 101 eth1/2 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does n |
| Common | critical | F0467 | `uni/tn-Common/out-LOP` | Configuration failed for uni/tn-Common/out-LOP node 101 eth1/1 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does n |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Evolution_X/epg-Database` | Configuration failed for uni/tn-SnV/ap-Evolution_X/epg-Database node 101 SnV_FI-1A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Power_Up/epg-Web` | Configuration failed for uni/tn-SnV/ap-Power_Up/epg-Web node 101 SnV_FI-1A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| PROD | critical | F0467 | `uni/tn-PROD/ap-APP-PROFILE/epg-WEB-EPG` | Configuration failed for uni/tn-PROD/ap-APP-PROFILE/epg-WEB-EPG node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with na |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Evolution_X/epg-Web` | Configuration failed for uni/tn-SnV/ap-Evolution_X/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name IN |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Rescue/epg-Web` | Configuration failed for uni/tn-SnV/ap-Rescue/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name INT-GP- |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Power_Up/epg-Web` | Configuration failed for uni/tn-SnV/ap-Power_Up/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name INT-G |
| DEV | critical | F0467 | `uni/tn-DEV/out-DevTransit` | Configuration failed for uni/tn-DEV/out-DevTransit node 101 eth1/3 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain do |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Chaos/epg-Web` | Configuration failed for uni/tn-SnV/ap-Chaos/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name INT-GP-P |
| PROD | critical | F0467 | `uni/tn-PROD/ap-APP-PROFILE/epg-DB-EPG` | Configuration failed for uni/tn-PROD/ap-APP-PROFILE/epg-DB-EPG node 101 eth1/11 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with nam |
| LAB-ACI | critical | F0467 | `uni/tn-LAB-ACI/ap-ACI-BD1/epg-ACI-EPG1` | Configuration failed for uni/tn-LAB-ACI/ap-ACI-BD1/epg-ACI-EPG1 node 101 eth1/33 due to Invalid Path Configuration,Invalid VLAN Configuration, debug message: invalid-vlan: vlan-30 :Either the EpG is n |
| LAB-ACI | critical | F0467 | `uni/tn-LAB-ACI/ap-ACI-BD1/epg-ACI-EPG1` | Configuration failed for uni/tn-LAB-ACI/ap-ACI-BD1/epg-ACI-EPG1 node 101 eth1/34 due to Invalid Path Configuration,Invalid VLAN Configuration, debug message: invalid-vlan: vlan-34 :Either the EpG is n |
| LAB-ACI | critical | F0467 | `uni/tn-LAB-ACI/ap-ACI-BD1/epg-ACI-EPG1` | Configuration failed for uni/tn-LAB-ACI/ap-ACI-BD1/epg-ACI-EPG1 node 101 eth1/35 due to Invalid Path Configuration,Invalid VLAN Configuration, debug message: invalid-vlan: vlan-90 :Either the EpG is n |
| LAB-ACI | critical | F0467 | `uni/tn-LAB-ACI/ap-ACI-BD1/epg-ACI-EPG1` | Configuration failed for uni/tn-LAB-ACI/ap-ACI-BD1/epg-ACI-EPG1 node 101 eth1/36 due to Invalid Path Configuration,Invalid VLAN Configuration, debug message: invalid-vlan: vlan-70 :Either the EpG is n |
| Heroes | critical | F0467 | `uni/tn-Heroes/out-Heroes_external_corporate` | Configuration failed for uni/tn-Heroes/out-Heroes_external_corporate node 101 eth1/47 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a doma |
| Heroes | critical | F0467 | `uni/tn-Heroes/ap-Save_The_Planet/epg-app` | Configuration failed for uni/tn-Heroes/ap-Save_The_Planet/epg-app node 101 Heroes_FI-2B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| Heroes | critical | F0467 | `uni/tn-Heroes/ap-Save_The_Planet/epg-db` | Configuration failed for uni/tn-Heroes/ap-Save_The_Planet/epg-db node 101 Heroes_FI-2B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| Heroes | critical | F0467 | `uni/tn-Heroes/ap-Save_The_Planet/epg-web` | Configuration failed for uni/tn-Heroes/ap-Save_The_Planet/epg-web node 101 Heroes_FI-2A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| Heroes | critical | F0467 | `uni/tn-Heroes/ap-Save_The_Planet/epg-db` | Configuration failed for uni/tn-Heroes/ap-Save_The_Planet/epg-db node 101 Heroes_FI-2A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| Heroes | critical | F0467 | `uni/tn-Heroes/ap-Save_The_Planet/epg-web` | Configuration failed for uni/tn-Heroes/ap-Save_The_Planet/epg-web node 101 Heroes_FI-2B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Chaos/epg-Database` | Configuration failed for uni/tn-SnV/ap-Chaos/epg-Database node 101 SnV_FI-1B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Rescue/epg-Web` | Configuration failed for uni/tn-SnV/ap-Rescue/epg-Web node 101 SnV_FI-1B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Evolution_X/epg-Web` | Configuration failed for uni/tn-SnV/ap-Evolution_X/epg-Web node 101 SnV_FI-1B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Evolution_X/epg-Database` | Configuration failed for uni/tn-SnV/ap-Evolution_X/epg-Database node 101 SnV_FI-1B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Power_Up/epg-Web` | Configuration failed for uni/tn-SnV/ap-Power_Up/epg-Web node 101 SnV_FI-1B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Power_Up/epg-Database` | Configuration failed for uni/tn-SnV/ap-Power_Up/epg-Database node 101 SnV_FI-1B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Rescue/epg-Database` | Configuration failed for uni/tn-SnV/ap-Rescue/epg-Database node 101 SnV_FI-1B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Chaos/epg-Web` | Configuration failed for uni/tn-SnV/ap-Chaos/epg-Web node 101 SnV_FI-1B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Chaos/epg-Web` | Configuration failed for uni/tn-SnV/ap-Chaos/epg-Web node 101 SnV_FI-1A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Rescue/epg-Database` | Configuration failed for uni/tn-SnV/ap-Rescue/epg-Database node 101 SnV_FI-1A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Power_Up/epg-Database` | Configuration failed for uni/tn-SnV/ap-Power_Up/epg-Database node 101 SnV_FI-1A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Evolution_X/epg-Web` | Configuration failed for uni/tn-SnV/ap-Evolution_X/epg-Web node 101 SnV_FI-1A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| Heroes | critical | F0467 | `uni/tn-Heroes/out-Heroes_external_corporate` | Configuration failed for uni/tn-Heroes/out-Heroes_external_corporate node 102 eth1/47 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a doma |
| Heroes | critical | F0467 | `uni/tn-Heroes/ap-Save_The_Planet/epg-app` | Configuration failed for uni/tn-Heroes/ap-Save_The_Planet/epg-app node 102 Heroes_FI-2B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| Heroes | critical | F0467 | `uni/tn-Heroes/ap-Save_The_Planet/epg-web` | Configuration failed for uni/tn-Heroes/ap-Save_The_Planet/epg-web node 102 Heroes_FI-2A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| Heroes | critical | F0467 | `uni/tn-Heroes/ap-Save_The_Planet/epg-db` | Configuration failed for uni/tn-Heroes/ap-Save_The_Planet/epg-db node 102 Heroes_FI-2A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| Heroes | critical | F0467 | `uni/tn-Heroes/ap-Save_The_Planet/epg-web` | Configuration failed for uni/tn-Heroes/ap-Save_The_Planet/epg-web node 102 Heroes_FI-2B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| Heroes | critical | F0467 | `uni/tn-Heroes/ap-Save_The_Planet/epg-db` | Configuration failed for uni/tn-Heroes/ap-Save_The_Planet/epg-db node 102 Heroes_FI-2B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Chaos/epg-Web` | Configuration failed for uni/tn-SnV/ap-Chaos/epg-Web node 102 SnV_FI-1B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Power_Up/epg-Web` | Configuration failed for uni/tn-SnV/ap-Power_Up/epg-Web node 102 SnV_FI-1B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Rescue/epg-Web` | Configuration failed for uni/tn-SnV/ap-Rescue/epg-Web node 102 SnV_FI-1B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Evolution_X/epg-Database` | Configuration failed for uni/tn-SnV/ap-Evolution_X/epg-Database node 102 SnV_FI-1B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Rescue/epg-Database` | Configuration failed for uni/tn-SnV/ap-Rescue/epg-Database node 102 SnV_FI-1B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Power_Up/epg-Database` | Configuration failed for uni/tn-SnV/ap-Power_Up/epg-Database node 102 SnV_FI-1B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Chaos/epg-Database` | Configuration failed for uni/tn-SnV/ap-Chaos/epg-Database node 102 SnV_FI-1B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Evolution_X/epg-Web` | Configuration failed for uni/tn-SnV/ap-Evolution_X/epg-Web node 102 SnV_FI-1B due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Power_Up/epg-Database` | Configuration failed for uni/tn-SnV/ap-Power_Up/epg-Database node 102 SnV_FI-1A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Chaos/epg-Database` | Configuration failed for uni/tn-SnV/ap-Chaos/epg-Database node 102 SnV_FI-1A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Power_Up/epg-Web` | Configuration failed for uni/tn-SnV/ap-Power_Up/epg-Web node 102 SnV_FI-1A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Rescue/epg-Web` | Configuration failed for uni/tn-SnV/ap-Rescue/epg-Web node 102 SnV_FI-1A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Rescue/epg-Database` | Configuration failed for uni/tn-SnV/ap-Rescue/epg-Database node 102 SnV_FI-1A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Evolution_X/epg-Database` | Configuration failed for uni/tn-SnV/ap-Evolution_X/epg-Database node 102 SnV_FI-1A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Evolution_X/epg-Web` | Configuration failed for uni/tn-SnV/ap-Evolution_X/epg-Web node 102 SnV_FI-1A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Chaos/epg-Web` | Configuration failed for uni/tn-SnV/ap-Chaos/epg-Web node 102 SnV_FI-1A due to Invalid Path Configuration, debug message: invalid-path: Interface does not exist; |

Read-only check (aaaLogin + GET). Score = 100 - 10 x broken - 3 x warnings (min 0).
