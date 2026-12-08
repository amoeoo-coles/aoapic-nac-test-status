# ACI tenant logical-integrity report: 2026-12-09

## BROKEN RELATIONS FOUND - 20 broken, 71 warnings (11 of 27 tenants broken: LAB-IAC-VLANREUSE, LAB-IAC-VMM, MUNSUR-AVAYA-APP, PROD, SHRD, STAG, SnV, TEST, common, infra, oneaciapp)

- APIC: https://sandboxapicdc.cisco.com (snapshot 2026-12-09 08:33:37 AEDT)
- Generated: 2026-12-09 08:35:14 AEDT
- Scope: 27 tenants on the APIC (7 in baseline, new: hacki, hocine, hocine_Tenant, KPMG-TENANT, LAB-IAC-USEG, LAB-IAC-VLANREUSE, LAB-IAC-VMM, MUNSUR-AVAYA-APP, NAC_LAB_TENANT, PROD, RAD-TN, SHRD, STAG, Steve-NetCentric, Tenant_Account, test, test-b, test_surya, TF_LAB_SAMAN, Ujwal_Tenants); infra checked for broken relations + critical/major faults only
- Graph: tenant -> VRF -> BD -> subnet -> AP -> EPG -> contract -> subject -> filter -> entry, plus vzAny, L3Out/external EPG, domains, service graphs, faults

- nac-test integrity suite (templates/tests/integrity): 388 tests, 377 passed, 11 failed

## Per-tenant scorecard

| Tenant | Baseline | VRF | BD | Subnet | AP | EPG | Contract | L3Out | Broken | Warn | Crit/Major faults | Score | Status |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| common | yes | 2 | 1 | 0 | 1 | 1 | 5 | 2 | 1 | 6 | 0 | 72 | BROKEN |
| hacki | NEW | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 2 | 0 | 94 | WARN |
| hocine | NEW | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 97 | WARN |
| hocine_Tenant | NEW | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 97 | WARN |
| infra | yes | 2 | 2 | 1 | 2 | 2 | 0 | 1 | 1 | 0 | 1 | 90 | BROKEN |
| KPMG-TENANT | NEW | 0 | 1 | 0 | 1 | 1 | 1 | 0 | 0 | 4 | 0 | 88 | WARN |
| LAB-IAC-USEG | NEW | 1 | 1 | 1 | 1 | 4 | 2 | 0 | 0 | 4 | 0 | 88 | WARN |
| LAB-IAC-VLANREUSE | NEW | 1 | 2 | 2 | 1 | 2 | 0 | 0 | 1 | 2 | 1 | 84 | BROKEN |
| LAB-IAC-VMM | NEW | 1 | 1 | 1 | 1 | 2 | 0 | 0 | 2 | 2 | 2 | 74 | BROKEN |
| mgmt | yes | 3 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 3 | 0 | 91 | WARN |
| MUNSUR-AVAYA-APP | NEW | 1 | 2 | 2 | 1 | 2 | 1 | 0 | 2 | 2 | 2 | 74 | BROKEN |
| NAC_LAB_TENANT | NEW | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 91 | WARN |
| oneaciapp | yes | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 1 | 87 | BROKEN |
| PROD | NEW | 1 | 33 | 33 | 1 | 32 | 0 | 1 | 2 | 4 | 0 | 68 | BROKEN |
| prod | yes | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 97 | WARN |
| RAD-TN | NEW | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 97 | WARN |
| SHRD | NEW | 1 | 33 | 33 | 1 | 32 | 0 | 1 | 2 | 4 | 0 | 68 | BROKEN |
| SnV | yes | 1 | 1 | 1 | 4 | 8 | 2 | 0 | 4 | 9 | 4 | 33 | BROKEN |
| STAG | NEW | 1 | 33 | 33 | 1 | 32 | 0 | 1 | 2 | 4 | 0 | 68 | BROKEN |
| Steve-NetCentric | NEW | 1 | 3 | 3 | 1 | 3 | 0 | 0 | 0 | 4 | 0 | 88 | WARN |
| Tenant_Account | NEW | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 94 | WARN |
| TEST | yes | 1 | 33 | 33 | 1 | 32 | 0 | 1 | 2 | 4 | 0 | 68 | BROKEN |
| test | NEW | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 97 | WARN |
| test-b | NEW | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 2 | 0 | 94 | WARN |
| test_surya | NEW | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 97 | WARN |
| TF_LAB_SAMAN | NEW | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 94 | WARN |
| Ujwal_Tenants | NEW | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 97 | WARN |

## Broken relations (20)

| Tenant | Check | Object DN | Why | Fix |
|---|---|---|---|---|
| LAB-IAC-VLANREUSE | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-A` | Configuration failed for uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-A node 101 eth1/39 due to Encap Already Used in Another EPG, debug message: encap-already-in-use: Encap (vlan-3610) is already in use by LAB-IAC-VLANREUSE:AP1:EPG-B; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| LAB-IAC-VMM | Major fault F606347 | `uni/tn-LAB-IAC-VMM/ap-AP-VMM/epg-EPG-ESXI-MGMT` | [FSM:FAILED]: Addition or Deletion of Port Group for: (uni/tn-LAB-IAC-VMM/ap-AP-VMM/epg-EPG-ESXI-MGMT) Tenant: LAB-IAC-VMM associated with either EPG:(Ap: AP-VMM Epg: EPG-ESXI-MGMT) or Services:(LDevInst:   EPpInfo:   ) on VM Controller: LAB-IAC-VC VM Domain: LAB-IAC-VMM-DVS VM Provider: VMware, fai | See the APIC fault description and resolve the referenced object. |
| LAB-IAC-VMM | Major fault F606347 | `uni/tn-LAB-IAC-VMM/ap-AP-VMM/epg-EPG-WEB` | [FSM:FAILED]: Addition or Deletion of Port Group for: (uni/tn-LAB-IAC-VMM/ap-AP-VMM/epg-EPG-WEB) Tenant: LAB-IAC-VMM associated with either EPG:(Ap: AP-VMM Epg: EPG-WEB) or Services:(LDevInst:   EPpInfo:   ) on VM Controller: LAB-IAC-VC VM Domain: LAB-IAC-VMM-DVS VM Provider: VMware, failed with err | See the APIC fault description and resolve the referenced object. |
| MUNSUR-AVAYA-APP | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-MUNSUR-AVAYA-APP/ap-MUNSUR-AVAYA-AP-CORE/epg-MUNSUR-AVAYA-EPG-APP` | Configuration failed for uni/tn-MUNSUR-AVAYA-APP/ap-MUNSUR-AVAYA-AP-CORE/epg-MUNSUR-AVAYA-EPG-APP node 101 eth1/1 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| MUNSUR-AVAYA-APP | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-MUNSUR-AVAYA-APP/ap-MUNSUR-AVAYA-AP-CORE/epg-MUNSUR-AVAYA-EPG-MEDIA` | Configuration failed for uni/tn-MUNSUR-AVAYA-APP/ap-MUNSUR-AVAYA-AP-CORE/epg-MUNSUR-AVAYA-EPG-MEDIA node 101 eth1/2 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out is not associated with a domain or the domain does not have this interface assigned to it; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| PROD | vzAny contract missing | `uni/tn-PROD/ctx-VRF_PROD` | vzAny refers to contract 'C-PROD-EW-FW' which does not exist (state missing-target). | Create the contract or remove the vzAny relation. |
| PROD | vzAny contract missing | `uni/tn-PROD/ctx-VRF_PROD` | vzAny refers to contract 'C-PROD-EW-FW' which does not exist (state missing-target). | Create the contract or remove the vzAny relation. |
| SHRD | vzAny contract missing | `uni/tn-SHRD/ctx-VRF_SHRD` | vzAny refers to contract 'C-SHRD-EW-FW' which does not exist (state missing-target). | Create the contract or remove the vzAny relation. |
| SHRD | vzAny contract missing | `uni/tn-SHRD/ctx-VRF_SHRD` | vzAny refers to contract 'C-SHRD-EW-FW' which does not exist (state missing-target). | Create the contract or remove the vzAny relation. |
| STAG | vzAny contract missing | `uni/tn-STAG/ctx-VRF_STAG` | vzAny refers to contract 'C-STAG-EW-FW' which does not exist (state missing-target). | Create the contract or remove the vzAny relation. |
| STAG | vzAny contract missing | `uni/tn-STAG/ctx-VRF_STAG` | vzAny refers to contract 'C-STAG-EW-FW' which does not exist (state missing-target). | Create the contract or remove the vzAny relation. |
| SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Chaos/epg-Web` | Configuration failed for uni/tn-SnV/ap-Chaos/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name SnV_FI-1B; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Evolution_X/epg-Web` | Configuration failed for uni/tn-SnV/ap-Evolution_X/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name SnV_FI-1B; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Power_Up/epg-Web` | Configuration failed for uni/tn-SnV/ap-Power_Up/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name SnV_FI-1B; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Rescue/epg-Web` | Configuration failed for uni/tn-SnV/ap-Rescue/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name SnV_FI-1B; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| TEST | vzAny contract missing | `uni/tn-TEST/ctx-VRF_TEST` | vzAny refers to contract 'C-TEST-EW-FW' which does not exist (state missing-target). | Create the contract or remove the vzAny relation. |
| TEST | vzAny contract missing | `uni/tn-TEST/ctx-VRF_TEST` | vzAny refers to contract 'C-TEST-EW-FW' which does not exist (state missing-target). | Create the contract or remove the vzAny relation. |
| common | Subject without filters | `uni/tn-common/brc-deep/subj-deep` | Contract subject has no filter, so it permits nothing. | Attach specific filters to the subject. |
| infra | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-infra/out-test/instP-test_mplsInstP` | Configuration failed for uni/tn-infra/out-test/instP-test_mplsInstP node 101 eth1/15 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name RAD-DPC; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| oneaciapp | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-oneaciapp/ap-oneaciapp/epg-oneaciapp` | Configuration failed for uni/tn-oneaciapp/ap-oneaciapp/epg-oneaciapp due to VRF Not Present, debug message:  | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |

## Warnings (71)

| Tenant | Check | Object DN | Why | Fix |
|---|---|---|---|---|
| KPMG-TENANT | Contract unused | `uni/tn-KPMG-TENANT/brc-KPMG-CONTRACT` | Contract is neither provided nor consumed. | Delete it or attach it to the intended provider and consumer EPGs. |
| KPMG-TENANT | EPG isolated (no contracts) | `uni/tn-KPMG-TENANT/ap-test_ap_prof/epg-Test_Epg` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| KPMG-TENANT | L3 BD without subnet | `uni/tn-KPMG-TENANT/BD-Test_Bd` | Unicast routing is enabled but the BD has no subnet (no gateway; IP learning without a subnet). | Add the gateway subnet, or disable unicast routing if the BD is meant to be Layer-2 only. |
| KPMG-TENANT | Permit-any filter | `uni/tn-KPMG-TENANT/brc-KPMG-CONTRACT` | Contract permits ALL traffic via tn-KPMG-TENANT/flt-KPMG-FILTER entry Allow-ALL (etherType/protocol unspecified). | Replace with specific filters (protocol + destination port), e.g. tcp/443; keep 'common/default' for lab use only. |
| LAB-IAC-USEG | Config fault F1298 | `uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-APP` | For tenant LAB-IAC-USEG, application profile AP1, deployment of application EPG EPG-APP failed on node 101. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| LAB-IAC-USEG | Config fault F1298 | `uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-DB` | For tenant LAB-IAC-USEG, application profile AP1, deployment of application EPG EPG-DB failed on node 101. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| LAB-IAC-USEG | Config fault F1298 | `uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-WEB` | For tenant LAB-IAC-USEG, application profile AP1, deployment of application EPG EPG-WEB failed on node 101. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| LAB-IAC-USEG | EPG isolated (no contracts) | `uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-BASE` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| LAB-IAC-VLANREUSE | EPG isolated (no contracts) | `uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-A` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| LAB-IAC-VLANREUSE | EPG isolated (no contracts) | `uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-B` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| LAB-IAC-VMM | EPG isolated (no contracts) | `uni/tn-LAB-IAC-VMM/ap-AP-VMM/epg-EPG-ESXI-MGMT` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| LAB-IAC-VMM | EPG isolated (no contracts) | `uni/tn-LAB-IAC-VMM/ap-AP-VMM/epg-EPG-WEB` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| MUNSUR-AVAYA-APP | Config fault F1298 | `uni/tn-MUNSUR-AVAYA-APP/ap-MUNSUR-AVAYA-AP-CORE/epg-MUNSUR-AVAYA-EPG-MEDIA` | For tenant MUNSUR-AVAYA-APP, application profile MUNSUR-AVAYA-AP-CORE, deployment of application EPG MUNSUR-AVAYA-EPG-MEDIA failed on node 101. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| MUNSUR-AVAYA-APP | EPG isolated (no contracts) | `uni/tn-MUNSUR-AVAYA-APP/ap-MUNSUR-AVAYA-AP-CORE/epg-MUNSUR-AVAYA-EPG-APP` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| NAC_LAB_TENANT | BD unused | `uni/tn-NAC_LAB_TENANT/BD-vlan_1001_bd` | No EPG is attached to this bridge domain. | Remove the BD or attach the intended EPGs. |
| NAC_LAB_TENANT | BD unused | `uni/tn-NAC_LAB_TENANT/BD-vlan_1002_bd` | No EPG is attached to this bridge domain. | Remove the BD or attach the intended EPGs. |
| NAC_LAB_TENANT | BD unused | `uni/tn-NAC_LAB_TENANT/BD-vlan_1003_bd` | No EPG is attached to this bridge domain. | Remove the BD or attach the intended EPGs. |
| PROD | BD unused | `uni/tn-PROD/BD-BD-PROD-EW-FW` | No EPG is attached to this bridge domain. | Remove the BD or attach the intended EPGs. |
| PROD | Config fault F2831 | `uni/tn-PROD/svcCont/svcRedirectPol-PBR-PROD-EW-FW/rsIPSLAMonitoringPol` | Failed to form relation to MO uni/tn-PROD/ipslaMonitoringPol-EW-FW-PROD-PBR-SLA of class fvIPSLAMonitoringPol | See the APIC fault description and resolve the referenced object. |
| PROD | External EPG without contracts | `uni/tn-PROD/out-L3OUT-TO-NS-FW-PROD/instP-PROD-NS-FW-EXT-EPG` | External EPG has no contracts, so no traffic is permitted between the outside and internal EPGs. | Provide/consume the contracts for the external flows. |
| PROD | vzAny contract | `uni/tn-PROD/ctx-VRF_PROD` | vzAny provides 1 / consumes 1 contract(s) (C-PROD-EW-FW); this applies to EVERY EPG and external EPG in the VRF. | Confirm the vzAny relation is intended (common for shared services such as DNS/NTP/ICMP); keep its filters specific. |
| RAD-TN | EPG isolated (no contracts) | `uni/tn-RAD-TN/ap-RAD_App/epg-Rad_EPG1` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| SHRD | BD unused | `uni/tn-SHRD/BD-BD-SHRD-EW-FW` | No EPG is attached to this bridge domain. | Remove the BD or attach the intended EPGs. |
| SHRD | Config fault F2831 | `uni/tn-SHRD/svcCont/svcRedirectPol-PBR-SHRD-EW-FW/rsIPSLAMonitoringPol` | Failed to form relation to MO uni/tn-SHRD/ipslaMonitoringPol-EW-FW-SHRD-PBR-SLA of class fvIPSLAMonitoringPol | See the APIC fault description and resolve the referenced object. |
| SHRD | External EPG without contracts | `uni/tn-SHRD/out-L3OUT-TO-NS-FW-SHRD/instP-SHRD-NS-FW-EXT-EPG` | External EPG has no contracts, so no traffic is permitted between the outside and internal EPGs. | Provide/consume the contracts for the external flows. |
| SHRD | vzAny contract | `uni/tn-SHRD/ctx-VRF_SHRD` | vzAny provides 1 / consumes 1 contract(s) (C-SHRD-EW-FW); this applies to EVERY EPG and external EPG in the VRF. | Confirm the vzAny relation is intended (common for shared services such as DNS/NTP/ICMP); keep its filters specific. |
| STAG | BD unused | `uni/tn-STAG/BD-BD-STAG-EW-FW` | No EPG is attached to this bridge domain. | Remove the BD or attach the intended EPGs. |
| STAG | Config fault F2831 | `uni/tn-STAG/svcCont/svcRedirectPol-PBR-STAG-EW-FW/rsIPSLAMonitoringPol` | Failed to form relation to MO uni/tn-STAG/ipslaMonitoringPol-EW-FW-STAG-PBR-SLA of class fvIPSLAMonitoringPol | See the APIC fault description and resolve the referenced object. |
| STAG | External EPG without contracts | `uni/tn-STAG/out-L3OUT-TO-NS-FW-STAG/instP-STAG-NS-FW-EXT-EPG` | External EPG has no contracts, so no traffic is permitted between the outside and internal EPGs. | Provide/consume the contracts for the external flows. |
| STAG | vzAny contract | `uni/tn-STAG/ctx-VRF_STAG` | vzAny provides 1 / consumes 1 contract(s) (C-STAG-EW-FW); this applies to EVERY EPG and external EPG in the VRF. | Confirm the vzAny relation is intended (common for shared services such as DNS/NTP/ICMP); keep its filters specific. |
| SnV | Config fault F1298 | `uni/tn-SnV/ap-Chaos/epg-Database` | For tenant SnV, application profile Chaos, deployment of application EPG Database failed on node 101. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| SnV | Config fault F1298 | `uni/tn-SnV/ap-Chaos/epg-Web` | For tenant SnV, application profile Chaos, deployment of application EPG Web failed on node 101. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| SnV | Config fault F1298 | `uni/tn-SnV/ap-Evolution_X/epg-Database` | For tenant SnV, application profile Evolution_X, deployment of application EPG Database failed on node 101. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| SnV | Config fault F1298 | `uni/tn-SnV/ap-Evolution_X/epg-Web` | For tenant SnV, application profile Evolution_X, deployment of application EPG Web failed on node 101. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| SnV | Config fault F1298 | `uni/tn-SnV/ap-Power_Up/epg-Database` | For tenant SnV, application profile Power_Up, deployment of application EPG Database failed on node 101. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| SnV | Config fault F1298 | `uni/tn-SnV/ap-Power_Up/epg-Web` | For tenant SnV, application profile Power_Up, deployment of application EPG Web failed on node 101. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| SnV | Config fault F1298 | `uni/tn-SnV/ap-Rescue/epg-Database` | For tenant SnV, application profile Rescue, deployment of application EPG Database failed on node 101. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| SnV | Config fault F1298 | `uni/tn-SnV/ap-Rescue/epg-Web` | For tenant SnV, application profile Rescue, deployment of application EPG Web failed on node 101. Reason Node Cannot Deploy EPG | Check that the target nodes can deploy the EPG (node role/pod, interface and VLAN config). |
| SnV | Contract provided, never consumed | `uni/tn-SnV/brc-web` | Provided by 4 object(s) (e.g. tn-SnV/ap-Chaos/epg-Web) but no consumer, so it permits no flow. | Add the consumer EPG(s) or remove the provider relation. |
| Steve-NetCentric | EPG isolated (no contracts) | `uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN10-EPG` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| Steve-NetCentric | EPG isolated (no contracts) | `uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN20-EPG` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| Steve-NetCentric | EPG isolated (no contracts) | `uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN30-EPG` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| Steve-NetCentric | VRF unenforced | `uni/tn-Steve-NetCentric/ctx-NC-VRF` | Policy enforcement is 'unenforced': every EPG in the VRF talks to every other EPG without contracts. | Set pcEnfPref=enforced (NaC: enforcement_preference: enforced) and model the required contracts. |
| TEST | BD unused | `uni/tn-TEST/BD-BD-TEST-EW-FW` | No EPG is attached to this bridge domain. | Remove the BD or attach the intended EPGs. |
| TEST | Config fault F2831 | `uni/tn-TEST/svcCont/svcRedirectPol-PBR-TEST-EW-FW/rsIPSLAMonitoringPol` | Failed to form relation to MO uni/tn-TEST/ipslaMonitoringPol-EW-FW-TEST-PBR-SLA of class fvIPSLAMonitoringPol | See the APIC fault description and resolve the referenced object. |
| TEST | External EPG without contracts | `uni/tn-TEST/out-L3OUT-TO-NS-FW-TEST/instP-TEST-NS-FW-EXT-EPG` | External EPG has no contracts, so no traffic is permitted between the outside and internal EPGs. | Provide/consume the contracts for the external flows. |
| TEST | vzAny contract | `uni/tn-TEST/ctx-VRF_TEST` | vzAny provides 1 / consumes 1 contract(s) (C-TEST-EW-FW); this applies to EVERY EPG and external EPG in the VRF. | Confirm the vzAny relation is intended (common for shared services such as DNS/NTP/ICMP); keep its filters specific. |
| TF_LAB_SAMAN | BD unused | `uni/tn-TF_LAB_SAMAN/BD-BD_10` | No EPG is attached to this bridge domain. | Remove the BD or attach the intended EPGs. |
| TF_LAB_SAMAN | L3 BD without subnet | `uni/tn-TF_LAB_SAMAN/BD-BD_10` | Unicast routing is enabled but the BD has no subnet (no gateway; IP learning without a subnet). | Add the gateway subnet, or disable unicast routing if the BD is meant to be Layer-2 only. |
| Tenant_Account | BD unused | `uni/tn-Tenant_Account/BD-TE_ACC` | No EPG is attached to this bridge domain. | Remove the BD or attach the intended EPGs. |
| Tenant_Account | L3 BD without subnet | `uni/tn-Tenant_Account/BD-TE_ACC` | Unicast routing is enabled but the BD has no subnet (no gateway; IP learning without a subnet). | Add the gateway subnet, or disable unicast routing if the BD is meant to be Layer-2 only. |
| Ujwal_Tenants | Tenant empty | `uni/tn-Ujwal_Tenants` | Tenant has no VRF, BD, application profile, contract or L3Out. | Delete the tenant if it is no longer needed, or bring it under NaC with its intended objects. |
| common | Contract consumed, never provided | `uni/tn-common/brc-deep` | Consumed by 1 object(s) (e.g. tn-common/ap-default/epg-deep) but no provider, so it permits no flow. | Add the provider EPG(s) or remove the consumer relation. |
| common | Contract unused | `uni/tn-common/brc-power_up` | Contract is neither provided nor consumed. | Delete it or attach it to the intended provider and consumer EPGs. |
| common | Contract unused | `uni/tn-common/brc-sql` | Contract is neither provided nor consumed. | Delete it or attach it to the intended provider and consumer EPGs. |
| common | Contract unused | `uni/tn-common/brc-web` | Contract is neither provided nor consumed. | Delete it or attach it to the intended provider and consumer EPGs. |
| common | L3Out VRF fallback to common | `uni/tn-common/out-L3Out` | L3Out has no VRF name and falls back to tn-common/ctx-default. | Set the VRF explicitly. |
| common | L3Out without external EPG | `uni/tn-common/out-L3Out` | L3Out has no external EPG (l3extInstP), so no external prefix is classified and no contract can apply. | Add an external EPG with the external subnets and contracts. |
| hacki | AP without EPGs | `uni/tn-hacki/ap-hacki-ap` | Application profile contains no EPG. | Remove the empty application profile or add its EPGs. |
| hacki | BD unused | `uni/tn-hacki/BD-hacki-bd` | No EPG is attached to this bridge domain. | Remove the BD or attach the intended EPGs. |
| hocine | Tenant empty | `uni/tn-hocine` | Tenant has no VRF, BD, application profile, contract or L3Out. | Delete the tenant if it is no longer needed, or bring it under NaC with its intended objects. |
| hocine_Tenant | BD unused | `uni/tn-hocine_Tenant/BD-hocine_BD` | No EPG is attached to this bridge domain. | Remove the BD or attach the intended EPGs. |
| mgmt | BD unused | `uni/tn-mgmt/BD-inb` | No EPG is attached to this bridge domain. | Remove the BD or attach the intended EPGs. |
| mgmt | External EPG without contracts | `uni/tn-mgmt/out-L3OUT-TO-NS-FW-INBA/instP-INB-NS-FW-EXT-EPG` | External EPG has no contracts, so no traffic is permitted between the outside and internal EPGs. | Provide/consume the contracts for the external flows. |
| mgmt | L3 BD without subnet | `uni/tn-mgmt/BD-inb` | Unicast routing is enabled but the BD has no subnet (no gateway; IP learning without a subnet). | Add the gateway subnet, or disable unicast routing if the BD is meant to be Layer-2 only. |
| oneaciapp | EPG isolated (no contracts) | `uni/tn-oneaciapp/ap-oneaciapp/epg-oneaciapp` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| prod | Tenant empty | `uni/tn-prod` | Tenant has no VRF, BD, application profile, contract or L3Out. | Delete the tenant if it is no longer needed, or bring it under NaC with its intended objects. |
| test | VRF unused | `uni/tn-test/ctx-VRF` | No bridge domain or L3Out is attached to this VRF. | Remove the VRF or attach the BDs that should live in it. |
| test-b | Contract unused | `uni/tn-test-b/brc-match-all-contract` | Contract is neither provided nor consumed. | Delete it or attach it to the intended provider and consumer EPGs. |
| test-b | Permit-any filter | `uni/tn-test-b/brc-match-all-contract` | Contract permits ALL traffic via tn-test-b/flt-match-all-filt entry all (etherType/protocol unspecified). | Replace with specific filters (protocol + destination port), e.g. tcp/443; keep 'common/default' for lab use only. |
| test_surya | Tenant empty | `uni/tn-test_surya` | Tenant has no VRF, BD, application profile, contract or L3Out. | Delete the tenant if it is no longer needed, or bring it under NaC with its intended objects. |

## Recommendations to look good

1. **Fix the broken relations first** - found: 20 broken relation(s) in 11 tenant(s): Critical fault F0467 (EPG deployment on path failed) (9); vzAny contract missing (8); Major fault F606347 (2); Subject without filters (1)  
   Do: Create the missing targets (VRF, domain, L3Out, device context) or remove the stale relations; missing-target objects never deploy and APIC may silently fall back to tn-common defaults.
2. **Contract design: no permit-any, keep vzAny/preferred groups deliberate** - found: Permit-any filter: 3 (e.g. tn-KPMG-TENANT/brc-KPMG-CONTRACT, tn-test-b/brc-match-all-contract); vzAny contract: 4 (e.g. tn-PROD/ctx-VRF_PROD, tn-SHRD/ctx-VRF_SHRD); VRF unenforced: 1 (e.g. tn-Steve-NetCentric/ctx-NC-VRF)  
   Do: Use specific filters (protocol + destination port, stateful where possible) instead of common/default or 'ip any'; reserve vzAny for shared services (DNS/NTP/ICMP) with narrow filters; keep every VRF enforced; avoid preferred groups except for migrations.
3. **Every contract needs both a provider and a consumer; remove dead/duplicate contracts** - found: Contract provided, never consumed: 1 (e.g. tn-SnV/brc-web); Contract consumed, never provided: 1 (e.g. tn-common/brc-deep); Contract unused: 6 (e.g. tn-KPMG-TENANT/brc-KPMG-CONTRACT, tn-common/brc-power_up); EPG isolated (no contracts): 12 (e.g. tn-KPMG-TENANT/ap-test_ap_prof/epg-Test_Epg, tn-LAB-IAC-USEG/ap-AP1/epg-EPG-BASE); External EPG without contracts: 5 (e.g. tn-PROD/out-L3OUT-TO-NS-FW-PROD/instP-PROD-NS-FW-EXT-EPG, tn-SHRD/out-L3OUT-TO-NS-FW-SHRD/instP-SHRD-NS-FW-EXT-EPG)  
   Do: Model each flow as provider (server side) + consumer (client side) in NaC; delete unused and duplicate contracts (e.g. *-OLD) so the policy matches the intent.
4. **Make BD settings match their role (L2 vs L3)** - found: L3 BD without subnet: 5 (e.g. tn-KPMG-TENANT/BD-Test_Bd, tn-TF_LAB_SAMAN/BD-BD_10); L3 BD flooding: 139 (e.g. tn-MUNSUR-AVAYA-APP/BD-MUNSUR-AVAYA-BD-APP, tn-MUNSUR-AVAYA-APP/BD-MUNSUR-AVAYA-BD-MEDIA)  
   Do: L3 BD: unicast routing + gateway subnet, hardware proxy, ARP flooding off, limit IP learning to subnet. L2 BD: unicast routing off, ARP flooding on, unknown unicast flood, no subnets.
5. **Clean up unused objects** - found: Tenant empty: 4; VRF unused: 3; BD unused: 12; AP without EPGs: 1; Filter unused: 3; L3Out without external EPG: 2  
   Do: Delete leftovers or bring them under NaC; unused objects hide real intent and drift.
6. **Add descriptions** - found: 361 of 369 VRF/BD/AP/EPG/contract/filter/L3Out objects have no description.  
   Do: Set descr on every object (NaC: description:) - owner, purpose, ticket/change ID.
7. **Tag ownership (annotations) for NaC** - found: 67 of 369 objects have no annotation; in use: 'orchestrator:terraform' x280, 'orchestrator:ansible-sandbox-iac' x22.  
   Do: Push everything through NaC/Terraform so objects carry 'orchestrator:terraform' (or a tag such as nac:owner=<team>); objects without it are hand-made and drift-prone.
8. **Adopt one naming convention** - found: name styles in use: UPPER_SNAKE 318, Mixed 24, lower 27; 3 generic/VLAN/IP-style names (e.g. tn-KPMG-TENANT/BD-Test_Bd, tn-KPMG-TENANT/ap-test_ap_prof, tn-KPMG-TENANT/ap-test_ap_prof/epg-Test_Epg).  
   Do: e.g. <app>_VRF, <app>_<tier>_BD, <app>_AP, <tier>_EPG, <consumer>-to-<provider>_CON, <proto>-<port>_FLT; enforce it in the NaC schema/linting.
9. **Bind EPGs to a domain** - found: no domain: 3, missing domain: 0  
   Do: Every EPG that should carry endpoints needs a physical/VMM domain whose VLAN pool covers the encap.

## Informational (419)

| Tenant | Check | Object DN | Note |
|---|---|---|---|
| KPMG-TENANT | BD uses common VRF | `uni/tn-KPMG-TENANT/BD-Test_Bd` | VRF 'default' is not in KPMG-TENANT; it resolved to tn-common/ctx-default (shared-services design). |
| KPMG-TENANT | EPG without domain | `uni/tn-KPMG-TENANT/ap-test_ap_prof/epg-Test_Epg` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| KPMG-TENANT | EPG without static path | `uni/tn-KPMG-TENANT/ap-test_ap_prof/epg-Test_Epg` | No static path bindings (fvRsPathAtt). |
| LAB-IAC-USEG | EPG without static path | `uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-APP` | No static path bindings (fvRsPathAtt). |
| LAB-IAC-USEG | EPG without static path | `uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-DB` | No static path bindings (fvRsPathAtt). |
| LAB-IAC-USEG | EPG without static path | `uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-WEB` | No static path bindings (fvRsPathAtt). |
| LAB-IAC-VMM | EPG without static path | `uni/tn-LAB-IAC-VMM/ap-AP-VMM/epg-EPG-ESXI-MGMT` | No static path bindings (fvRsPathAtt). |
| LAB-IAC-VMM | EPG without static path | `uni/tn-LAB-IAC-VMM/ap-AP-VMM/epg-EPG-WEB` | No static path bindings (fvRsPathAtt). |
| MUNSUR-AVAYA-APP | L3 BD flooding | `uni/tn-MUNSUR-AVAYA-APP/BD-MUNSUR-AVAYA-BD-APP` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| MUNSUR-AVAYA-APP | L3 BD flooding | `uni/tn-MUNSUR-AVAYA-APP/BD-MUNSUR-AVAYA-BD-MEDIA` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN32` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN33` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN34` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN35` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN36` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN37` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN38` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN39` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN40` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN41` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN42` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN43` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN44` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN45` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN46` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN47` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN48` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN49` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN50` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN51` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN52` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN53` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN54` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN55` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN56` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN57` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN58` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN59` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN60` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN61` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN62` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG only via vzAny | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN63` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN32` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN33` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN34` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN35` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN36` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN37` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN38` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN39` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN40` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN41` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN42` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN43` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN44` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN45` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN46` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN47` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN48` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN49` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN50` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN51` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN52` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN53` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN54` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN55` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN56` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN57` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN58` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN59` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN60` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN61` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN62` | No static path bindings (fvRsPathAtt). |
| PROD | EPG without static path | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN63` | No static path bindings (fvRsPathAtt). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-BD-PROD-EW-FW` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN32` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN33` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN34` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN35` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN36` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN37` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN38` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN39` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN40` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN41` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN42` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN43` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN44` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN45` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN46` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN47` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN48` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN49` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN50` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN51` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN52` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN53` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN54` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN55` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN56` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN57` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN58` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN59` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN60` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN61` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN62` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| PROD | L3 BD flooding | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN63` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| RAD-TN | EPG without static path | `uni/tn-RAD-TN/ap-RAD_App/epg-Rad_EPG1` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN64` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN65` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN66` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN67` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN68` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN69` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN70` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN71` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN72` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN73` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN74` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN75` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN76` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN77` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN78` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN79` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN80` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN81` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN82` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN83` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN84` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN85` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN86` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN87` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN88` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN89` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN90` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN91` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN92` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN93` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN94` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG only via vzAny | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN95` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN64` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN65` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN66` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN67` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN68` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN69` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN70` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN71` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN72` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN73` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN74` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN75` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN76` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN77` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN78` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN79` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN80` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN81` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN82` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN83` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN84` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN85` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN86` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN87` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN88` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN89` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN90` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN91` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN92` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN93` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN94` | No static path bindings (fvRsPathAtt). |
| SHRD | EPG without static path | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN95` | No static path bindings (fvRsPathAtt). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-BD-SHRD-EW-FW` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN64` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN65` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN66` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN67` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN68` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN69` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN70` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN71` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN72` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN73` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN74` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN75` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN76` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN77` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN78` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN79` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN80` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN81` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN82` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN83` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN84` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN85` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN86` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN87` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN88` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN89` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN90` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN91` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN92` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN93` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN94` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SHRD | L3 BD flooding | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN95` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN100` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN101` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN102` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN103` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN104` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN105` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN106` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN107` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN108` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN109` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN110` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN111` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN112` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN113` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN114` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN115` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN116` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN117` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN118` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN119` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN120` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN121` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN122` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN123` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN124` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN125` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN126` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN127` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN96` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN97` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN98` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG only via vzAny | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN99` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN100` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN101` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN102` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN103` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN104` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN105` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN106` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN107` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN108` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN109` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN110` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN111` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN112` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN113` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN114` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN115` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN116` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN117` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN118` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN119` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN120` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN121` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN122` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN123` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN124` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN125` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN126` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN127` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN96` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN97` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN98` | No static path bindings (fvRsPathAtt). |
| STAG | EPG without static path | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN99` | No static path bindings (fvRsPathAtt). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-BD-STAG-EW-FW` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN100` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN101` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN102` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN103` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN104` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN105` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN106` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN107` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN108` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN109` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN110` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN111` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN112` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN113` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN114` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN115` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN116` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN117` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN118` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN119` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN120` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN121` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN122` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN123` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN124` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN125` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN126` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN127` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN96` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN97` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN98` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| STAG | L3 BD flooding | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN99` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| SnV | Contract scope limits pairs | `uni/tn-SnV/brc-database` | Scope 'application-profile' blocks 12 of 16 provider/consumer combinations (e.g. tn-SnV/ap-Power_Up/epg-Database -> tn-SnV/ap-Chaos/epg-Web); every user still has an in-scope partner. |
| Steve-NetCentric | L3 BD flooding | `uni/tn-Steve-NetCentric/BD-VLAN10-BD` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| Steve-NetCentric | L3 BD flooding | `uni/tn-Steve-NetCentric/BD-VLAN20-BD` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| Steve-NetCentric | L3 BD flooding | `uni/tn-Steve-NetCentric/BD-VLAN30-BD` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN128` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN129` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN130` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN131` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN132` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN133` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN134` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN135` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN136` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN137` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN138` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN139` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN140` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN141` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN142` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN143` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN144` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN145` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN146` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN147` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN148` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN149` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN150` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN151` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN152` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN153` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN154` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN155` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN156` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN157` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN158` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG only via vzAny | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN159` | EPG has no own contracts; it only inherits the VRF's vzAny contracts. |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN128` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN129` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN130` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN131` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN132` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN133` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN134` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN135` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN136` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN137` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN138` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN139` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN140` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN141` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN142` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN143` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN144` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN145` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN146` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN147` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN148` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN149` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN150` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN151` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN152` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN153` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN154` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN155` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN156` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN157` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN158` | No static path bindings (fvRsPathAtt). |
| TEST | EPG without static path | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN159` | No static path bindings (fvRsPathAtt). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-BD-TEST-EW-FW` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN128` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN129` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN130` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN131` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN132` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN133` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN134` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN135` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN136` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN137` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN138` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN139` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN140` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN141` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN142` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN143` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN144` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN145` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN146` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN147` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN148` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN149` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN150` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN151` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN152` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN153` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN154` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN155` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN156` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN157` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN158` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| TEST | L3 BD flooding | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN159` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| common | BD VRF fallback to common | `uni/tn-common/BD-default` | BD has no VRF name (tnFvCtxName empty) and silently falls back to tn-common/ctx-default. (APIC system default object - informational) |
| common | Contract unused | `uni/tn-common/brc-default` | Contract is neither provided nor consumed. (APIC system default object - informational) |
| common | EPG without domain | `uni/tn-common/ap-default/epg-deep` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| common | EPG without static path | `uni/tn-common/ap-default/epg-deep` | No static path bindings (fvRsPathAtt). |
| common | Filter unused | `uni/tn-common/flt-arp` | Filter is not referenced by any contract subject. |
| common | Filter unused | `uni/tn-common/flt-est` | Filter is not referenced by any contract subject. |
| common | Filter unused | `uni/tn-common/flt-icmp` | Filter is not referenced by any contract subject. |
| common | L3 BD without subnet | `uni/tn-common/BD-default` | Unicast routing is enabled but the BD has no subnet (no gateway; IP learning without a subnet). (APIC system default object - informational) |
| common | L3Out VRF fallback to common | `uni/tn-common/out-default` | L3Out has no VRF name and falls back to tn-common/ctx-default. (APIC system default object - informational) |
| common | L3Out without external EPG | `uni/tn-common/out-default` | L3Out has no external EPG (l3extInstP), so no external prefix is classified and no contract can apply. (APIC system default object - informational) |
| common | Permit-any filter | `uni/tn-common/brc-default` | Contract permits ALL traffic via tn-common/flt-default entry default (etherType/protocol unspecified). (APIC system default object - informational) |
| common | VRF unused | `uni/tn-common/ctx-copy` | No bridge domain or L3Out is attached to this VRF. (APIC system default object - informational) |
| hacki | L3 BD flooding | `uni/tn-hacki/BD-hacki-bd` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| hocine_Tenant | L3 BD flooding | `uni/tn-hocine_Tenant/BD-hocine_BD` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| mgmt | VRF unused | `uni/tn-mgmt/ctx-oob` | No bridge domain or L3Out is attached to this VRF. (APIC system default object - informational) |
| oneaciapp | EPG without domain | `uni/tn-oneaciapp/ap-oneaciapp/epg-oneaciapp` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |

## nac-test integrity failures

| Suite | Test | Reason |
|---|---|---|
| Common | Integrity contract common/deep: subjects and filters | Subjects without filters: ['uni/tn-common/brc-deep/subj-deep'] |
| Infra | Integrity infra: no critical or major faults | Critical/major faults: ['F0467 critical: Configuration failed for uni/tn-infra/out-test/instP-test_mplsInstP node 101 eth1/15 due to Port is Member of Port Channel, debug message: port-part-of-port-cha'] |
| LAB-IAC-VLANREUSE | Integrity LAB-IAC-VLANREUSE: no critical or major faults | Critical/major faults: ['F0467 critical: Configuration failed for uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-A node 101 eth1/39 due to Encap Already Used in Another EPG, debug message: encap-already-in-us'] |
| LAB-IAC-VMM | Integrity LAB-IAC-VMM: no critical or major faults | Critical/major faults: ['F606347 major: [FSM:FAILED]: Addition or Deletion of Port Group for: (uni/tn-LAB-IAC-VMM/ap-AP-VMM/epg-EPG-ESXI-MGMT) Tenant: LAB-IAC-VMM associated with either EPG:(Ap: AP-VM', 'F606347 major: [FSM:FAILED]: Addition or Deletion of Port Group for: (uni/tn-LAB-IAC-VMM/ap-AP-VMM/epg-EPG-WEB) Tenant: LAB-IAC-VMM associated with either EPG:(Ap: AP-VMM Epg:'] |
| MUNSUR-AVAYA-APP | Integrity MUNSUR-AVAYA-APP: no critical or major faults | Critical/major faults: ['F0467 critical: Configuration failed for uni/tn-MUNSUR-AVAYA-APP/ap-MUNSUR-AVAYA-AP-CORE/epg-MUNSUR-AVAYA-EPG-APP node 101 eth1/1 due to Invalid Path Configuration, debug messa', 'F0467 critical: Configuration failed for uni/tn-MUNSUR-AVAYA-APP/ap-MUNSUR-AVAYA-AP-CORE/epg-MUNSUR-AVAYA-EPG-MEDIA node 101 eth1/2 due to Invalid Path Configuration, debug mes'] |
| Oneaciapp | Integrity oneaciapp: no critical or major faults | Critical/major faults: ['F0467 critical: Configuration failed for uni/tn-oneaciapp/ap-oneaciapp/epg-oneaciapp due to VRF Not Present, debug message: '] |
| PROD | Integrity PROD: all named relations resolve | Unresolved relations: ['uni/tn-PROD/ctx-VRF_PROD/any/rsanyToProv-C-PROD-EW-FW (state=missing-target, stateQual=none, tDn=-)', 'uni/tn-PROD/ctx-VRF_PROD/any/rsanyToCons-C-PROD-EW-FW (state=missing-target, stateQual=none, tDn=-)'] |
| SHRD | Integrity SHRD: all named relations resolve | Unresolved relations: ['uni/tn-SHRD/ctx-VRF_SHRD/any/rsanyToProv-C-SHRD-EW-FW (state=missing-target, stateQual=none, tDn=-)', 'uni/tn-SHRD/ctx-VRF_SHRD/any/rsanyToCons-C-SHRD-EW-FW (state=missing-target, stateQual=none, tDn=-)'] |
| STAG | Integrity STAG: all named relations resolve | Unresolved relations: ['uni/tn-STAG/ctx-VRF_STAG/any/rsanyToProv-C-STAG-EW-FW (state=missing-target, stateQual=none, tDn=-)', 'uni/tn-STAG/ctx-VRF_STAG/any/rsanyToCons-C-STAG-EW-FW (state=missing-target, stateQual=none, tDn=-)'] |
| SnV | Integrity SnV: no critical or major faults | Critical/major faults: ['F0467 critical: Configuration failed for uni/tn-SnV/ap-Chaos/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is p', 'F0467 critical: Configuration failed for uni/tn-SnV/ap-Evolution_X/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Por', 'F0467 critical: |
| TEST | Integrity TEST: all named relations resolve | Unresolved relations: ['uni/tn-TEST/ctx-VRF_TEST/any/rsanyToProv-C-TEST-EW-FW (state=missing-target, stateQual=none, tDn=-)', 'uni/tn-TEST/ctx-VRF_TEST/any/rsanyToCons-C-TEST-EW-FW (state=missing-target, stateQual=none, tDn=-)'] |

## Tenant faults (faultInst)

By severity: minor 33, warning 23, major 2, critical 9; TCA/threshold faults (context only): 15

| Tenant | Sev | Code | Affected | Description |
|---|---|---|---|---|
| LAB-IAC-VMM | major | F606347 | `uni/tn-LAB-IAC-VMM/ap-AP-VMM/epg-EPG-WEB` | [FSM:FAILED]: Addition or Deletion of Port Group for: (uni/tn-LAB-IAC-VMM/ap-AP-VMM/epg-EPG-WEB) Tenant: LAB-IAC-VMM associated with either EPG:(Ap: AP-VMM Epg: EPG-WEB) or Services:(LDevInst:   EPpIn |
| LAB-IAC-VMM | major | F606347 | `uni/tn-LAB-IAC-VMM/ap-AP-VMM/epg-EPG-ESXI-MGMT` | [FSM:FAILED]: Addition or Deletion of Port Group for: (uni/tn-LAB-IAC-VMM/ap-AP-VMM/epg-EPG-ESXI-MGMT) Tenant: LAB-IAC-VMM associated with either EPG:(Ap: AP-VMM Epg: EPG-ESXI-MGMT) or Services:(LDevI |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Chaos/epg-Web` | Configuration failed for uni/tn-SnV/ap-Chaos/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name SnV_FI-1 |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Power_Up/epg-Web` | Configuration failed for uni/tn-SnV/ap-Power_Up/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name SnV_F |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Rescue/epg-Web` | Configuration failed for uni/tn-SnV/ap-Rescue/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name SnV_FI- |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Evolution_X/epg-Web` | Configuration failed for uni/tn-SnV/ap-Evolution_X/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name Sn |
| LAB-IAC-VLANREUSE | critical | F0467 | `uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-A` | Configuration failed for uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-A node 101 eth1/39 due to Encap Already Used in Another EPG, debug message: encap-already-in-use: Encap (vlan-3610) is already in use b |
| MUNSUR-AVAYA-APP | critical | F0467 | `uni/tn-MUNSUR-AVAYA-APP/ap-MUNSUR-AVAYA-AP-CORE/epg-MUNSUR-AVAYA-EPG-APP` | Configuration failed for uni/tn-MUNSUR-AVAYA-APP/ap-MUNSUR-AVAYA-AP-CORE/epg-MUNSUR-AVAYA-EPG-APP node 101 eth1/1 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out i |
| MUNSUR-AVAYA-APP | critical | F0467 | `uni/tn-MUNSUR-AVAYA-APP/ap-MUNSUR-AVAYA-AP-CORE/epg-MUNSUR-AVAYA-EPG-MEDIA` | Configuration failed for uni/tn-MUNSUR-AVAYA-APP/ap-MUNSUR-AVAYA-AP-CORE/epg-MUNSUR-AVAYA-EPG-MEDIA node 101 eth1/2 due to Invalid Path Configuration, debug message: invalid-path: Either the EpG/L3Out |
| oneaciapp | critical | F0467 | `uni/tn-oneaciapp/ap-oneaciapp/epg-oneaciapp` | Configuration failed for uni/tn-oneaciapp/ap-oneaciapp/epg-oneaciapp due to VRF Not Present, debug message:  |
| infra | critical | F0467 | `uni/tn-infra/out-test/instP-test_mplsInstP` | Configuration failed for uni/tn-infra/out-test/instP-test_mplsInstP node 101 eth1/15 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel wit |

Read-only check (aaaLogin + GET). Score = 100 - 10 x broken - 3 x warnings (min 0).
