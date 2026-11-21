# ACI drift report: 2026-11-22

## DRIFT DETECTED - tests 56/129 passed, 73 failed; 84 added, 73 removed

- APIC: https://sandboxapicdc.cisco.com
- Generated: 2026-11-22 09:25:06 AEDT (Australia/Melbourne)
- Baseline: `baseline/data/` (frozen 2026-10-22 10:47 AEDT (Australia/Melbourne) by `scripts/drift_report.sh`)
- Status: `drift`

## nac-test

- Tests: **129** total, **56** passed, **73** failed, 0 skipped (nac-test exit code 73)

| Suite | Test | Kind | Reason |
|---|---|---|---|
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
| Prod | Verify Tenant prod | missing | Object uni/tn-prod not found on APIC |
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
| Tenant | 16 | 21 | 14 | 9 |
| VRF | 18 | 21 | 12 | 9 |
| BD | 23 | 19 | 11 | 15 |
| Subnet (BD) | 23 | 19 | 11 | 15 |
| AP | 16 | 23 | 14 | 7 |
| EPG | 33 | 37 | 22 | 18 |

Subnets are bridge-domain subnets only (EPG-level subnets are not in the baseline model).

## Added since baseline (84)

| Type | Tenant | DN |
|---|---|---|
| Tenant | CCC-IT | `uni/tn-CCC-IT` |
| Tenant | CORDELLISSIMO_NETLAB_Tenant | `uni/tn-CORDELLISSIMO_NETLAB_Tenant` |
| Tenant | Common | `uni/tn-Common` |
| Tenant | DEV | `uni/tn-DEV` |
| Tenant | Demo1 | `uni/tn-Demo1` |
| Tenant | JaimeTenant | `uni/tn-JaimeTenant` |
| Tenant | LAB-ACI | `uni/tn-LAB-ACI` |
| Tenant | My-Lab-1 | `uni/tn-My-Lab-1` |
| Tenant | NKN-IT | `uni/tn-NKN-IT` |
| Tenant | PROD | `uni/tn-PROD` |
| Tenant | TN_TESTE | `uni/tn-TN_TESTE` |
| Tenant | ULISE | `uni/tn-ULISE` |
| Tenant | hocine_VRF | `uni/tn-hocine_VRF` |
| Tenant | python3--303 | `uni/tn-python3--303` |
| VRF | CCC-IT | `uni/tn-CCC-IT/ctx-VRF-BMS` |
| VRF | Common | `uni/tn-Common/ctx-Default-1` |
| VRF | DEV | `uni/tn-DEV/ctx-Dev` |
| VRF | JaimeTenant | `uni/tn-JaimeTenant/ctx-Task_122_VRF` |
| VRF | LAB-ACI | `uni/tn-LAB-ACI/ctx-LAB-ACI-vrf2` |
| VRF | LAB-ACI | `uni/tn-LAB-ACI/ctx-LAB-vrf1` |
| VRF | My-Lab-1 | `uni/tn-My-Lab-1/ctx-VRF-1` |
| VRF | NKN-IT | `uni/tn-NKN-IT/ctx-VRF-IT` |
| VRF | PROD | `uni/tn-PROD/ctx-PROD-VRF` |
| VRF | ROR | `uni/tn-ROR/ctx-VRF_OUT` |
| VRF | ULISE | `uni/tn-ULISE/ctx-vrf1` |
| VRF | python3--303 | `uni/tn-python3--303/ctx-python3--303` |
| BD | CCC-IT | `uni/tn-CCC-IT/BD-BD_BMS` |
| BD | JaimeTenant | `uni/tn-JaimeTenant/BD-Task_122_BD` |
| BD | LAB-ACI | `uni/tn-LAB-ACI/BD-LAB-BD1` |
| BD | LAB-ACI | `uni/tn-LAB-ACI/BD-LAB-BD2` |
| BD | LAB-ACI | `uni/tn-LAB-ACI/BD-Lab-Web-BD` |
| BD | My-Lab-1 | `uni/tn-My-Lab-1/BD-VRF-1` |
| BD | NKN-IT | `uni/tn-NKN-IT/BD-BD_IT` |
| BD | PROD | `uni/tn-PROD/BD-BD-DB` |
| BD | PROD | `uni/tn-PROD/BD-BD-WEB` |
| BD | ROR | `uni/tn-ROR/BD-BG_OUT` |
| BD | common | `uni/tn-common/BD-BD_TESTE` |
| Subnet (BD) | CCC-IT | `uni/tn-CCC-IT/BD-BD_BMS/subnet-[10.10.9.1/24]` |
| Subnet (BD) | JaimeTenant | `uni/tn-JaimeTenant/BD-Task_122_BD/subnet-[10.12.3.1/24]` |
| Subnet (BD) | LAB-ACI | `uni/tn-LAB-ACI/BD-LAB-BD1/subnet-[10.23.11.1/24]` |
| Subnet (BD) | LAB-ACI | `uni/tn-LAB-ACI/BD-LAB-BD1/subnet-[10.27.11.1/24]` |
| Subnet (BD) | LAB-ACI | `uni/tn-LAB-ACI/BD-Lab-Web-BD/subnet-[192.168.233.1/24]` |
| Subnet (BD) | My-Lab-1 | `uni/tn-My-Lab-1/BD-VRF-1/subnet-[192.168.10.1/24]` |
| Subnet (BD) | NKN-IT | `uni/tn-NKN-IT/BD-BD_IT/subnet-[10.10.10.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-BD-DB/subnet-[10.20.20.1/24]` |
| Subnet (BD) | PROD | `uni/tn-PROD/BD-BD-WEB/subnet-[10.10.10.1/24]` |
| Subnet (BD) | ROR | `uni/tn-ROR/BD-BG_OUT/subnet-[10.10.212.100/24]` |
| Subnet (BD) | common | `uni/tn-common/BD-BD_TESTE/subnet-[10.0.1.1/24]` |
| AP | CCC-IT | `uni/tn-CCC-IT/ap-AP_BMS` |
| AP | DEV | `uni/tn-DEV/ap-Dev-AP` |
| AP | Demo1 | `uni/tn-Demo1/ap-app-demo1` |
| AP | JaimeTenant | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE` |
| AP | JaimeTenant | `uni/tn-JaimeTenant/ap-TELEMETRY` |
| AP | JaimeTenant | `uni/tn-JaimeTenant/ap-WEBSITE` |
| AP | LAB-ACI | `uni/tn-LAB-ACI/ap-ACI-BD1` |
| AP | LAB-ACI | `uni/tn-LAB-ACI/ap-LAB-AP02` |
| AP | My-Lab-1 | `uni/tn-My-Lab-1/ap-App` |
| AP | NKN-IT | `uni/tn-NKN-IT/ap-AP_IT` |
| AP | PROD | `uni/tn-PROD/ap-APP-PROFILE` |
| AP | TN_TESTE | `uni/tn-TN_TESTE/ap-APP_TESTE` |
| AP | common | `uni/tn-common/ap-kyletesting` |
| AP | common | `uni/tn-common/ap-testingnew` |
| EPG | CCC-IT | `uni/tn-CCC-IT/ap-AP_BMS/epg-EPG_APP_BMS` |
| EPG | JaimeTenant | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-Associate` |
| EPG | JaimeTenant | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-Expert` |
| EPG | JaimeTenant | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-Professional` |
| EPG | JaimeTenant | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-Specialist` |
| EPG | JaimeTenant | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-USER_epg` |
| EPG | JaimeTenant | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-app_epg` |
| EPG | JaimeTenant | `uni/tn-JaimeTenant/ap-DEVNETAPPPROFILE/epg-web_epg` |
| EPG | LAB-ACI | `uni/tn-LAB-ACI/ap-ACI-BD1/epg-ACI-EPG1` |
| EPG | LAB-ACI | `uni/tn-LAB-ACI/ap-ACI-BD1/epg-LAB-EPG2` |
| EPG | LAB-ACI | `uni/tn-LAB-ACI/ap-LAB-AP02/epg-LAB-EPG3` |
| EPG | LAB-ACI | `uni/tn-LAB-ACI/ap-LAB-AP02/epg-LAB-EPG4` |
| EPG | My-Lab-1 | `uni/tn-My-Lab-1/ap-App/epg-DB-EPG` |
| EPG | My-Lab-1 | `uni/tn-My-Lab-1/ap-App/epg-Web-EPG` |
| EPG | NKN-IT | `uni/tn-NKN-IT/ap-AP_IT/epg-EPG_APP` |
| EPG | NKN-IT | `uni/tn-NKN-IT/ap-AP_IT/epg-EPG_DB` |
| EPG | NKN-IT | `uni/tn-NKN-IT/ap-AP_IT/epg-EPG_WEB` |
| EPG | PROD | `uni/tn-PROD/ap-APP-PROFILE/epg-DB-EPG` |
| EPG | PROD | `uni/tn-PROD/ap-APP-PROFILE/epg-WEB-EPG` |
| EPG | ROR | `uni/tn-ROR/ap-ROR_WEB_AP/epg-VLAN_10` |
| EPG | TN_TESTE | `uni/tn-TN_TESTE/ap-APP_TESTE/epg-EPG_TESTE` |
| EPG | infra | `uni/tn-infra/ap-access/epg-VLAN605_EPG` |

## Removed since baseline (73)

| Type | Tenant | DN |
|---|---|---|
| Tenant | MUHC | `uni/tn-MUHC` |
| Tenant | OS1 | `uni/tn-OS1` |
| Tenant | TEST | `uni/tn-TEST` |
| Tenant | TEST-ABC1 | `uni/tn-TEST-ABC1` |
| Tenant | TN-DEDUP-LAB | `uni/tn-TN-DEDUP-LAB` |
| Tenant | Test-Tenant | `uni/tn-Test-Tenant` |
| Tenant | UT | `uni/tn-UT` |
| Tenant | prod | `uni/tn-prod` |
| Tenant | tn-MGK | `uni/tn-tn-MGK` |
| VRF | OS1 | `uni/tn-OS1/ctx-OS1` |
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
| AP | MUHC | `uni/tn-MUHC/ap-LEGACY_APR` |
| AP | OS1 | `uni/tn-OS1/ap-APP-Prod` |
| AP | TEST | `uni/tn-TEST/ap-TEST_AAEP` |
| AP | TN-DEDUP-LAB | `uni/tn-TN-DEDUP-LAB/ap-AP-LAB` |
| AP | Test-Tenant | `uni/tn-Test-Tenant/ap-Test-APP-Profile-01` |
| AP | UT | `uni/tn-UT/ap-UAP` |
| AP | prod | `uni/tn-prod/ap-vlans` |
| EPG | MUHC | `uni/tn-MUHC/ap-LEGACY_APR/epg-VLAN_2701_EPG` |
| EPG | MUHC | `uni/tn-MUHC/ap-LEGACY_APR/epg-VLAN_2780_EPG` |
| EPG | OS1 | `uni/tn-OS1/ap-APP-Prod/epg-APP-WEB` |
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
| 59 | 3 | 15 | 590 | 0 | 24 | 691 |

## Artifacts

`report.html`, `log.html`, `output.xml`, `xunit.xml`, `drift-summary.{md,html,json}`, `live-snapshot.json`
