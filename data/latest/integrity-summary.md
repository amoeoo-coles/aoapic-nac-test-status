# ACI tenant logical-integrity report: 2026-11-29

## BROKEN RELATIONS FOUND - 5 broken, 22 warnings (2 of 14 tenants broken: J_TEST_TENANT, SnV)

- APIC: https://sandboxapicdc.cisco.com (snapshot 2026-11-29 08:35:51 AEDT)
- Generated: 2026-11-29 08:36:00 AEDT
- Scope: 14 tenants on the APIC (7 in baseline, new: cursor_tenant_10, J_TEST_TENANT, Niyi_Lab_Tenant, RAD-TN, RJIO, suar, terraform_tenant_DT); infra checked for broken relations + critical/major faults only
- Graph: tenant -> VRF -> BD -> subnet -> AP -> EPG -> contract -> subject -> filter -> entry, plus vzAny, L3Out/external EPG, domains, service graphs, faults

- nac-test integrity suite (templates/tests/integrity): 96 tests, 94 passed, 2 failed

## Per-tenant scorecard

| Tenant | Baseline | VRF | BD | Subnet | AP | EPG | Contract | L3Out | Broken | Warn | Crit/Major faults | Score | Status |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| common | yes | 2 | 1 | 0 | 1 | 0 | 5 | 2 | 0 | 0 | 0 | 100 | HEALTHY |
| cursor_tenant_10 | NEW | 1 | 2 | 2 | 1 | 3 | 2 | 0 | 0 | 0 | 0 | 100 | HEALTHY |
| Heroes | yes | 1 | 1 | 2 | 1 | 3 | 1 | 2 | 0 | 5 | 0 | 85 | WARN |
| infra | yes | 2 | 2 | 1 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 100 | HEALTHY |
| J_TEST_TENANT | NEW | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 90 | BROKEN |
| mgmt | yes | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 94 | WARN |
| Niyi_Lab_Tenant | NEW | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 2 | 0 | 94 | WARN |
| oneaciapp | yes | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 97 | WARN |
| RAD-TN | NEW | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 97 | WARN |
| RJIO | NEW | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 2 | 0 | 94 | WARN |
| ROR | yes | 1 | 2 | 4 | 1 | 2 | 3 | 0 | 0 | 3 | 0 | 91 | WARN |
| SnV | yes | 1 | 1 | 1 | 4 | 8 | 2 | 0 | 4 | 1 | 4 | 57 | BROKEN |
| suar | NEW | 1 | 1 | 0 | 1 | 3 | 0 | 0 | 0 | 4 | 0 | 88 | WARN |
| terraform_tenant_DT | NEW | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 97 | WARN |

## Broken relations (5)

| Tenant | Check | Object DN | Why | Fix |
|---|---|---|---|---|
| J_TEST_TENANT | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-J_TEST_TENANT/out-J_TEST_L3OUT` | Configuration failed for uni/tn-J_TEST_TENANT/out-J_TEST_L3OUT node 101 eth1/1 due to Interface Configured For Breakout, debug message:  | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Chaos/epg-Web` | Configuration failed for uni/tn-SnV/ap-Chaos/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name SnV_FI-1B; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Evolution_X/epg-Web` | Configuration failed for uni/tn-SnV/ap-Evolution_X/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name SnV_FI-1B; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Power_Up/epg-Web` | Configuration failed for uni/tn-SnV/ap-Power_Up/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name SnV_FI-1B; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |
| SnV | Critical fault F0467 (EPG deployment on path failed) | `uni/tn-SnV/ap-Rescue/epg-Web` | Configuration failed for uni/tn-SnV/ap-Rescue/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name SnV_FI-1B; | Check the static path: interface policy group/AAEP, VLAN pool and domain must allow the EPG's encap on that port. |

## Warnings (22)

| Tenant | Check | Object DN | Why | Fix |
|---|---|---|---|---|
| Heroes | Config fault F3602 | `uni/tn-Heroes/ap-Save_The_Planet/epg-app` | Configuration Warning for EPG app due to Security features (contract association) present on the EPG mapped to an ESG via an EPG Selector (fvEPgSelector). Once appropriate contract configuration is done on the ESG, delete any contract association on this EPG. | See the APIC fault description and resolve the referenced object. |
| Heroes | Config fault F3602 | `uni/tn-Heroes/ap-Save_The_Planet/epg-web` | Configuration Warning for EPG web due to Security features (contract association) present on the EPG mapped to an ESG via an EPG Selector (fvEPgSelector). Once appropriate contract configuration is done on the ESG, delete any contract association on this EPG. | See the APIC fault description and resolve the referenced object. |
| Heroes | Contract unused | `uni/tn-Heroes/brc-anyy` | Contract is neither provided nor consumed. | Delete it or attach it to the intended provider and consumer EPGs. |
| Heroes | L3Out without external EPG | `uni/tn-Heroes/out-l3outDN` | L3Out has no external EPG (l3extInstP), so no external prefix is classified and no contract can apply. | Add an external EPG with the external subnets and contracts. |
| Heroes | Permit-any filter | `uni/tn-Heroes/brc-anyy` | Contract permits ALL traffic via tn-Heroes/flt-ip entry ip (etherType/protocol unspecified). | Replace with specific filters (protocol + destination port), e.g. tcp/443; keep 'common/default' for lab use only. |
| Niyi_Lab_Tenant | EPG isolated (no contracts) | `uni/tn-Niyi_Lab_Tenant/ap-Niyi_AP/epg-Web_EPG` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| Niyi_Lab_Tenant | L3 BD without subnet | `uni/tn-Niyi_Lab_Tenant/BD-Niyi_BD` | Unicast routing is enabled but the BD has no subnet (no gateway; IP learning without a subnet). | Add the gateway subnet, or disable unicast routing if the BD is meant to be Layer-2 only. |
| RAD-TN | EPG isolated (no contracts) | `uni/tn-RAD-TN/ap-RAD_App/epg-Rad_EPG1` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| RJIO | EPG isolated (no contracts) | `uni/tn-RJIO/ap-RJIO_1/epg-RJIO_DATA` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| RJIO | L3 BD without subnet | `uni/tn-RJIO/BD-RJIO_DATA_BD` | Unicast routing is enabled but the BD has no subnet (no gateway; IP learning without a subnet). | Add the gateway subnet, or disable unicast routing if the BD is meant to be Layer-2 only. |
| ROR | Contract provided, never consumed | `uni/tn-ROR/brc-ALLOW_ICMP_Ct` | Provided by 1 object(s) (e.g. tn-ROR/ctx-ROR_VRF/any) but no consumer, so it permits no flow. | Add the consumer EPG(s) or remove the provider relation. |
| ROR | Contract provided, never consumed | `uni/tn-ROR/brc-WEB_TO_OUTSIDE` | Provided by 1 object(s) (e.g. tn-ROR/ap-ROR_WEB_AP/epg-ROR_WEB_EPG) but no consumer, so it permits no flow. | Add the consumer EPG(s) or remove the provider relation. |
| ROR | vzAny contract | `uni/tn-ROR/ctx-ROR_VRF` | vzAny provides 1 / consumes 0 contract(s) (ALLOW_ICMP_Ct); this applies to EVERY EPG and external EPG in the VRF. | Confirm the vzAny relation is intended (common for shared services such as DNS/NTP/ICMP); keep its filters specific. |
| SnV | Contract provided, never consumed | `uni/tn-SnV/brc-web` | Provided by 4 object(s) (e.g. tn-SnV/ap-Chaos/epg-Web) but no consumer, so it permits no flow. | Add the consumer EPG(s) or remove the provider relation. |
| mgmt | BD unused | `uni/tn-mgmt/BD-inb` | No EPG is attached to this bridge domain. | Remove the BD or attach the intended EPGs. |
| mgmt | L3 BD without subnet | `uni/tn-mgmt/BD-inb` | Unicast routing is enabled but the BD has no subnet (no gateway; IP learning without a subnet). | Add the gateway subnet, or disable unicast routing if the BD is meant to be Layer-2 only. |
| oneaciapp | Tenant empty | `uni/tn-oneaciapp` | Tenant has no VRF, BD, application profile, contract or L3Out. | Delete the tenant if it is no longer needed, or bring it under NaC with its intended objects. |
| suar | EPG isolated (no contracts) | `uni/tn-suar/ap-suar-app/epg-suar-epg-1` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| suar | EPG isolated (no contracts) | `uni/tn-suar/ap-suar-app/epg-suar-epg-2` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| suar | EPG isolated (no contracts) | `uni/tn-suar/ap-suar-app/epg-suar-epg-3` | EPG neither provides nor consumes any contract, so in an enforced VRF it can only talk inside itself. | Add provider/consumer contracts for the flows it needs, or remove the EPG if unused. |
| suar | L3 BD without subnet | `uni/tn-suar/BD-suar-bd` | Unicast routing is enabled but the BD has no subnet (no gateway; IP learning without a subnet). | Add the gateway subnet, or disable unicast routing if the BD is meant to be Layer-2 only. |
| terraform_tenant_DT | Tenant empty | `uni/tn-terraform_tenant_DT` | Tenant has no VRF, BD, application profile, contract or L3Out. | Delete the tenant if it is no longer needed, or bring it under NaC with its intended objects. |

## Recommendations to look good

1. **Fix the broken relations first** - found: 5 broken relation(s) in 2 tenant(s): Critical fault F0467 (EPG deployment on path failed) (5)  
   Do: Create the missing targets (VRF, domain, L3Out, device context) or remove the stale relations; missing-target objects never deploy and APIC may silently fall back to tn-common defaults.
2. **Contract design: no permit-any, keep vzAny/preferred groups deliberate** - found: Permit-any filter: 2 (e.g. tn-Heroes/brc-anyy, tn-common/brc-default); vzAny contract: 1 (e.g. tn-ROR/ctx-ROR_VRF)  
   Do: Use specific filters (protocol + destination port, stateful where possible) instead of common/default or 'ip any'; reserve vzAny for shared services (DNS/NTP/ICMP) with narrow filters; keep every VRF enforced; avoid preferred groups except for migrations.
3. **Every contract needs both a provider and a consumer; remove dead/duplicate contracts** - found: Contract provided, never consumed: 3 (e.g. tn-ROR/brc-ALLOW_ICMP_Ct, tn-ROR/brc-WEB_TO_OUTSIDE); Contract unused: 1 (e.g. tn-Heroes/brc-anyy); EPG isolated (no contracts): 6 (e.g. tn-Niyi_Lab_Tenant/ap-Niyi_AP/epg-Web_EPG, tn-RAD-TN/ap-RAD_App/epg-Rad_EPG1)  
   Do: Model each flow as provider (server side) + consumer (client side) in NaC; delete unused and duplicate contracts (e.g. *-OLD) so the policy matches the intent.
4. **Make BD settings match their role (L2 vs L3)** - found: L3 BD without subnet: 5 (e.g. tn-Niyi_Lab_Tenant/BD-Niyi_BD, tn-RJIO/BD-RJIO_DATA_BD); L3 BD flooding: 4 (e.g. tn-ROR/BD-ROR_DB_BD, tn-ROR/BD-ROR_WEB_BD)  
   Do: L3 BD: unicast routing + gateway subnet, hardware proxy, ARP flooding off, limit IP learning to subnet. L2 BD: unicast routing off, ARP flooding on, unknown unicast flood, no subnets.
5. **Clean up unused objects** - found: Tenant empty: 2; VRF unused: 2; BD unused: 2; AP without EPGs: 1; Filter unused: 3; L3Out without external EPG: 2  
   Do: Delete leftovers or bring them under NaC; unused objects hide real intent and drift.
6. **Add descriptions** - found: 67 of 84 VRF/BD/AP/EPG/contract/filter/L3Out objects have no description.  
   Do: Set descr on every object (NaC: description:) - owner, purpose, ticket/change ID.
7. **Tag ownership (annotations) for NaC** - found: 66 of 84 objects have no annotation; in use: 'orchestrator:ansible' x18.  
   Do: Push everything through NaC/Terraform so objects carry 'orchestrator:terraform' (or a tag such as nac:owner=<team>); objects without it are hand-made and drift-prone.
8. **Adopt one naming convention** - found: name styles in use: Mixed 30, UPPER_SNAKE 15, lower 39; 0 generic/VLAN/IP-style names (e.g. ).  
   Do: e.g. <app>_VRF, <app>_<tier>_BD, <app>_AP, <tier>_EPG, <consumer>-to-<provider>_CON, <proto>-<port>_FLT; enforce it in the NaC schema/linting.
9. **Bind EPGs to a domain** - found: no domain: 10, missing domain: 0  
   Do: Every EPG that should carry endpoints needs a physical/VMM domain whose VLAN pool covers the encap.

## Informational (42)

| Tenant | Check | Object DN | Note |
|---|---|---|---|
| Heroes | EPG uses common contract | `uni/tn-Heroes/ap-Save_The_Planet/epg-app` | EPG provides 'power_up' resolved to tn-common/brc-power_up. |
| Heroes | EPG uses common contract | `uni/tn-Heroes/ap-Save_The_Planet/epg-app` | EPG consumes 'sql' resolved to tn-common/brc-sql. |
| Heroes | EPG uses common contract | `uni/tn-Heroes/ap-Save_The_Planet/epg-db` | EPG provides 'sql' resolved to tn-common/brc-sql. |
| Heroes | EPG uses common contract | `uni/tn-Heroes/ap-Save_The_Planet/epg-web` | EPG provides 'web' resolved to tn-common/brc-web. |
| Heroes | EPG uses common contract | `uni/tn-Heroes/ap-Save_The_Planet/epg-web` | EPG consumes 'sql' resolved to tn-common/brc-sql. |
| Niyi_Lab_Tenant | EPG without domain | `uni/tn-Niyi_Lab_Tenant/ap-Niyi_AP/epg-Web_EPG` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| Niyi_Lab_Tenant | EPG without static path | `uni/tn-Niyi_Lab_Tenant/ap-Niyi_AP/epg-Web_EPG` | No static path bindings (fvRsPathAtt). |
| RJIO | EPG without domain | `uni/tn-RJIO/ap-RJIO_1/epg-RJIO_DATA` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| RJIO | EPG without static path | `uni/tn-RJIO/ap-RJIO_1/epg-RJIO_DATA` | No static path bindings (fvRsPathAtt). |
| ROR | EPG without domain | `uni/tn-ROR/ap-ROR_WEB_AP/epg-ROR_DB_EPG` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| ROR | EPG without domain | `uni/tn-ROR/ap-ROR_WEB_AP/epg-ROR_WEB_EPG` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| ROR | EPG without static path | `uni/tn-ROR/ap-ROR_WEB_AP/epg-ROR_DB_EPG` | No static path bindings (fvRsPathAtt). |
| ROR | EPG without static path | `uni/tn-ROR/ap-ROR_WEB_AP/epg-ROR_WEB_EPG` | No static path bindings (fvRsPathAtt). |
| ROR | L3 BD flooding | `uni/tn-ROR/BD-ROR_DB_BD` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| ROR | L3 BD flooding | `uni/tn-ROR/BD-ROR_WEB_BD` | Routed BD with arpFlood=yes, unkMacUcastAct=proxy (legacy/migration style). |
| SnV | Contract scope limits pairs | `uni/tn-SnV/brc-database` | Scope 'application-profile' blocks 12 of 16 provider/consumer combinations (e.g. tn-SnV/ap-Power_Up/epg-Database -> tn-SnV/ap-Chaos/epg-Web); every user still has an in-scope partner. |
| common | AP without EPGs | `uni/tn-common/ap-default` | Application profile contains no EPG. (APIC system default object - informational) |
| common | BD VRF fallback to common | `uni/tn-common/BD-default` | BD has no VRF name (tnFvCtxName empty) and silently falls back to tn-common/ctx-default. (APIC system default object - informational) |
| common | BD unused | `uni/tn-common/BD-default` | No EPG is attached to this bridge domain. (APIC system default object - informational) |
| common | Filter unused | `uni/tn-common/flt-arp` | Filter is not referenced by any contract subject. |
| common | Filter unused | `uni/tn-common/flt-est` | Filter is not referenced by any contract subject. |
| common | Filter unused | `uni/tn-common/flt-icmp` | Filter is not referenced by any contract subject. |
| common | L3 BD without subnet | `uni/tn-common/BD-default` | Unicast routing is enabled but the BD has no subnet (no gateway; IP learning without a subnet). (APIC system default object - informational) |
| common | L3Out VRF fallback to common | `uni/tn-common/out-default` | L3Out has no VRF name and falls back to tn-common/ctx-default. (APIC system default object - informational) |
| common | L3Out without external EPG | `uni/tn-common/out-default` | L3Out has no external EPG (l3extInstP), so no external prefix is classified and no contract can apply. (APIC system default object - informational) |
| common | Permit-any filter | `uni/tn-common/brc-default` | Contract permits ALL traffic via tn-common/flt-default entry default (etherType/protocol unspecified). (APIC system default object - informational) |
| common | VRF unused | `uni/tn-common/ctx-copy` | No bridge domain or L3Out is attached to this VRF. (APIC system default object - informational) |
| cursor_tenant_10 | EPG without domain | `uni/tn-cursor_tenant_10/ap-cursor10_ap/epg-app` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| cursor_tenant_10 | EPG without domain | `uni/tn-cursor_tenant_10/ap-cursor10_ap/epg-db` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| cursor_tenant_10 | EPG without domain | `uni/tn-cursor_tenant_10/ap-cursor10_ap/epg-web` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| cursor_tenant_10 | EPG without static path | `uni/tn-cursor_tenant_10/ap-cursor10_ap/epg-app` | No static path bindings (fvRsPathAtt). |
| cursor_tenant_10 | EPG without static path | `uni/tn-cursor_tenant_10/ap-cursor10_ap/epg-db` | No static path bindings (fvRsPathAtt). |
| cursor_tenant_10 | EPG without static path | `uni/tn-cursor_tenant_10/ap-cursor10_ap/epg-web` | No static path bindings (fvRsPathAtt). |
| cursor_tenant_10 | L3 BD flooding | `uni/tn-cursor_tenant_10/BD-cursor10_app_bd` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| cursor_tenant_10 | L3 BD flooding | `uni/tn-cursor_tenant_10/BD-cursor10_web_bd` | Routed BD with arpFlood=yes, unkMacUcastAct=flood (legacy/migration style). |
| mgmt | VRF unused | `uni/tn-mgmt/ctx-oob` | No bridge domain or L3Out is attached to this VRF. (APIC system default object - informational) |
| suar | EPG without domain | `uni/tn-suar/ap-suar-app/epg-suar-epg-1` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| suar | EPG without domain | `uni/tn-suar/ap-suar-app/epg-suar-epg-2` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| suar | EPG without domain | `uni/tn-suar/ap-suar-app/epg-suar-epg-3` | No domain (fvRsDomAtt): the EPG cannot be deployed on any leaf port or VMM. |
| suar | EPG without static path | `uni/tn-suar/ap-suar-app/epg-suar-epg-1` | No static path bindings (fvRsPathAtt). |
| suar | EPG without static path | `uni/tn-suar/ap-suar-app/epg-suar-epg-2` | No static path bindings (fvRsPathAtt). |
| suar | EPG without static path | `uni/tn-suar/ap-suar-app/epg-suar-epg-3` | No static path bindings (fvRsPathAtt). |

## nac-test integrity failures

| Suite | Test | Reason |
|---|---|---|
| J TEST TENANT | Integrity J_TEST_TENANT: no critical or major faults | Critical/major faults: ['F0467 critical: Configuration failed for uni/tn-J_TEST_TENANT/out-J_TEST_L3OUT node 101 eth1/1 due to Interface Configured For Breakout, debug message: '] |
| SnV | Integrity SnV: no critical or major faults | Critical/major faults: ['F0467 critical: Configuration failed for uni/tn-SnV/ap-Chaos/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is p', 'F0467 critical: Configuration failed for uni/tn-SnV/ap-Evolution_X/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Por', 'F0467 critical: |

## Tenant faults (faultInst)

By severity: warning 32, critical 5; TCA/threshold faults (context only): 30

| Tenant | Sev | Code | Affected | Description |
|---|---|---|---|---|
| SnV | critical | F0467 | `uni/tn-SnV/ap-Chaos/epg-Web` | Configuration failed for uni/tn-SnV/ap-Chaos/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name SnV_FI-1 |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Power_Up/epg-Web` | Configuration failed for uni/tn-SnV/ap-Power_Up/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name SnV_F |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Rescue/epg-Web` | Configuration failed for uni/tn-SnV/ap-Rescue/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name SnV_FI- |
| SnV | critical | F0467 | `uni/tn-SnV/ap-Evolution_X/epg-Web` | Configuration failed for uni/tn-SnV/ap-Evolution_X/epg-Web node 101 eth1/10 due to Port is Member of Port Channel, debug message: port-part-of-port-channel: Port is part of a port-channel with name Sn |
| J_TEST_TENANT | critical | F0467 | `uni/tn-J_TEST_TENANT/out-J_TEST_L3OUT` | Configuration failed for uni/tn-J_TEST_TENANT/out-J_TEST_L3OUT node 101 eth1/1 due to Interface Configured For Breakout, debug message:  |

Read-only check (aaaLogin + GET). Score = 100 - 10 x broken - 3 x warnings (min 0).
