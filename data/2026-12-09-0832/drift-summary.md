# ACI drift report: 2026-12-09

## DRIFT DETECTED - tests 38/129 passed, 91 failed; 489 added, 91 removed

- APIC: https://sandboxapicdc.cisco.com
- Generated: 2026-12-09 08:33:16 AEDT (Australia/Melbourne)
- Baseline: `baseline/data/` (frozen 2026-10-22 10:47 AEDT (Australia/Melbourne) by `scripts/drift_report.sh`)
- Status: `drift`

## nac-test

- Tests: **129** total, **38** passed, **91** failed, 0 skipped (nac-test exit code 91)

| Suite | Test | Kind | Reason |
|---|---|---|---|
| Heroes | Verify Tenant Heroes | missing | Object uni/tn-Heroes not found on APIC |
| Heroes | Verify VRF Heroes/Heroes_Only | missing | Object uni/tn-Heroes/ctx-Heroes_Only not found on APIC |
| Heroes | Verify BD Heroes/Hero_Land | missing | Object uni/tn-Heroes/BD-Hero_Land not found on APIC |
| Heroes | Verify Subnet Heroes/Hero_Land/10.1.120.1/22 | missing | Object uni/tn-Heroes/BD-Hero_Land/subnet-[10.1.120.1/22] not found on APIC |
| Heroes | Verify Subnet Heroes/Hero_Land/192.168.120.1/22 | missing | Object uni/tn-Heroes/BD-Hero_Land/subnet-[192.168.120.1/22] not found on APIC |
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
| Tenant | 16 | 27 | 20 | 9 |
| VRF | 18 | 24 | 17 | 11 |
| BD | 23 | 155 | 150 | 18 |
| Subnet (BD) | 23 | 146 | 144 | 21 |
| AP | 16 | 20 | 13 | 9 |
| EPG | 33 | 155 | 145 | 23 |

Subnets are bridge-domain subnets only (EPG-level subnets are not in the baseline model).

## Added since baseline (489)

| Type | Tenant | DN |
|---|---|---|
| Tenant | KPMG-TENANT | `uni/tn-KPMG-TENANT` |
| Tenant | LAB-IAC-USEG | `uni/tn-LAB-IAC-USEG` |
| Tenant | LAB-IAC-VLANREUSE | `uni/tn-LAB-IAC-VLANREUSE` |
| Tenant | LAB-IAC-VMM | `uni/tn-LAB-IAC-VMM` |
| Tenant | MUNSUR-AVAYA-APP | `uni/tn-MUNSUR-AVAYA-APP` |
| Tenant | NAC_LAB_TENANT | `uni/tn-NAC_LAB_TENANT` |
| Tenant | PROD | `uni/tn-PROD` |
| Tenant | RAD-TN | `uni/tn-RAD-TN` |
| Tenant | SHRD | `uni/tn-SHRD` |
| Tenant | STAG | `uni/tn-STAG` |
| Tenant | Steve-NetCentric | `uni/tn-Steve-NetCentric` |
| Tenant | TF_LAB_SAMAN | `uni/tn-TF_LAB_SAMAN` |
| Tenant | Tenant_Account | `uni/tn-Tenant_Account` |
| Tenant | Ujwal_Tenants | `uni/tn-Ujwal_Tenants` |
| Tenant | hacki | `uni/tn-hacki` |
| Tenant | hocine | `uni/tn-hocine` |
| Tenant | hocine_Tenant | `uni/tn-hocine_Tenant` |
| Tenant | test | `uni/tn-test` |
| Tenant | test-b | `uni/tn-test-b` |
| Tenant | test_surya | `uni/tn-test_surya` |
| VRF | LAB-IAC-USEG | `uni/tn-LAB-IAC-USEG/ctx-VRF1` |
| VRF | LAB-IAC-VLANREUSE | `uni/tn-LAB-IAC-VLANREUSE/ctx-VRF1` |
| VRF | LAB-IAC-VMM | `uni/tn-LAB-IAC-VMM/ctx-VRF-VMM` |
| VRF | MUNSUR-AVAYA-APP | `uni/tn-MUNSUR-AVAYA-APP/ctx-MUNSUR-AVAYA-VRF` |
| VRF | NAC_LAB_TENANT | `uni/tn-NAC_LAB_TENANT/ctx-LAB_VRF` |
| VRF | PROD | `uni/tn-PROD/ctx-VRF_PROD` |
| VRF | RAD-TN | `uni/tn-RAD-TN/ctx-RAD-VRF1` |
| VRF | SHRD | `uni/tn-SHRD/ctx-VRF_SHRD` |
| VRF | STAG | `uni/tn-STAG/ctx-VRF_STAG` |
| VRF | Steve-NetCentric | `uni/tn-Steve-NetCentric/ctx-NC-VRF` |
| VRF | TEST | `uni/tn-TEST/ctx-VRF_TEST` |
| VRF | TF_LAB_SAMAN | `uni/tn-TF_LAB_SAMAN/ctx-VRF_PROD` |
| VRF | Tenant_Account | `uni/tn-Tenant_Account/ctx-TE_VRF_ACC` |
| VRF | hacki | `uni/tn-hacki/ctx-hacki-vrf` |
| VRF | hocine_Tenant | `uni/tn-hocine_Tenant/ctx-hocine_VRF` |
| VRF | mgmt | `uni/tn-mgmt/ctx-VRF_inb` |
| VRF | test | `uni/tn-test/ctx-VRF` |
| BD | KPMG-TENANT | `uni/tn-KPMG-TENANT/BD-Test_Bd` |
| BD | LAB-IAC-USEG | `uni/tn-LAB-IAC-USEG/BD-BD-10` |
| BD | LAB-IAC-VLANREUSE | `uni/tn-LAB-IAC-VLANREUSE/BD-BD-A` |
| BD | LAB-IAC-VLANREUSE | `uni/tn-LAB-IAC-VLANREUSE/BD-BD-B` |
| BD | LAB-IAC-VMM | `uni/tn-LAB-IAC-VMM/BD-BD-10.62.1.0_24` |
| BD | MUNSUR-AVAYA-APP | `uni/tn-MUNSUR-AVAYA-APP/BD-MUNSUR-AVAYA-BD-APP` |
| BD | MUNSUR-AVAYA-APP | `uni/tn-MUNSUR-AVAYA-APP/BD-MUNSUR-AVAYA-BD-MEDIA` |
| BD | NAC_LAB_TENANT | `uni/tn-NAC_LAB_TENANT/BD-vlan_1001_bd` |
| BD | NAC_LAB_TENANT | `uni/tn-NAC_LAB_TENANT/BD-vlan_1002_bd` |
| BD | NAC_LAB_TENANT | `uni/tn-NAC_LAB_TENANT/BD-vlan_1003_bd` |
| BD | PROD | `uni/tn-PROD/BD-BD-PROD-EW-FW` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN32` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN33` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN34` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN35` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN36` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN37` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN38` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN39` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN40` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN41` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN42` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN43` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN44` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN45` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN46` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN47` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN48` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN49` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN50` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN51` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN52` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN53` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN54` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN55` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN56` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN57` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN58` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN59` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN60` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN61` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN62` |
| BD | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN63` |
| BD | RAD-TN | `uni/tn-RAD-TN/BD-RadBD1` |
| BD | SHRD | `uni/tn-SHRD/BD-BD-SHRD-EW-FW` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN64` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN65` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN66` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN67` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN68` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN69` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN70` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN71` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN72` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN73` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN74` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN75` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN76` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN77` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN78` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN79` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN80` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN81` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN82` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN83` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN84` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN85` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN86` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN87` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN88` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN89` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN90` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN91` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN92` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN93` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN94` |
| BD | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN95` |
| BD | STAG | `uni/tn-STAG/BD-BD-STAG-EW-FW` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN100` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN101` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN102` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN103` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN104` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN105` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN106` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN107` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN108` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN109` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN110` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN111` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN112` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN113` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN114` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN115` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN116` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN117` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN118` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN119` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN120` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN121` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN122` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN123` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN124` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN125` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN126` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN127` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN96` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN97` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN98` |
| BD | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN99` |
| BD | Steve-NetCentric | `uni/tn-Steve-NetCentric/BD-VLAN10-BD` |
| BD | Steve-NetCentric | `uni/tn-Steve-NetCentric/BD-VLAN20-BD` |
| BD | Steve-NetCentric | `uni/tn-Steve-NetCentric/BD-VLAN30-BD` |
| BD | TEST | `uni/tn-TEST/BD-BD-TEST-EW-FW` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN128` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN129` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN130` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN131` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN132` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN133` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN134` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN135` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN136` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN137` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN138` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN139` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN140` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN141` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN142` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN143` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN144` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN145` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN146` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN147` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN148` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN149` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN150` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN151` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN152` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN153` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN154` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN155` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN156` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN157` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN158` |
| BD | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN159` |
| BD | TF_LAB_SAMAN | `uni/tn-TF_LAB_SAMAN/BD-BD_10` |
| BD | Tenant_Account | `uni/tn-Tenant_Account/BD-TE_ACC` |
| BD | hacki | `uni/tn-hacki/BD-hacki-bd` |
| BD | hocine_Tenant | `uni/tn-hocine_Tenant/BD-hocine_BD` |
| Subnet (BD) | LAB-IAC-USEG | `uni/tn-LAB-IAC-USEG/BD-BD-10/subnet-[10.10.10.1/24]` |
| Subnet (BD) | LAB-IAC-VLANREUSE | `uni/tn-LAB-IAC-VLANREUSE/BD-BD-A/subnet-[10.61.0.1/24]` |
| Subnet (BD) | LAB-IAC-VLANREUSE | `uni/tn-LAB-IAC-VLANREUSE/BD-BD-B/subnet-[10.62.0.1/24]` |
| Subnet (BD) | LAB-IAC-VMM | `uni/tn-LAB-IAC-VMM/BD-BD-10.62.1.0_24/subnet-[10.62.1.1/24]` |
| Subnet (BD) | MUNSUR-AVAYA-APP | `uni/tn-MUNSUR-AVAYA-APP/BD-MUNSUR-AVAYA-BD-APP/subnet-[10.20.10.1/24]` |
| Subnet (BD) | MUNSUR-AVAYA-APP | `uni/tn-MUNSUR-AVAYA-APP/BD-MUNSUR-AVAYA-BD-MEDIA/subnet-[10.20.20.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-BD-PROD-EW-FW/subnet-[10.0.3.1/29]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN32/subnet-[10.0.32.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN33/subnet-[10.0.33.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN34/subnet-[10.0.34.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN35/subnet-[10.0.35.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN36/subnet-[10.0.36.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN37/subnet-[10.0.37.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN38/subnet-[10.0.38.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN39/subnet-[10.0.39.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN40/subnet-[10.0.40.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN41/subnet-[10.0.41.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN42/subnet-[10.0.42.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN43/subnet-[10.0.43.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN44/subnet-[10.0.44.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN45/subnet-[10.0.45.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN46/subnet-[10.0.46.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN47/subnet-[10.0.47.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN48/subnet-[10.0.48.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN49/subnet-[10.0.49.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN50/subnet-[10.0.50.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN51/subnet-[10.0.51.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN52/subnet-[10.0.52.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN53/subnet-[10.0.53.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN54/subnet-[10.0.54.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN55/subnet-[10.0.55.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN56/subnet-[10.0.56.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN57/subnet-[10.0.57.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN58/subnet-[10.0.58.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN59/subnet-[10.0.59.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN60/subnet-[10.0.60.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN61/subnet-[10.0.61.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN62/subnet-[10.0.62.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-MIS-DR-BD-PROD-VLAN63/subnet-[10.0.63.1/24]` |
| Subnet (BD) | RAD-TN | `uni/tn-RAD-TN/BD-RadBD1/subnet-[10.10.10.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-BD-SHRD-EW-FW/subnet-[10.0.3.9/29]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN64/subnet-[10.0.64.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN65/subnet-[10.0.65.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN66/subnet-[10.0.66.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN67/subnet-[10.0.67.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN68/subnet-[10.0.68.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN69/subnet-[10.0.69.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN70/subnet-[10.0.70.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN71/subnet-[10.0.71.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN72/subnet-[10.0.72.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN73/subnet-[10.0.73.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN74/subnet-[10.0.74.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN75/subnet-[10.0.75.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN76/subnet-[10.0.76.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN77/subnet-[10.0.77.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN78/subnet-[10.0.78.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN79/subnet-[10.0.79.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN80/subnet-[10.0.80.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN81/subnet-[10.0.81.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN82/subnet-[10.0.82.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN83/subnet-[10.0.83.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN84/subnet-[10.0.84.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN85/subnet-[10.0.85.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN86/subnet-[10.0.86.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN87/subnet-[10.0.87.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN88/subnet-[10.0.88.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN89/subnet-[10.0.89.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN90/subnet-[10.0.90.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN91/subnet-[10.0.91.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN92/subnet-[10.0.92.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN93/subnet-[10.0.93.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN94/subnet-[10.0.94.1/24]` |
| Subnet (BD) | SHRD | `uni/tn-SHRD/BD-MIS-DR-BD-SHRD-VLAN95/subnet-[10.0.95.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-BD-STAG-EW-FW/subnet-[10.0.3.17/29]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN100/subnet-[10.0.100.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN101/subnet-[10.0.101.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN102/subnet-[10.0.102.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN103/subnet-[10.0.103.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN104/subnet-[10.0.104.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN105/subnet-[10.0.105.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN106/subnet-[10.0.106.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN107/subnet-[10.0.107.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN108/subnet-[10.0.108.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN109/subnet-[10.0.109.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN110/subnet-[10.0.110.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN111/subnet-[10.0.111.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN112/subnet-[10.0.112.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN113/subnet-[10.0.113.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN114/subnet-[10.0.114.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN115/subnet-[10.0.115.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN116/subnet-[10.0.116.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN117/subnet-[10.0.117.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN118/subnet-[10.0.118.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN119/subnet-[10.0.119.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN120/subnet-[10.0.120.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN121/subnet-[10.0.121.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN122/subnet-[10.0.122.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN123/subnet-[10.0.123.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN124/subnet-[10.0.124.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN125/subnet-[10.0.125.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN126/subnet-[10.0.126.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN127/subnet-[10.0.127.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN96/subnet-[10.0.96.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN97/subnet-[10.0.97.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN98/subnet-[10.0.98.1/24]` |
| Subnet (BD) | STAG | `uni/tn-STAG/BD-MIS-DR-BD-STAG-VLAN99/subnet-[10.0.99.1/24]` |
| Subnet (BD) | Steve-NetCentric | `uni/tn-Steve-NetCentric/BD-VLAN10-BD/subnet-[10.10.10.1/24]` |
| Subnet (BD) | Steve-NetCentric | `uni/tn-Steve-NetCentric/BD-VLAN20-BD/subnet-[10.10.20.1/24]` |
| Subnet (BD) | Steve-NetCentric | `uni/tn-Steve-NetCentric/BD-VLAN30-BD/subnet-[10.10.30.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-BD-TEST-EW-FW/subnet-[10.0.3.25/29]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN128/subnet-[10.0.128.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN129/subnet-[10.0.129.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN130/subnet-[10.0.130.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN131/subnet-[10.0.131.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN132/subnet-[10.0.132.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN133/subnet-[10.0.133.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN134/subnet-[10.0.134.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN135/subnet-[10.0.135.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN136/subnet-[10.0.136.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN137/subnet-[10.0.137.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN138/subnet-[10.0.138.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN139/subnet-[10.0.139.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN140/subnet-[10.0.140.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN141/subnet-[10.0.141.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN142/subnet-[10.0.142.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN143/subnet-[10.0.143.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN144/subnet-[10.0.144.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN145/subnet-[10.0.145.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN146/subnet-[10.0.146.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN147/subnet-[10.0.147.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN148/subnet-[10.0.148.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN149/subnet-[10.0.149.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN150/subnet-[10.0.150.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN151/subnet-[10.0.151.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN152/subnet-[10.0.152.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN153/subnet-[10.0.153.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN154/subnet-[10.0.154.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN155/subnet-[10.0.155.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN156/subnet-[10.0.156.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN157/subnet-[10.0.157.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN158/subnet-[10.0.158.1/24]` |
| Subnet (BD) | TEST | `uni/tn-TEST/BD-MIS-DR-BD-TEST-VLAN159/subnet-[10.0.159.1/24]` |
| Subnet (BD) | hacki | `uni/tn-hacki/BD-hacki-bd/subnet-[10.1.1.1/24]` |
| Subnet (BD) | hocine_Tenant | `uni/tn-hocine_Tenant/BD-hocine_BD/subnet-[192.168.1.1/24]` |
| AP | KPMG-TENANT | `uni/tn-KPMG-TENANT/ap-test_ap_prof` |
| AP | LAB-IAC-USEG | `uni/tn-LAB-IAC-USEG/ap-AP1` |
| AP | LAB-IAC-VLANREUSE | `uni/tn-LAB-IAC-VLANREUSE/ap-AP1` |
| AP | LAB-IAC-VMM | `uni/tn-LAB-IAC-VMM/ap-AP-VMM` |
| AP | MUNSUR-AVAYA-APP | `uni/tn-MUNSUR-AVAYA-APP/ap-MUNSUR-AVAYA-AP-CORE` |
| AP | PROD | `uni/tn-PROD/ap-DR-APP-PROD` |
| AP | RAD-TN | `uni/tn-RAD-TN/ap-RAD_App` |
| AP | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD` |
| AP | STAG | `uni/tn-STAG/ap-DR-APP-STAG` |
| AP | Steve-NetCentric | `uni/tn-Steve-NetCentric/ap-Network-Centric` |
| AP | TEST | `uni/tn-TEST/ap-DR-APP-TEST` |
| AP | hacki | `uni/tn-hacki/ap-hacki-ap` |
| AP | oneaciapp | `uni/tn-oneaciapp/ap-oneaciapp` |
| EPG | KPMG-TENANT | `uni/tn-KPMG-TENANT/ap-test_ap_prof/epg-Test_Epg` |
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
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN32` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN33` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN34` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN35` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN36` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN37` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN38` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN39` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN40` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN41` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN42` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN43` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN44` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN45` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN46` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN47` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN48` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN49` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN50` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN51` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN52` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN53` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN54` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN55` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN56` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN57` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN58` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN59` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN60` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN61` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN62` |
| EPG | PROD | `uni/tn-PROD/ap-DR-APP-PROD/epg-MIS-DR-EPG-PROD-VLAN63` |
| EPG | RAD-TN | `uni/tn-RAD-TN/ap-RAD_App/epg-Rad_EPG1` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN64` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN65` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN66` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN67` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN68` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN69` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN70` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN71` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN72` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN73` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN74` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN75` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN76` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN77` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN78` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN79` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN80` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN81` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN82` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN83` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN84` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN85` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN86` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN87` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN88` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN89` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN90` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN91` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN92` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN93` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN94` |
| EPG | SHRD | `uni/tn-SHRD/ap-DR-APP-SHRD/epg-MIS-DR-EPG-SHRD-VLAN95` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN100` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN101` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN102` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN103` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN104` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN105` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN106` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN107` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN108` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN109` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN110` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN111` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN112` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN113` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN114` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN115` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN116` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN117` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN118` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN119` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN120` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN121` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN122` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN123` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN124` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN125` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN126` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN127` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN96` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN97` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN98` |
| EPG | STAG | `uni/tn-STAG/ap-DR-APP-STAG/epg-MIS-DR-EPG-STAG-VLAN99` |
| EPG | Steve-NetCentric | `uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN10-EPG` |
| EPG | Steve-NetCentric | `uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN20-EPG` |
| EPG | Steve-NetCentric | `uni/tn-Steve-NetCentric/ap-Network-Centric/epg-VLAN30-EPG` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN128` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN129` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN130` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN131` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN132` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN133` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN134` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN135` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN136` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN137` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN138` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN139` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN140` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN141` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN142` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN143` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN144` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN145` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN146` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN147` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN148` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN149` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN150` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN151` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN152` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN153` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN154` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN155` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN156` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN157` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN158` |
| EPG | TEST | `uni/tn-TEST/ap-DR-APP-TEST/epg-MIS-DR-EPG-TEST-VLAN159` |
| EPG | common | `uni/tn-common/ap-default/epg-deep` |
| EPG | oneaciapp | `uni/tn-oneaciapp/ap-oneaciapp/epg-oneaciapp` |

## Removed since baseline (91)

| Type | Tenant | DN |
|---|---|---|
| Tenant | Heroes | `uni/tn-Heroes` |
| Tenant | MUHC | `uni/tn-MUHC` |
| Tenant | OS1 | `uni/tn-OS1` |
| Tenant | ROR | `uni/tn-ROR` |
| Tenant | TEST-ABC1 | `uni/tn-TEST-ABC1` |
| Tenant | TN-DEDUP-LAB | `uni/tn-TN-DEDUP-LAB` |
| Tenant | Test-Tenant | `uni/tn-Test-Tenant` |
| Tenant | UT | `uni/tn-UT` |
| Tenant | tn-MGK | `uni/tn-tn-MGK` |
| VRF | Heroes | `uni/tn-Heroes/ctx-Heroes_Only` |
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
| BD | Heroes | `uni/tn-Heroes/BD-Hero_Land` |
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
| Subnet (BD) | Heroes | `uni/tn-Heroes/BD-Hero_Land/subnet-[10.1.120.1/22]` |
| Subnet (BD) | Heroes | `uni/tn-Heroes/BD-Hero_Land/subnet-[192.168.120.1/22]` |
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
| 11 | 8 | 108 | 567 | 0 | 11 | 705 |

## Artifacts

`report.html`, `log.html`, `output.xml`, `xunit.xml`, `drift-summary.{md,html,json}`, `live-snapshot.json`
