# ACI drift report: 2026-12-08

## DRIFT DETECTED - tests 42/129 passed, 87 failed; 197 added, 87 removed

- APIC: https://sandboxapicdc.cisco.com
- Generated: 2026-12-08 08:32:30 AEDT (Australia/Melbourne)
- Baseline: `baseline/data/` (frozen 2026-10-22 10:47 AEDT (Australia/Melbourne) by `scripts/drift_report.sh`)
- Status: `drift`

## nac-test

- Tests: **129** total, **42** passed, **87** failed, 0 skipped (nac-test exit code 87)

| Suite | Test | Kind | Reason |
|---|---|---|---|
| Heroes | Verify AP Heroes/Save_The_Planet | missing | Object uni/tn-Heroes/ap-Save_The_Planet not found on APIC |
| Heroes | Verify EPG Heroes/Save_The_Planet/web | missing | Object uni/tn-Heroes/ap-Save_The_Planet/epg-web not found on APIC |
| Heroes | Verify EPG Heroes/Save_The_Planet/app | missing | Object uni/tn-Heroes/ap-Save_The_Planet/epg-app not found on APIC |
| Heroes | Verify EPG Heroes/Save_The_Planet/db | missing | Object uni/tn-Heroes/ap-Save_The_Planet/epg-db not found on APIC |
| MUHC | Verify Tenant MUHC | missing | Object uni/tn-MUHC not found on APIC |
| MUHC | Verify BD MUHC/VLAN_2780_BD | missing | Object uni/tn-MUHC/BD-VLAN_2780_BD not found on APIC |
| MUHC | Verify BD MUHC/VLAN_2701_BD | missing | Object uni/tn-MUHC/BD-VLAN_2701_BD not found on APIC |
| MUHC | Verify Subnet MUHC/VLAN_2701_BD/172.26.200.1/24 | missing | Object uni/tn-MUHC/BD-VLAN_2701_BD/subnet-[172.26.200.1/24] not found on APIC |
| MUHC | Verify AP MUHC/LEGACY_APR | missing | Object uni/tn-MUHC/ap-LEGACY_APR not found on APIC |
| MUHC | Verify EPG MUHC/LEGACY_APR/VLAN_2780_EPG | missing | Object uni/tn-MUHC/ap-LEGACY_APR/epg-VLAN_2780_EPG not found on APIC |
| MUHC | Verify EPG MUHC/LEGACY_APR/VLAN_2701_EPG | missing | Object uni/tn-MUHC/ap-LEGACY_APR/epg-VLAN_2701_EPG not found on APIC |
| OS1 | Verify Tenant OS1 | missing | Object uni/tn-OS1 not found on APIC |
| OS1 | Verify VRF OS1/OS1 | missing | Object uni/tn-OS1/ctx-OS1 not found on APIC |
| OS1 | Verify BD OS1/VLAN1 | missing | Object uni/tn-OS1/BD-VLAN1 not found on APIC |
| OS1 | Verify BD OS1/vlan | missing | Object uni/tn-OS1/BD-vlan not found on APIC |
| OS1 | Verify Subnet OS1/vlan/10.10.10.1/24 | missing | Object uni/tn-OS1/BD-vlan/subnet-[10.10.10.1/24] not found on APIC |
| OS1 | Verify AP OS1/APP-Prod | missing | Object uni/tn-OS1/ap-APP-Prod not found on APIC |
| OS1 | Verify EPG OS1/APP-Prod/APP-WEB | missing | Object uni/tn-OS1/ap-APP-Prod/epg-APP-WEB not found on APIC |
| Prod | Verify VRF prod/prod.prod-vrf | missing | Object uni/tn-prod/ctx-prod.prod-vrf not found on APIC |
| Prod | Verify BD prod/10.1.103.0_24 | missing | Object uni/tn-prod/BD-10.1.103.0_24 not found on APIC |
| Prod | Verify Subnet prod/10.1.103.0_24/10.1.103.1/24 | missing | Object uni/tn-prod/BD-10.1.103.0_24/subnet-[10.1.103.1/24] not found on APIC |
| Prod | Verify BD prod/10.1.102.0_24 | missing | Object uni/tn-prod/BD-10.1.102.0_24 not found on APIC |
| Prod | Verify Subnet prod/10.1.102.0_24/10.1.102.1/24 | missing | Object uni/tn-prod/BD-10.1.102.0_24/subnet-[10.1.102.1/24] not found on APIC |
| Prod | Verify BD prod/10.1.101.0_24 | missing | Object uni/tn-prod/BD-10.1.101.0_24 not found on APIC |
| Prod | Verify Subnet prod/10.1.101.0_24/10.1.101.1/24 | missing | Object uni/tn-prod/BD-10.1.101.0_24/subnet-[10.1.101.1/24] not found on APIC |
| Prod | Verify BD prod/10.1.100.0_24 | missing | Object uni/tn-prod/BD-10.1.100.0_24 not found on APIC |
| Prod | Verify Subnet prod/10.1.100.0_24/10.1.100.1/24 | missing | Object uni/tn-prod/BD-10.1.100.0_24/subnet-[10.1.100.1/24] not found on APIC |
| Prod | Verify AP prod/vlans | missing | Object uni/tn-prod/ap-vlans not found on APIC |
| Prod | Verify EPG prod/vlans/vlan102 | missing | Object uni/tn-prod/ap-vlans/epg-vlan102 not found on APIC |
| Prod | Verify EPG prod/vlans/vlan100 | missing | Object uni/tn-prod/ap-vlans/epg-vlan100 not found on APIC |
| Prod | Verify EPG prod/vlans/vlan101 | missing | Object uni/tn-prod/ap-vlans/epg-vlan101 not found on APIC |
| ROR | Verify Tenant ROR | missing | Object uni/tn-ROR not found on APIC |
| ROR | Verify VRF ROR/ROR_VRF | missing | Object uni/tn-ROR/ctx-ROR_VRF not found on APIC |
| ROR | Verify BD ROR/ROR_WEB_BD | missing | Object uni/tn-ROR/BD-ROR_WEB_BD not found on APIC |
| ROR | Verify Subnet ROR/ROR_WEB_BD/203.0.113.1/24 | missing | Object uni/tn-ROR/BD-ROR_WEB_BD/subnet-[203.0.113.1/24] not found on APIC |
| ROR | Verify Subnet ROR/ROR_WEB_BD/3fff:cb:0:71::1/64 | missing | Object uni/tn-ROR/BD-ROR_WEB_BD/subnet-[3fff:cb:0:71::1/64] not found on APIC |
| ROR | Verify BD ROR/ROR_DB_BD | missing | Object uni/tn-ROR/BD-ROR_DB_BD not found on APIC |
| ROR | Verify Subnet ROR/ROR_DB_BD/10.33.6.1/24 | missing | Object uni/tn-ROR/BD-ROR_DB_BD/subnet-[10.33.6.1/24] not found on APIC |
| ROR | Verify Subnet ROR/ROR_DB_BD/fd00:a:17:6::1/64 | missing | Object uni/tn-ROR/BD-ROR_DB_BD/subnet-[fd00:a:17:6::1/64] not found on APIC |
| ROR | Verify AP ROR/ROR_WEB_AP | missing | Object uni/tn-ROR/ap-ROR_WEB_AP not found on APIC |
| ROR | Verify EPG ROR/ROR_WEB_AP/ROR_WEB_EPG | missing | Object uni/tn-ROR/ap-ROR_WEB_AP/epg-ROR_WEB_EPG not found on APIC |
| ROR | Verify EPG ROR/ROR_WEB_AP/ROR_DB_EPG | missing | Object uni/tn-ROR/ap-ROR_WEB_AP/epg-ROR_DB_EPG not found on APIC |
| TEST | Verify Tenant TEST | missing | Object uni/tn-TEST not found on APIC |
| TEST | Verify VRF TEST/TEST | missing | Object uni/tn-TEST/ctx-TEST not found on APIC |
| TEST | Verify BD TEST/TESTBD | missing | Object uni/tn-TEST/BD-TESTBD not found on APIC |
| TEST | Verify Subnet TEST/TESTBD/1.1.1.1/24 | missing | Object uni/tn-TEST/BD-TESTBD/subnet-[1.1.1.1/24] not found on APIC |
| TEST | Verify AP TEST/TEST_AAEP | missing | Object uni/tn-TEST/ap-TEST_AAEP not found on APIC |
| TEST | Verify EPG TEST/TEST_AAEP/TESTEPG | missing | Object uni/tn-TEST/ap-TEST_AAEP/epg-TESTEPG not found on APIC |
| TEST-ABC1 | Verify Tenant TEST-ABC1 | missing | Object uni/tn-TEST-ABC1 not found on APIC |
| TEST-ABC1 | Verify VRF TEST-ABC1/VRF-INT-TESTABC1 | missing | Object uni/tn-TEST-ABC1/ctx-VRF-INT-TESTABC1 not found on APIC |
| TEST-ABC1 | Verify BD TEST-ABC1/BD-INT-TESTABC1 | missing | Object uni/tn-TEST-ABC1/BD-BD-INT-TESTABC1 not found on APIC |
| TEST-ABC1 | Verify Subnet TEST-ABC1/BD-INT-TESTABC1/10.10.10.1/24 | missing | Object uni/tn-TEST-ABC1/BD-BD-INT-TESTABC1/subnet-[10.10.10.1/24] not found on APIC |
| TEST-ABC1 | Verify Subnet TEST-ABC1/BD-INT-TESTABC1/10.10.20.1/24 | missing | Object uni/tn-TEST-ABC1/BD-BD-INT-TESTABC1/subnet-[10.10.20.1/24] not found on APIC |
| TEST-ABC1 | Verify BD TEST-ABC1/BD-L2-TESTABC1 | missing | Object uni/tn-TEST-ABC1/BD-BD-L2-TESTABC1 not found on APIC |
| TN-DEDUP-LAB | Verify Tenant TN-DEDUP-LAB | missing | Object uni/tn-TN-DEDUP-LAB not found on APIC |
| TN-DEDUP-LAB | Verify VRF TN-DEDUP-LAB/VRF-LAB | missing | Object uni/tn-TN-DEDUP-LAB/ctx-VRF-LAB not found on APIC |
| TN-DEDUP-LAB | Verify BD TN-DEDUP-LAB/BD-LAB | missing | Object uni/tn-TN-DEDUP-LAB/BD-BD-LAB not found on APIC |
| TN-DEDUP-LAB | Verify Subnet TN-DEDUP-LAB/BD-LAB/10.99.1.1/24 | missing | Object uni/tn-TN-DEDUP-LAB/BD-BD-LAB/subnet-[10.99.1.1/24] not found on APIC |
| TN-DEDUP-LAB | Verify AP TN-DEDUP-LAB/AP-LAB | missing | Object uni/tn-TN-DEDUP-LAB/ap-AP-LAB not found on APIC |
| TN-DEDUP-LAB | Verify EPG TN-DEDUP-LAB/AP-LAB/EPG-Mon | missing | Object uni/tn-TN-DEDUP-LAB/ap-AP-LAB/epg-EPG-Mon not found on APIC |
| TN-DEDUP-LAB | Verify EPG TN-DEDUP-LAB/AP-LAB/EPG-Infra | missing | Object uni/tn-TN-DEDUP-LAB/ap-AP-LAB/epg-EPG-Infra not found on APIC |
| TN-DEDUP-LAB | Verify EPG TN-DEDUP-LAB/AP-LAB/EPG-Mail | missing | Object uni/tn-TN-DEDUP-LAB/ap-AP-LAB/epg-EPG-Mail not found on APIC |
| TN-DEDUP-LAB | Verify EPG TN-DEDUP-LAB/AP-LAB/EPG-Dir | missing | Object uni/tn-TN-DEDUP-LAB/ap-AP-LAB/epg-EPG-Dir not found on APIC |
| TN-DEDUP-LAB | Verify EPG TN-DEDUP-LAB/AP-LAB/EPG-Web | missing | Object uni/tn-TN-DEDUP-LAB/ap-AP-LAB/epg-EPG-Web not found on APIC |
| TN-DEDUP-LAB | Verify EPG TN-DEDUP-LAB/AP-LAB/EPG-App | missing | Object uni/tn-TN-DEDUP-LAB/ap-AP-LAB/epg-EPG-App not found on APIC |
| TN-DEDUP-LAB | Verify EPG TN-DEDUP-LAB/AP-LAB/EPG-DB | missing | Object uni/tn-TN-DEDUP-LAB/ap-AP-LAB/epg-EPG-DB not found on APIC |
| TN-DEDUP-LAB | Verify EPG TN-DEDUP-LAB/AP-LAB/EPG-Mgmt | missing | Object uni/tn-TN-DEDUP-LAB/ap-AP-LAB/epg-EPG-Mgmt not found on APIC |
| TN-DEDUP-LAB | Verify EPG TN-DEDUP-LAB/AP-LAB/EPG-Backup | missing | Object uni/tn-TN-DEDUP-LAB/ap-AP-LAB/epg-EPG-Backup not found on APIC |
| Test-Tenant | Verify Tenant Test-Tenant | missing | Object uni/tn-Test-Tenant not found on APIC |
| Test-Tenant | Verify VRF Test-Tenant/Test-VRF | missing | Object uni/tn-Test-Tenant/ctx-Test-VRF not found on APIC |
| Test-Tenant | Verify BD Test-Tenant/test-BD-01 | missing | Object uni/tn-Test-Tenant/BD-test-BD-01 not found on APIC |
| Test-Tenant | Verify Subnet Test-Tenant/test-BD-01/10.10.14.254/24 | missing | Object uni/tn-Test-Tenant/BD-test-BD-01/subnet-[10.10.14.254/24] not found on APIC |
| Test-Tenant | Verify Subnet Test-Tenant/test-BD-01/10.10.11.254/24 | missing | Object uni/tn-Test-Tenant/BD-test-BD-01/subnet-[10.10.11.254/24] not found on APIC |
| Test-Tenant | Verify Subnet Test-Tenant/test-BD-01/10.10.10.254/24 | missing | Object uni/tn-Test-Tenant/BD-test-BD-01/subnet-[10.10.10.254/24] not found on APIC |
| Test-Tenant | Verify Subnet Test-Tenant/test-BD-01/10.10.12.254/24 | missing | Object uni/tn-Test-Tenant/BD-test-BD-01/subnet-[10.10.12.254/24] not found on APIC |
| Test-Tenant | Verify AP Test-Tenant/Test-APP-Profile-01 | missing | Object uni/tn-Test-Tenant/ap-Test-APP-Profile-01 not found on APIC |
| Test-Tenant | Verify EPG Test-Tenant/Test-APP-Profile-01/test-epg-01 | missing | Object uni/tn-Test-Tenant/ap-Test-APP-Profile-01/epg-test-epg-01 not found on APIC |
| UT | Verify Tenant UT | missing | Object uni/tn-UT not found on APIC |
| UT | Verify VRF UT/UVRF | missing | Object uni/tn-UT/ctx-UVRF not found on APIC |
| UT | Verify VRF UT/FWVRF | missing | Object uni/tn-UT/ctx-FWVRF not found on APIC |
| UT | Verify BD UT/UBD | missing | Object uni/tn-UT/BD-UBD not found on APIC |
| UT | Verify Subnet UT/UBD/192.168.10.254/24 | missing | Object uni/tn-UT/BD-UBD/subnet-[192.168.10.254/24] not found on APIC |
| UT | Verify BD UT/FBD | missing | Object uni/tn-UT/BD-FBD not found on APIC |
| UT | Verify AP UT/UAP | missing | Object uni/tn-UT/ap-UAP not found on APIC |
| UT | Verify EPG UT/UAP/USER_EPG | missing | Object uni/tn-UT/ap-UAP/epg-USER_EPG not found on APIC |
| tn-MGK | Verify Tenant tn-MGK | missing | Object uni/tn-tn-MGK not found on APIC |
| tn-MGK | Verify VRF tn-MGK/ctx-MGK | missing | Object uni/tn-tn-MGK/ctx-ctx-MGK not found on APIC |

## Object counts (REST pull vs baseline)

| Type | Baseline | Current (APIC, all tenants) | Added | Removed |
|---|---:|---:|---:|---:|
| Tenant | 16 | 30 | 23 | 9 |
| VRF | 18 | 39 | 31 | 10 |
| BD | 23 | 50 | 44 | 17 |
| Subnet (BD) | 23 | 31 | 27 | 19 |
| AP | 16 | 30 | 23 | 9 |
| EPG | 33 | 59 | 49 | 23 |

Subnets are bridge-domain subnets only (EPG-level subnets are not in the baseline model).

## Added since baseline (197)

| Type | Tenant | DN |
|---|---|---|
| Tenant | Customer | `uni/tn-Customer` |
| Tenant | DevNetty_byJaime | `uni/tn-DevNetty_byJaime` |
| Tenant | IKUSI-HMFW-SHIELD | `uni/tn-IKUSI-HMFW-SHIELD` |
| Tenant | INFRAHUB-NAC | `uni/tn-INFRAHUB-NAC` |
| Tenant | KPMG-TENANT | `uni/tn-KPMG-TENANT` |
| Tenant | LAB-IAC-APPS | `uni/tn-LAB-IAC-APPS` |
| Tenant | LAB-IAC-CHAIN | `uni/tn-LAB-IAC-CHAIN` |
| Tenant | LAB-IAC-ESG | `uni/tn-LAB-IAC-ESG` |
| Tenant | LAB-IAC-RTCTL | `uni/tn-LAB-IAC-RTCTL` |
| Tenant | LAB-IAC-SVC | `uni/tn-LAB-IAC-SVC` |
| Tenant | LAB-IAC-USEG | `uni/tn-LAB-IAC-USEG` |
| Tenant | LAB-IAC-VLANREUSE | `uni/tn-LAB-IAC-VLANREUSE` |
| Tenant | LAB-IAC-VMM | `uni/tn-LAB-IAC-VMM` |
| Tenant | MUNSUR-AVAYA-APP | `uni/tn-MUNSUR-AVAYA-APP` |
| Tenant | RAD-TN | `uni/tn-RAD-TN` |
| Tenant | Steve-NetCentric | `uni/tn-Steve-NetCentric` |
| Tenant | TF_LAB_SAMAN | `uni/tn-TF_LAB_SAMAN` |
| Tenant | Tenant_Account | `uni/tn-Tenant_Account` |
| Tenant | ULISE | `uni/tn-ULISE` |
| Tenant | Ujwal_Tenants | `uni/tn-Ujwal_Tenants` |
| Tenant | hubv2-sim-external_Tn | `uni/tn-hubv2-sim-external_Tn` |
| Tenant | hubv2-sim-internal_Tn | `uni/tn-hubv2-sim-internal_Tn` |
| Tenant | test | `uni/tn-test` |
| VRF | Customer | `uni/tn-Customer/ctx-default` |
| VRF | DevNetty_byJaime | `uni/tn-DevNetty_byJaime/ctx-VRF_ANSIBLE` |
| VRF | INFRAHUB-NAC | `uni/tn-INFRAHUB-NAC/ctx-NAC-VRF` |
| VRF | KPMG-TENANT | `uni/tn-KPMG-TENANT/ctx-KPMG-VRF` |
| VRF | LAB-IAC-APPS | `uni/tn-LAB-IAC-APPS/ctx-VRF-PROD` |
| VRF | LAB-IAC-CHAIN | `uni/tn-LAB-IAC-CHAIN/ctx-VRF1` |
| VRF | LAB-IAC-ESG | `uni/tn-LAB-IAC-ESG/ctx-VRF1` |
| VRF | LAB-IAC-RTCTL | `uni/tn-LAB-IAC-RTCTL/ctx-VRF-CONS` |
| VRF | LAB-IAC-RTCTL | `uni/tn-LAB-IAC-RTCTL/ctx-VRF-PROV` |
| VRF | LAB-IAC-SVC | `uni/tn-LAB-IAC-SVC/ctx-VRF-SVC` |
| VRF | LAB-IAC-USEG | `uni/tn-LAB-IAC-USEG/ctx-VRF1` |
| VRF | LAB-IAC-VLANREUSE | `uni/tn-LAB-IAC-VLANREUSE/ctx-VRF1` |
| VRF | LAB-IAC-VMM | `uni/tn-LAB-IAC-VMM/ctx-VRF-VMM` |
| VRF | MUNSUR-AVAYA-APP | `uni/tn-MUNSUR-AVAYA-APP/ctx-MUNSUR-AVAYA-VRF` |
| VRF | RAD-TN | `uni/tn-RAD-TN/ctx-RAD-VRF1` |
| VRF | Steve-NetCentric | `uni/tn-Steve-NetCentric/ctx-NC-VRF` |
| VRF | TF_LAB_SAMAN | `uni/tn-TF_LAB_SAMAN/ctx-VRF_PROD` |
| VRF | Tenant_Account | `uni/tn-Tenant_Account/ctx-TE_VRF_ACC` |
| VRF | hubv2-sim-external_Tn | `uni/tn-hubv2-sim-external_Tn/ctx-ft_default_VRF` |
| VRF | hubv2-sim-external_Tn | `uni/tn-hubv2-sim-external_Tn/ctx-it_default_VRF` |
| VRF | hubv2-sim-external_Tn | `uni/tn-hubv2-sim-external_Tn/ctx-mt_default_VRF` |
| VRF | hubv2-sim-external_Tn | `uni/tn-hubv2-sim-external_Tn/ctx-pr_default_VRF` |
| VRF | hubv2-sim-external_Tn | `uni/tn-hubv2-sim-external_Tn/ctx-pt_default_VRF` |
| VRF | hubv2-sim-external_Tn | `uni/tn-hubv2-sim-external_Tn/ctx-st_default_VRF` |
| VRF | hubv2-sim-internal_Tn | `uni/tn-hubv2-sim-internal_Tn/ctx-ft_default_VRF` |
| VRF | hubv2-sim-internal_Tn | `uni/tn-hubv2-sim-internal_Tn/ctx-it_default_VRF` |
| VRF | hubv2-sim-internal_Tn | `uni/tn-hubv2-sim-internal_Tn/ctx-mt_default_VRF` |
| VRF | hubv2-sim-internal_Tn | `uni/tn-hubv2-sim-internal_Tn/ctx-pr_default_VRF` |
| VRF | hubv2-sim-internal_Tn | `uni/tn-hubv2-sim-internal_Tn/ctx-pt_default_VRF` |
| VRF | hubv2-sim-internal_Tn | `uni/tn-hubv2-sim-internal_Tn/ctx-st_default_VRF` |
| VRF | test | `uni/tn-test/ctx-VRF` |
| BD | Customer | `uni/tn-Customer/BD-servers` |
| BD | DevNetty_byJaime | `uni/tn-DevNetty_byJaime/BD-PROD_BD` |
| BD | INFRAHUB-NAC | `uni/tn-INFRAHUB-NAC/BD-NAC-BD` |
| BD | INFRAHUB-NAC | `uni/tn-INFRAHUB-NAC/BD-testtest-BD` |
| BD | INFRAHUB-NAC | `uni/tn-INFRAHUB-NAC/BD-web-BD` |
| BD | KPMG-TENANT | `uni/tn-KPMG-TENANT/BD-KPMG-DB_BD` |
| BD | KPMG-TENANT | `uni/tn-KPMG-TENANT/BD-KPMG-WEB_BD` |
| BD | LAB-IAC-APPS | `uni/tn-LAB-IAC-APPS/BD-BD-10.61.1.0_24` |
| BD | LAB-IAC-APPS | `uni/tn-LAB-IAC-APPS/BD-BD-10.61.2.0_24` |
| BD | LAB-IAC-APPS | `uni/tn-LAB-IAC-APPS/BD-BD-10.61.3.0_24` |
| BD | LAB-IAC-APPS | `uni/tn-LAB-IAC-APPS/BD-BD-10.61.9.0_24` |
| BD | LAB-IAC-CHAIN | `uni/tn-LAB-IAC-CHAIN/BD-BD-SRV` |
| BD | LAB-IAC-ESG | `uni/tn-LAB-IAC-ESG/BD-BD-20` |
| BD | LAB-IAC-RTCTL | `uni/tn-LAB-IAC-RTCTL/BD-BD-CONS` |
| BD | LAB-IAC-RTCTL | `uni/tn-LAB-IAC-RTCTL/BD-BD-PROV` |
| BD | LAB-IAC-SVC | `uni/tn-LAB-IAC-SVC/BD-BD-APP` |
| BD | LAB-IAC-SVC | `uni/tn-LAB-IAC-SVC/BD-BD-FW-SVC` |
| BD | LAB-IAC-SVC | `uni/tn-LAB-IAC-SVC/BD-BD-WEB` |
| BD | LAB-IAC-USEG | `uni/tn-LAB-IAC-USEG/BD-BD-10` |
| BD | LAB-IAC-VLANREUSE | `uni/tn-LAB-IAC-VLANREUSE/BD-BD-A` |
| BD | LAB-IAC-VLANREUSE | `uni/tn-LAB-IAC-VLANREUSE/BD-BD-B` |
| BD | LAB-IAC-VMM | `uni/tn-LAB-IAC-VMM/BD-BD-10.62.1.0_24` |
| BD | MUNSUR-AVAYA-APP | `uni/tn-MUNSUR-AVAYA-APP/BD-MUNSUR-AVAYA-BD-APP` |
| BD | MUNSUR-AVAYA-APP | `uni/tn-MUNSUR-AVAYA-APP/BD-MUNSUR-AVAYA-BD-MEDIA` |
| BD | RAD-TN | `uni/tn-RAD-TN/BD-RadBD1` |
| BD | Steve-NetCentric | `uni/tn-Steve-NetCentric/BD-VLAN10-BD` |
| BD | Steve-NetCentric | `uni/tn-Steve-NetCentric/BD-VLAN20-BD` |
| BD | Steve-NetCentric | `uni/tn-Steve-NetCentric/BD-VLAN30-BD` |
| BD | TF_LAB_SAMAN | `uni/tn-TF_LAB_SAMAN/BD-BD_10` |
| BD | Tenant_Account | `uni/tn-Tenant_Account/BD-TE_ACC` |
| BD | ULISE | `uni/tn-ULISE/BD-BD_01` |
| BD | ULISE | `uni/tn-ULISE/BD-BD_02` |
| BD | ULISE | `uni/tn-ULISE/BD-BD_03` |
| BD | ULISE | `uni/tn-ULISE/BD-BD_04` |
| BD | ULISE | `uni/tn-ULISE/BD-BD_05` |
| BD | ULISE | `uni/tn-ULISE/BD-BD_06` |
| BD | ULISE | `uni/tn-ULISE/BD-BD_07` |
| BD | ULISE | `uni/tn-ULISE/BD-BD_08` |
| BD | ULISE | `uni/tn-ULISE/BD-BD_10` |
| BD | ULISE | `uni/tn-ULISE/BD-BD_11` |
| BD | ULISE | `uni/tn-ULISE/BD-BD_12` |
| BD | ULISE | `uni/tn-ULISE/BD-BD_13` |
| BD | ULISE | `uni/tn-ULISE/BD-BD_14` |
| BD | ULISE | `uni/tn-ULISE/BD-BD_15` |
| Subnet (BD) | DevNetty_byJaime | `uni/tn-DevNetty_byJaime/BD-PROD_BD/subnet-[10.1.1.1/24]` |
| Subnet (BD) | INFRAHUB-NAC | `uni/tn-INFRAHUB-NAC/BD-NAC-BD/subnet-[10.250.1.1/24]` |
| Subnet (BD) | INFRAHUB-NAC | `uni/tn-INFRAHUB-NAC/BD-testtest-BD/subnet-[10.250.2.1/24]` |
| Subnet (BD) | INFRAHUB-NAC | `uni/tn-INFRAHUB-NAC/BD-web-BD/subnet-[10.250.0.1/24]` |
| Subnet (BD) | KPMG-TENANT | `uni/tn-KPMG-TENANT/BD-KPMG-DB_BD/subnet-[10.10.20.1/24]` |
| Subnet (BD) | KPMG-TENANT | `uni/tn-KPMG-TENANT/BD-KPMG-WEB_BD/subnet-[10.10.10.1/24]` |
| Subnet (BD) | LAB-IAC-APPS | `uni/tn-LAB-IAC-APPS/BD-BD-10.61.1.0_24/subnet-[10.61.1.1/24]` |
| Subnet (BD) | LAB-IAC-APPS | `uni/tn-LAB-IAC-APPS/BD-BD-10.61.2.0_24/subnet-[10.61.2.1/24]` |
| Subnet (BD) | LAB-IAC-APPS | `uni/tn-LAB-IAC-APPS/BD-BD-10.61.3.0_24/subnet-[10.61.3.1/24]` |
| Subnet (BD) | LAB-IAC-APPS | `uni/tn-LAB-IAC-APPS/BD-BD-10.61.9.0_24/subnet-[10.61.9.1/24]` |
| Subnet (BD) | LAB-IAC-CHAIN | `uni/tn-LAB-IAC-CHAIN/BD-BD-SRV/subnet-[10.36.0.1/24]` |
| Subnet (BD) | LAB-IAC-ESG | `uni/tn-LAB-IAC-ESG/BD-BD-20/subnet-[10.20.20.1/24]` |
| Subnet (BD) | LAB-IAC-RTCTL | `uni/tn-LAB-IAC-RTCTL/BD-BD-CONS/subnet-[10.67.2.1/24]` |
| Subnet (BD) | LAB-IAC-RTCTL | `uni/tn-LAB-IAC-RTCTL/BD-BD-PROV/subnet-[10.67.1.1/24]` |
| Subnet (BD) | LAB-IAC-SVC | `uni/tn-LAB-IAC-SVC/BD-BD-APP/subnet-[10.66.2.1/24]` |
| Subnet (BD) | LAB-IAC-SVC | `uni/tn-LAB-IAC-SVC/BD-BD-FW-SVC/subnet-[10.66.250.1/24]` |
| Subnet (BD) | LAB-IAC-SVC | `uni/tn-LAB-IAC-SVC/BD-BD-WEB/subnet-[10.66.1.1/24]` |
| Subnet (BD) | LAB-IAC-USEG | `uni/tn-LAB-IAC-USEG/BD-BD-10/subnet-[10.10.10.1/24]` |
| Subnet (BD) | LAB-IAC-VLANREUSE | `uni/tn-LAB-IAC-VLANREUSE/BD-BD-A/subnet-[10.61.0.1/24]` |
| Subnet (BD) | LAB-IAC-VLANREUSE | `uni/tn-LAB-IAC-VLANREUSE/BD-BD-B/subnet-[10.62.0.1/24]` |
| Subnet (BD) | LAB-IAC-VMM | `uni/tn-LAB-IAC-VMM/BD-BD-10.62.1.0_24/subnet-[10.62.1.1/24]` |
| Subnet (BD) | MUNSUR-AVAYA-APP | `uni/tn-MUNSUR-AVAYA-APP/BD-MUNSUR-AVAYA-BD-APP/subnet-[10.20.10.1/24]` |
| Subnet (BD) | MUNSUR-AVAYA-APP | `uni/tn-MUNSUR-AVAYA-APP/BD-MUNSUR-AVAYA-BD-MEDIA/subnet-[10.20.20.1/24]` |
| Subnet (BD) | RAD-TN | `uni/tn-RAD-TN/BD-RadBD1/subnet-[10.10.10.1/24]` |
| Subnet (BD) | Steve-NetCentric | `uni/tn-Steve-NetCentric/BD-VLAN10-BD/subnet-[10.10.10.1/24]` |
| Subnet (BD) | Steve-NetCentric | `uni/tn-Steve-NetCentric/BD-VLAN20-BD/subnet-[10.10.20.1/24]` |
| Subnet (BD) | Steve-NetCentric | `uni/tn-Steve-NetCentric/BD-VLAN30-BD/subnet-[10.10.30.1/24]` |
| AP | Customer | `uni/tn-Customer/ap-all` |
| AP | INFRAHUB-NAC | `uni/tn-INFRAHUB-NAC/ap-NAC-AP` |
| AP | INFRAHUB-NAC | `uni/tn-INFRAHUB-NAC/ap-testtest-AP` |
| AP | INFRAHUB-NAC | `uni/tn-INFRAHUB-NAC/ap-web-AP` |
| AP | KPMG-TENANT | `uni/tn-KPMG-TENANT/ap-KPMG-APP` |
| AP | LAB-IAC-APPS | `uni/tn-LAB-IAC-APPS/ap-AP-CRM` |
| AP | LAB-IAC-APPS | `uni/tn-LAB-IAC-APPS/ap-AP-NETWORK` |
| AP | LAB-IAC-APPS | `uni/tn-LAB-IAC-APPS/ap-AP-PAYROLL` |
| AP | LAB-IAC-APPS | `uni/tn-LAB-IAC-APPS/ap-AP-SHARED` |
| AP | LAB-IAC-CHAIN | `uni/tn-LAB-IAC-CHAIN/ap-AP1` |
| AP | LAB-IAC-ESG | `uni/tn-LAB-IAC-ESG/ap-AP1` |
| AP | LAB-IAC-RTCTL | `uni/tn-LAB-IAC-RTCTL/ap-AP-RTCTL` |
| AP | LAB-IAC-SVC | `uni/tn-LAB-IAC-SVC/ap-AP-SVC` |
| AP | LAB-IAC-USEG | `uni/tn-LAB-IAC-USEG/ap-AP1` |
| AP | LAB-IAC-VLANREUSE | `uni/tn-LAB-IAC-VLANREUSE/ap-AP1` |
| AP | LAB-IAC-VMM | `uni/tn-LAB-IAC-VMM/ap-AP-VMM` |
| AP | MUNSUR-AVAYA-APP | `uni/tn-MUNSUR-AVAYA-APP/ap-MUNSUR-AVAYA-AP-CORE` |
| AP | RAD-TN | `uni/tn-RAD-TN/ap-RAD_App` |
| AP | Steve-NetCentric | `uni/tn-Steve-NetCentric/ap-Network-Centric` |
| AP | ULISE | `uni/tn-ULISE/ap-AP_ULISE` |
| AP | hubv2-sim-external_Tn | `uni/tn-hubv2-sim-external_Tn/ap-hubv2-sim-external_AP` |
| AP | hubv2-sim-internal_Tn | `uni/tn-hubv2-sim-internal_Tn/ap-hubv2-sim-internal_AP` |
| AP | oneaciapp | `uni/tn-oneaciapp/ap-oneaciapp` |
| EPG | Customer | `uni/tn-Customer/ap-all/epg-servers` |
| EPG | INFRAHUB-NAC | `uni/tn-INFRAHUB-NAC/ap-NAC-AP/epg-NAC-EPG` |
| EPG | INFRAHUB-NAC | `uni/tn-INFRAHUB-NAC/ap-testtest-AP/epg-testtest-EPG` |
| EPG | INFRAHUB-NAC | `uni/tn-INFRAHUB-NAC/ap-web-AP/epg-web-EPG` |
| EPG | KPMG-TENANT | `uni/tn-KPMG-TENANT/ap-KPMG-APP/epg-KPMG-DB-EPG` |
| EPG | KPMG-TENANT | `uni/tn-KPMG-TENANT/ap-KPMG-APP/epg-KPMG-WEB-EPG` |
| EPG | LAB-IAC-APPS | `uni/tn-LAB-IAC-APPS/ap-AP-NETWORK/epg-EPG-VLAN3611` |
| EPG | LAB-IAC-APPS | `uni/tn-LAB-IAC-APPS/ap-AP-NETWORK/epg-EPG-VLAN3612` |
| EPG | LAB-IAC-APPS | `uni/tn-LAB-IAC-APPS/ap-AP-NETWORK/epg-EPG-VLAN3613` |
| EPG | LAB-IAC-APPS | `uni/tn-LAB-IAC-APPS/ap-AP-NETWORK/epg-EPG-VLAN3614` |
| EPG | LAB-IAC-CHAIN | `uni/tn-LAB-IAC-CHAIN/ap-AP1/epg-EPG-SRV` |
| EPG | LAB-IAC-ESG | `uni/tn-LAB-IAC-ESG/ap-AP1/epg-EPG-BASE` |
| EPG | LAB-IAC-RTCTL | `uni/tn-LAB-IAC-RTCTL/ap-AP-RTCTL/epg-EPG-CONS` |
| EPG | LAB-IAC-RTCTL | `uni/tn-LAB-IAC-RTCTL/ap-AP-RTCTL/epg-EPG-PROV` |
| EPG | LAB-IAC-SVC | `uni/tn-LAB-IAC-SVC/ap-AP-SVC/epg-EPG-APP` |
| EPG | LAB-IAC-SVC | `uni/tn-LAB-IAC-SVC/ap-AP-SVC/epg-EPG-WEB` |
| EPG | LAB-IAC-USEG | `uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-APP` |
| EPG | LAB-IAC-USEG | `uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-BASE` |
| EPG | LAB-IAC-USEG | `uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-DB` |
| EPG | LAB-IAC-USEG | `uni/tn-LAB-IAC-USEG/ap-AP1/epg-EPG-WEB` |
| EPG | LAB-IAC-VLANREUSE | `uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-A` |
| EPG | LAB-IAC-VLANREUSE | `uni/tn-LAB-IAC-VLANREUSE/ap-AP1/epg-EPG-B` |
| EPG | LAB-IAC-VMM | `uni/tn-LAB-IAC-VMM/ap-AP-VMM/epg-EPG-ESXI-MGMT` |
| EPG | LAB-IAC-VMM | `uni/tn-LAB-IAC-VMM/ap-AP-VMM/epg-EPG-WEB` |
| EPG | MUNSUR-AVAYA-APP | `uni/tn-MUNSUR-AVAYA-APP/ap-MUNSUR-AVAYA-AP-CORE/epg-MUNSUR-AVAYA-EPG-APP` |
| EPG | MUNSUR-AVAYA-APP | `uni/tn-MUNSUR-AVAYA-APP/ap-MUNSUR-AVAYA-AP-CORE/epg-MUNSUR-AVAYA-EPG-MEDIA` |
| EPG | RAD-TN | `uni/tn-RAD-TN/ap-RAD_App/epg-Rad_EPG1` |
| EPG | Steve-NetCentric | `uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN10-EPG` |
| EPG | Steve-NetCentric | `uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN20-EPG` |
| EPG | Steve-NetCentric | `uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN30-EPG` |
| EPG | ULISE | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_01_A` |
| EPG | ULISE | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_02_A_A` |
| EPG | ULISE | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_03_A` |
| EPG | ULISE | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_03_B` |
| EPG | ULISE | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_04_A` |
| EPG | ULISE | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_05_A` |
| EPG | ULISE | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_06_A` |
| EPG | ULISE | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_07_A` |
| EPG | ULISE | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_08_A` |
| EPG | ULISE | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_09_A` |
| EPG | ULISE | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_09_B` |
| EPG | ULISE | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_10_A` |
| EPG | ULISE | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_11_A` |
| EPG | ULISE | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_12_A` |
| EPG | ULISE | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_13_A` |
| EPG | ULISE | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_14_A` |
| EPG | ULISE | `uni/tn-ULISE/ap-AP_ULISE/epg-EPG_15_A` |
| EPG | common | `uni/tn-common/ap-default/epg-deep` |
| EPG | oneaciapp | `uni/tn-oneaciapp/ap-oneaciapp/epg-oneaciapp` |

## Removed since baseline (87)

| Type | Tenant | DN |
|---|---|---|
| Tenant | MUHC | `uni/tn-MUHC` |
| Tenant | OS1 | `uni/tn-OS1` |
| Tenant | ROR | `uni/tn-ROR` |
| Tenant | TEST | `uni/tn-TEST` |
| Tenant | TEST-ABC1 | `uni/tn-TEST-ABC1` |
| Tenant | TN-DEDUP-LAB | `uni/tn-TN-DEDUP-LAB` |
| Tenant | Test-Tenant | `uni/tn-Test-Tenant` |
| Tenant | UT | `uni/tn-UT` |
| Tenant | tn-MGK | `uni/tn-tn-MGK` |
| VRF | OS1 | `uni/tn-OS1/ctx-OS1` |
| VRF | ROR | `uni/tn-ROR/ctx-ROR_VRF` |
| VRF | TEST-ABC1 | `uni/tn-TEST-ABC1/ctx-VRF-INT-TESTABC1` |
| VRF | TEST | `uni/tn-TEST/ctx-TEST` |
| VRF | TN-DEDUP-LAB | `uni/tn-TN-DEDUP-LAB/ctx-VRF-LAB` |
| VRF | Test-Tenant | `uni/tn-Test-Tenant/ctx-Test-VRF` |
| VRF | UT | `uni/tn-UT/ctx-FWVRF` |
| VRF | UT | `uni/tn-UT/ctx-UVRF` |
| VRF | prod | `uni/tn-prod/ctx-prod.prod-vrf` |
| VRF | tn-MGK | `uni/tn-tn-MGK/ctx-ctx-MGK` |
| BD | MUHC | `uni/tn-MUHC/BD-VLAN_2701_BD` |
| BD | MUHC | `uni/tn-MUHC/BD-VLAN_2780_BD` |
| BD | OS1 | `uni/tn-OS1/BD-VLAN1` |
| BD | OS1 | `uni/tn-OS1/BD-vlan` |
| BD | ROR | `uni/tn-ROR/BD-ROR_DB_BD` |
| BD | ROR | `uni/tn-ROR/BD-ROR_WEB_BD` |
| BD | TEST-ABC1 | `uni/tn-TEST-ABC1/BD-BD-INT-TESTABC1` |
| BD | TEST-ABC1 | `uni/tn-TEST-ABC1/BD-BD-L2-TESTABC1` |
| BD | TEST | `uni/tn-TEST/BD-TESTBD` |
| BD | TN-DEDUP-LAB | `uni/tn-TN-DEDUP-LAB/BD-BD-LAB` |
| BD | Test-Tenant | `uni/tn-Test-Tenant/BD-test-BD-01` |
| BD | UT | `uni/tn-UT/BD-FBD` |
| BD | UT | `uni/tn-UT/BD-UBD` |
| BD | prod | `uni/tn-prod/BD-10.1.100.0_24` |
| BD | prod | `uni/tn-prod/BD-10.1.101.0_24` |
| BD | prod | `uni/tn-prod/BD-10.1.102.0_24` |
| BD | prod | `uni/tn-prod/BD-10.1.103.0_24` |
| Subnet (BD) | MUHC | `uni/tn-MUHC/BD-VLAN_2701_BD/subnet-[172.26.200.1/24]` |
| Subnet (BD) | OS1 | `uni/tn-OS1/BD-vlan/subnet-[10.10.10.1/24]` |
| Subnet (BD) | ROR | `uni/tn-ROR/BD-ROR_DB_BD/subnet-[10.33.6.1/24]` |
| Subnet (BD) | ROR | `uni/tn-ROR/BD-ROR_DB_BD/subnet-[fd00:a:17:6::1/64]` |
| Subnet (BD) | ROR | `uni/tn-ROR/BD-ROR_WEB_BD/subnet-[203.0.113.1/24]` |
| Subnet (BD) | ROR | `uni/tn-ROR/BD-ROR_WEB_BD/subnet-[3fff:cb:0:71::1/64]` |
| Subnet (BD) | TEST-ABC1 | `uni/tn-TEST-ABC1/BD-BD-INT-TESTABC1/subnet-[10.10.10.1/24]` |
| Subnet (BD) | TEST-ABC1 | `uni/tn-TEST-ABC1/BD-BD-INT-TESTABC1/subnet-[10.10.20.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-TESTBD/subnet-[1.1.1.1/24]` |
| Subnet (BD) | TN-DEDUP-LAB | `uni/tn-TN-DEDUP-LAB/BD-BD-LAB/subnet-[10.99.1.1/24]` |
| Subnet (BD) | Test-Tenant | `uni/tn-Test-Tenant/BD-test-BD-01/subnet-[10.10.10.254/24]` |
| Subnet (BD) | Test-Tenant | `uni/tn-Test-Tenant/BD-test-BD-01/subnet-[10.10.11.254/24]` |
| Subnet (BD) | Test-Tenant | `uni/tn-Test-Tenant/BD-test-BD-01/subnet-[10.10.12.254/24]` |
| Subnet (BD) | Test-Tenant | `uni/tn-Test-Tenant/BD-test-BD-01/subnet-[10.10.14.254/24]` |
| Subnet (BD) | UT | `uni/tn-UT/BD-UBD/subnet-[192.168.10.254/24]` |
| Subnet (BD) | prod | `uni/tn-prod/BD-10.1.100.0_24/subnet-[10.1.100.1/24]` |
| Subnet (BD) | prod | `uni/tn-prod/BD-10.1.101.0_24/subnet-[10.1.101.1/24]` |
| Subnet (BD) | prod | `uni/tn-prod/BD-10.1.102.0_24/subnet-[10.1.102.1/24]` |
| Subnet (BD) | prod | `uni/tn-prod/BD-10.1.103.0_24/subnet-[10.1.103.1/24]` |
| AP | Heroes | `uni/tn-Heroes/ap-Save_The_Planet` |
| AP | MUHC | `uni/tn-MUHC/ap-LEGACY_APR` |
| AP | OS1 | `uni/tn-OS1/ap-APP-Prod` |
| AP | ROR | `uni/tn-ROR/ap-ROR_WEB_AP` |
| AP | TEST | `uni/tn-TEST/ap-TEST_AAEP` |
| AP | TN-DEDUP-LAB | `uni/tn-TN-DEDUP-LAB/ap-AP-LAB` |
| AP | Test-Tenant | `uni/tn-Test-Tenant/ap-Test-APP-Profile-01` |
| AP | UT | `uni/tn-UT/ap-UAP` |
| AP | prod | `uni/tn-prod/ap-vlans` |
| EPG | Heroes | `uni/tn-Heroes/ap-Save_The_Planet/epg-app` |
| EPG | Heroes | `uni/tn-Heroes/ap-Save_The_Planet/epg-db` |
| EPG | Heroes | `uni/tn-Heroes/ap-Save_The_Planet/epg-web` |
| EPG | MUHC | `uni/tn-MUHC/ap-LEGACY_APR/epg-VLAN_2701_EPG` |
| EPG | MUHC | `uni/tn-MUHC/ap-LEGACY_APR/epg-VLAN_2780_EPG` |
| EPG | OS1 | `uni/tn-OS1/ap-APP-Prod/epg-APP-WEB` |
| EPG | ROR | `uni/tn-ROR/ap-ROR_WEB_AP/epg-ROR_DB_EPG` |
| EPG | ROR | `uni/tn-ROR/ap-ROR_WEB_AP/epg-ROR_WEB_EPG` |
| EPG | TEST | `uni/tn-TEST/ap-TEST_AAEP/epg-TESTEPG` |
| EPG | TN-DEDUP-LAB | `uni/tn-TN-DEDUP-LAB/ap-AP-LAB/epg-EPG-App` |
| EPG | TN-DEDUP-LAB | `uni/tn-TN-DEDUP-LAB/ap-AP-LAB/epg-EPG-Backup` |
| EPG | TN-DEDUP-LAB | `uni/tn-TN-DEDUP-LAB/ap-AP-LAB/epg-EPG-DB` |
| EPG | TN-DEDUP-LAB | `uni/tn-TN-DEDUP-LAB/ap-AP-LAB/epg-EPG-Dir` |
| EPG | TN-DEDUP-LAB | `uni/tn-TN-DEDUP-LAB/ap-AP-LAB/epg-EPG-Infra` |
| EPG | TN-DEDUP-LAB | `uni/tn-TN-DEDUP-LAB/ap-AP-LAB/epg-EPG-Mail` |
| EPG | TN-DEDUP-LAB | `uni/tn-TN-DEDUP-LAB/ap-AP-LAB/epg-EPG-Mgmt` |
| EPG | TN-DEDUP-LAB | `uni/tn-TN-DEDUP-LAB/ap-AP-LAB/epg-EPG-Mon` |
| EPG | TN-DEDUP-LAB | `uni/tn-TN-DEDUP-LAB/ap-AP-LAB/epg-EPG-Web` |
| EPG | Test-Tenant | `uni/tn-Test-Tenant/ap-Test-APP-Profile-01/epg-test-epg-01` |
| EPG | UT | `uni/tn-UT/ap-UAP/epg-USER_EPG` |
| EPG | prod | `uni/tn-prod/ap-vlans/epg-vlan100` |
| EPG | prod | `uni/tn-prod/ap-vlans/epg-vlan101` |
| EPG | prod | `uni/tn-prod/ap-vlans/epg-vlan102` |

## APIC faults (faultInst, context only)

| critical | major | minor | warning | info | cleared | total |
|---:|---:|---:|---:|---:|---:|---:|
| 11 | 44 | 30 | 750 | 0 | 7 | 842 |

## Artifacts

`report.html`, `log.html`, `output.xml`, `xunit.xml`, `drift-summary.{md,html,json}`, `live-snapshot.json`
