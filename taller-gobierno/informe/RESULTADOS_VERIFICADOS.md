# RESULTADOS VERIFICADOS — Taller MITRE ATT&CK (Sector Gobierno)

## Metadatos de verificación
- Fecha de verificación: 2026-12-11
- Entorno: Windows + Docker Desktop (Linux containers)
- ATT&CK Navigator: v5.3.2 (repo oficial `mitre-attack/attack-navigator`, commit `a7496a7a`)
- Datos: MITRE ATT&CK Enterprise **v20.1** (`enterprise-attack-20.1.json`, repo `mitre-attack/attack-stix-data`)
- URL local verificada: `http://localhost:8081/` (contenedor `attack-navigator-v20`, imagen `attack-navigator-local:v20`)
- Organización ficticia: Agencia Municipal de Servicios Ciudadanos (AMSC), Ecuador
- Grupos: APT28 (G0007), APT29 (G0016), Turla (G0010)
- Software seleccionado: CHOPSTICK (S0023), SUNBURST (S0559)

## Fuente de verdad (cómo se extrajo)
- Bundle local: `nav-app/src/assets/enterprise-attack-v20.1.json`
- Reglas de extracción: objetos STIX no revocados (`revoked` != true) y no deprecados (`x_mitre_deprecated` != true).
- Técnicas por grupo: relaciones `relationship_type="uses"` donde `source_ref` = STIX ID del grupo y `target_ref` = `attack-pattern`.
- Coincidencia: 1 punto por grupo que tenga relación `uses` hacia la técnica (máximo 3).
- Evidencia cruda extraída: `taller-gobierno/fuentes/evidencia_stix_extraida.txt`.

## 1) Verificación de Navigator (local)
- `docker ps` mostró `attack-navigator-v20` Up en `0.0.0.0:8081->80/tcp`.
- `curl http://localhost:8081/` → HTTP 200.
- `curl http://localhost:8081/assets/config.json` → configuración local (sin `collection_index_url`, `versions.enabled=true`, dominio enterprise apuntando a `assets/enterprise-attack-v20.1.json`).
- `curl -I http://localhost:8081/assets/enterprise-attack-v20.1.json` → HTTP 200, `Content-Length: 55277605`.
- Captura real (automatizada, headless Chrome) de la instancia local: `taller-gobierno/capturas/01_nav_home_localhost8081.png`.

## 2) Descripciones oficiales de grupos (STIX v20.1)

### APT28 (G0007)
- STIX: `intrusion-set--bef4c620-0787-42a8-a96d-b7eb6e85917c` (modified 2026-07-31T20:48:44.067Z)
- Descripción oficial (STIX): “APT28 is a threat group that has been attributed to Russia's General Staff Main Intelligence Directorate (GRU) 85th Main Special Service Center (GTsSS) military unit 26165… This group has been active since at least 2004…” (ver evidencia STIX). Incluye referencia a compromiso de campaña/organizaciones políticas (DNC, etc.) y a operaciones contra WADA, USADA, una instalación nuclear de EE.UU., OPCW, Spiez Swiss Chemicals Laboratory y otras organizaciones (citación US District Court Indictment GRU Oct 2018).
- Referencias (STIX, relación con sector gubernamental/objetivos públicos):
  - US District Court Indictment GRU Oct 2018 — https://www.justice.gov/opa/page/file/1098481/download
  - Sofacy DealersChoice (Palo Alto, 2018) — “Sofacy Uses DealersChoice to Target European Government Agency” — https://researchcenter.paloaltonetworks.com/2018/03/unit42-sofacy-uses-dealerschoice-target-european-government-agency/
  - Symantec APT28 Oct 2018 — “APT28: New Espionage Operations Target Military and Government Organizations” — https://www.symantec.com/blogs/election-security/apt28-espionage-military-government
  - DOJ GRU Indictment Jul 2018 — https://cdn.cnn.com/cnn/2018/images/07/13/gru.indictment.pdf
  - Cybersecurity Advisory GRU Brute Force Campaign July 2021 — https://media.defense.gov/2021/Jul/01/2002753896/-1/-1/1/CSA_GRU_GLOBAL_BRUTE_FORCE_CAMPAIGN_UOO158036-21.PDF

### APT29 (G0016)
- STIX: `intrusion-set--899ce53f-13a0-479b-a0e4-67d46e241542` (modified 2026-07-31T18:48:06.517Z)
- Descripción oficial (STIX): “APT29 is threat group that has been attributed to Russia's Foreign Intelligence Service (SVR)… They have operated since at least 2008, often targeting government networks in Europe and NATO member countries, research institutes, and think tanks. APT29 reportedly compromised the Democratic National Committee starting in the summer of 2015…”
- Referencias (STIX, relación con sector gubernamental/objetivos públicos):
  - UK Gov Malign RIS Activity April 2021 — https://www.gov.uk/government/news/russia-uk-and-us-expose-global-campaigns-of-malign-activity-by-russian-intelligence-services
  - UK Gov UK Exposes Russia SolarWinds April 2021 — https://www.gov.uk/government/news/russia-uk-exposes-russian-involvement-in-solarwinds-cyber-compromise
  - NSA/FBI/DHS Joint Advisory SVR SolarWinds April 2021 — https://media.defense.gov/2021/Apr/15/2002621240/-1/-1/0/CSA_SVR_TARGETS_US_ALLIES_UOO13234021.PDF/CSA_SVR_TARGETS_US_ALLIES_UOO13234021.PDF
  - NCSC Advisory APT29 targets COVID-19 vaccine development (2020) — https://www.ncsc.gov.uk/files/Advisory-APT29-targets-COVID-19-vaccine-development-V1-1.pdf
  - Microsoft (Dec 2018) análisis sobre ataque a think tanks, non-profits y sector público — https://www.microsoft.com/security/blog/2018/12/03/analysis-of-cyberattack-on-u-s-think-tanks-non-profits-public-sector-by-unidentified-attackers/

### Turla (G0010)
- STIX: `intrusion-set--7a19ecb1-3c65-4de3-a230-993516aed6a6` (modified 2026-07-31T18:48:02.956Z)
- Descripción oficial (STIX): “Turla is a cyber espionage threat group that has been attributed to Russia's Federal Security Service (FSB). They have compromised victims in over 50 countries since at least 2004, spanning a range of industries including government, embassies, military, education, research and pharmaceutical companies…”
- Referencias (STIX, relación con sector gubernamental/objetivos públicos):
  - Accenture (Oct 2020) “Turla uses HyperStack, Carbon, and Kazuar to compromise government entity” — https://web.archive.org/web/20201101015247/https://www.accenture.com/us-en/blogs/cyber-defense/turla-belugasturgeon-compromises-government-entity
  - ESET Turla Mosquito Jan 2018 — https://www.welivesecurity.com/wp-content/uploads/2018/01/ESET_Turla_Mosquito.pdf
  - Symantec Waterbug Jun 2019 — “Waterbug: Espionage Group Rolls Out Brand-New Toolset in Attacks Against Governments” — https://www.symantec.com/blogs/threat-intelligence/waterbug-espionage-governments
  - CISA/FBI/NSA AA23-129A Snake Malware (May 2023) — https://www.cisa.gov/sites/default/files/2023-05/aa23-129a_snake_malware_2.pdf

## 3) Software seleccionado (STIX v20.1)

### CHOPSTICK (S0023) — malware
- STIX: `malware--ccd61dfc-b03f-4689-8c18-7c97eab08472` (modified 2024-11-17T14:43:38.592Z)
- Descripción oficial (STIX): “CHOPSTICK is a malware family of modular backdoors used by APT28. It has been used since at least 2012 and is usually dropped on victims as second-stage malware, though it has been used as first-stage malware in several cases. It has both Windows and Linux variants…” (también se rastrea separado de X-Agent for Android).
- Uso por grupo (relación `uses` verificada): G0007 APT28 uses S0023 CHOPSTICK. Referencias de la relación: FireEye APT28, Kaspersky Sofacy, Securelist Sofacy Feb 2018, Secureworks IRON TWILIGHT Active Measures March 2017.
- Referencias (STIX): ESET Sednit Part 2 (http://www.welivesecurity.com/wp-content/uploads/2016/10/eset-sednit-part-2.pdf), FireEye APT28 (https://web.archive.org/web/20151022204649/https://www.fireeye.com/content/dam/fireeye-www/global/en/current-threats/pdfs/rpt-apt28.pdf), DOJ GRU Indictment Jul 2018 (https://cdn.cnn.com/cnn/2018/images/07/13/gru.indictment.pdf), Symantec APT28 Oct 2018 (https://www.symantec.com/blogs/election-security/apt28-espionage-military-government).

### SUNBURST (S0559) — malware
- STIX: `malware--a8839c95-029f-44cf-8f3d-a3cf2039e927` (modified 2023-12-26T19:44:49.643Z)
- Descripción oficial (STIX): “SUNBURST is a trojanized DLL designed to fit within the SolarWinds Orion software update framework. It was used by APT29 since at least February 2020.”
- Uso por grupo (relación `uses` verificada): G0016 APT29 uses S0559 SUNBURST. Referencias de la relación: FireEye SUNBURST Backdoor December 2020, MSTIC NOBELIUM May 2021, Secureworks IRON RITUAL Profile.
- Referencias (STIX): FireEye SUNBURST Backdoor (https://www.fireeye.com/blog/threat-research/2020/12/evasive-attacker-leverages-solarwinds-supply-chain-compromises-with-sunburst-backdoor.html), Microsoft Deep Dive Solorigate (https://www.microsoft.com/security/blog/2021/01/20/deep-dive-into-the-solorigate-second-stage-activation-from-sunburst-to-teardrop-and-raindrop/), SolarWinds Sunburst Update (https://orangematter.solarwinds.com/2021/01/11/new-findings-from-our-investigation-of-sunburst/).

## 4) Resultados cuantitativos (verificados)

- APT28 (G0007): 93 técnicas/subtécnicas (relaciones `uses`).
- APT29 (G0016): 66 técnicas/subtécnicas.
- Turla (G0010): 68 técnicas/subtécnicas.
- Unión (técnicas únicas): 170.
- Distribución por puntaje (1 punto por grupo): score 1 = 122, score 2 = 39, score 3 = 9.

## 5) Nueve técnicas con puntaje 3 (coinciden los 3 grupos)

| Técnica | Nombre | Táctica(s) (phase_name STIX v20.1) | Score |
|---|---|---|---:|
| T1005 | Data from Local System | collection | 3 |
| T1036.005 | Match Legitimate Resource Name or Location | stealth | 3 |
| T1059.001 | PowerShell | execution | 3 |
| T1068 | Exploitation for Privilege Escalation | privilege-escalation | 3 |
| T1105 | Ingress Tool Transfer | command-and-control | 3 |
| T1204.001 | Malicious Link | execution | 3 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 3 |
| T1583.006 | Web Services | resource-development | 3 |
| T1588.002 | Tool | resource-development | 3 |

Nota: existe empate en 9 técnicas con score máximo (3). No se inventó un "top 5" distinto; se reporta el empate completo.

## 6) Cinco técnicas seleccionadas (para análisis/tácticas) y sus tácticas

Selección determinística dentro del empate (primeras 5 por ID): T1005, T1036.005, T1059.001, T1068, T1105.

| Técnica | Táctica (STIX v20.1) |
|---|---|
| T1005 Data from Local System | collection |
| T1036.005 Match Legitimate Resource Name or Location | stealth |
| T1059.001 PowerShell | execution |
| T1068 Exploitation for Privilege Escalation | privilege-escalation |
| T1105 Ingress Tool Transfer | command-and-control |

## 7) Ejemplos reales de procedimientos documentados (STIX relationship description)

### T1005 Data from Local System
- APT28 (G0007): “APT28 has retrieved internal documents from machines inside victim environments, including by using Forfiles to stage documents before exfiltration.” Refs: Guarnieri (2015) https://netzpolitik.org/2015/digital-attack-on-german-parliament-investigative-report-on-the-hack-of-the-left-party-infrastructure-in-bundestag/ ; TrendMicro Pawn Storm 2019 https://documents.trendmicro.com/assets/white_papers/wp-pawn-storm-in-2019.pdf ; DOJ GRU Indictment Jul 2018 https://cdn.cnn.com/cnn/2018/images/07/13/gru.indictment.pdf ; NSA/CISA/FBI/NCSC (2021) https://media.defense.gov/2021/Jul/01/2002753896/-1/-1/1/CSA_GRU_GLOBAL_BRUTE_FORCE_CAMPAIGN_UOO158036-21.PDF
- APT29 (G0016): “APT29 has stolen data from compromised hosts.” Ref: Mandiant (2022) https://www.mandiant.com/resources/blog/unc3524-eye-spy-email
- Turla (G0010): “Turla RPC backdoors can upload files from victim machines.” Ref: ESET (2019) https://www.welivesecurity.com/2019/05/29/turla-powershell-usage/

### T1036.005 Match Legitimate Resource Name or Location
- APT28: “APT28 has changed extensions on files containing exfiltrated data to make them appear benign, and renamed a web shell instance to appear as a legitimate OWA page.” Ref: NSA/CISA/FBI/NCSC (2021) https://media.defense.gov/2021/Jul/01/2002753896/-1/-1/1/CSA_GRU_GLOBAL_BRUTE_FORCE_CAMPAIGN_UOO158036-21.PDF
- APT29: “APT29 has renamed malicious DLLs with legitimate names to appear benign; they have also created an Azure AD certificate with a Common Name that matched the display name of the compromised service principal.” Refs: Mandiant (2022) https://www.mandiant.com/resources/blog/apt29-continues-targeting-microsoft ; SentinelOne (2021) https://labs.sentinelone.com/noblebaron-new-poisoned-installers-could-be-used-in-supply-chain-attacks/
- Turla: “Turla has named components of LunarWeb to mimic Zabbix agent logs.” Ref: ESET (2024) https://www.welivesecurity.com/en/eset-research/moon-backdoors-lunar-landing-diplomatic-missions/

### T1059.001 PowerShell
- APT28: “APT28 downloads and executes PowerShell scripts and performs PowerShell commands.” Refs: Palo Alto (2018) https://researchcenter.paloaltonetworks.com/2018/06/unit42-sofacy-groups-parallel-attacks/ ; TrendMicro (2020) https://www.trendmicro.com/en_us/research/20/l/pawn-storm-lack-of-sophistication-as-a-strategy.html ; NSA/CISA/FBI/NCSC (2021) https://media.defense.gov/2021/Jul/01/2002753896/-1/-1/1/CSA_GRU_GLOBAL_BRUTE_FORCE_CAMPAIGN_UOO158036-21.PDF
- APT29: “APT29 has used encoded PowerShell scripts uploaded to CozyCar installations to download and install SeaDuke.” Refs: Symantec (2015) https://web.archive.org/web/20150717011546/http://www.symantec.com/connect/blogs/forkmeiamfamous-seaduke-latest-weapon-duke-armory ; Mandiant No Easy Breach https://www.slideshare.net/slideshow/no-easy-breach-derby-con-2016/66447908 ; ESET T3 2021 https://www.welivesecurity.com/wp-content/uploads/2022/02/eset_threat_report_t32021.pdf ; Secureworks IRON HEMLOCK http://www.secureworks.com/research/threat-profiles/iron-hemlock
- Turla: “Turla has used PowerShell to execute commands/scripts, in some cases via a custom executable or code from Empire's PSInject… also used PowerShell scripts to load and execute malware in memory.” Refs: ESET Mosquito May 2018 https://www.welivesecurity.com/2018/05/22/turla-mosquito-shift-towards-generic-tools/ ; ESET PowerShell May 2019 https://www.welivesecurity.com/2019/05/29/turla-powershell-usage/ ; Symantec Waterbug Jun 2019 https://www.symantec.com/blogs/threat-intelligence/waterbug-espionage-governments

### T1068 Exploitation for Privilege Escalation
- APT28: “APT28 has exploited CVE-2014-4076, CVE-2015-2387, CVE-2015-1701, CVE-2017-0263, and CVE-2022-38028 to escalate privileges.” Refs: Bitdefender (2015) https://download.bitdefender.com/resources/media/materials/white-papers/en/Bitdefender_In-depth_analysis_of_APT28%E2%80%93The_Political_Cyber-Espionage.pdf ; Microsoft SIR Vol 19 http://download.microsoft.com/download/4/4/C/44CDEF0E-7924-4787-A56A-16261691ACE3/Microsoft_Security_Intelligence_Report_Volume_19_English.pdf ; Securelist (2018) https://securelist.com/a-slice-of-2017-sofacy-activity/83930/ ; Volexity (2024) https://www.volexity.com/blog/2024/11/22/the-nearest-neighbor-attack-how-a-russian-apt-weaponized-nearby-wi-fi-networks-for-covert-access/
- APT29: “APT29 has exploited CVE-2021-36934 to escalate privileges on a compromised host.” Ref: ESET T3 2021 https://www.welivesecurity.com/wp-content/uploads/2022/02/eset_threat_report_t32021.pdf
- Turla: “Turla has exploited vulnerabilities in the VBoxDrv.sys driver to obtain kernel mode privileges.” Ref: Unit42 (2020) https://unit42.paloaltonetworks.com/acidbox-rare-malware/

### T1105 Ingress Tool Transfer
- APT28: “APT28 has downloaded additional files, including by using a first-stage downloader to contact the C2 server to obtain the second-stage implant.” Refs: Accenture (2018) https://www.accenture.com/t20181129T203820Z__w__/us-en/_acnmedia/PDF-90/Accenture-snakemackerel-delivers-zekapab-malware.pdf#zoom=50 ; Bitdefender (2015) https://download.bitdefender.com/resources/media/materials/white-papers/en/Bitdefender_In-depth_analysis_of_APT28%E2%80%93The_Political_Cyber-Espionage.pdf ; TrendMicro (2020) https://www.trendmicro.com/en_us/research/20/l/pawn-storm-lack-of-sophistication-as-a-strategy.html ; NSA/CISA/FBI/NCSC (2021) https://media.defense.gov/2021/Jul/01/2002753896/-1/-1/1/CSA_GRU_GLOBAL_BRUTE_FORCE_CAMPAIGN_UOO158036-21.PDF ; Unit 42 Playbook (2017) https://web.archive.org/web/20230702043312/https://pan-unit42.github.io/playbook_viewer/
- APT29: “APT29 has downloaded additional tools and malware onto compromised networks.” Refs: Mandiant No Easy Breach https://www.slideshare.net/slideshow/no-easy-breach-derby-con-2016/66447908 ; PWC (2020) https://www.pwc.co.uk/issues/cyber-security-services/insights/cleaning-up-after-wellmess.html ; F-Secure (2015) https://www.f-secure.com/documents/996508/1030745/dukes_whitepaper.pdf ; Mandiant (2022) https://www.mandiant.com/resources/blog/unc3524-eye-spy-email
- Turla: “Turla has used shellcode to download Meterpreter after compromising a victim.” Ref: ESET Mosquito May 2018 https://www.welivesecurity.com/2018/05/22/turla-mosquito-shift-towards-generic-tools/

### T1204.001 Malicious Link
- APT28: “APT28 has tricked unwitting recipients into clicking on malicious hyperlinks within emails crafted to resemble trustworthy senders.” Refs: US DOJ Indictment (2018) https://www.justice.gov/opa/page/file/1098481/download ; Secureworks (2017) https://www.secureworks.com/research/iron-twilight-supports-active-measures
- APT29: “APT29 has used various forms of spearphishing attempting to get a user to click on a malicious link.” Refs: MSTIC (2021) https://www.microsoft.com/security/blog/2021/05/27/new-sophisticated-email-based-attack-from-nobelium/ ; Secureworks (2021) https://www.secureworks.com/blog/usaid-themed-phishing-campaign-leverages-us-elections-lure
- Turla: “Turla has used spearphishing via a link to get users to download and run their malware.” Ref: ESET (2018) https://www.welivesecurity.com/wp-content/uploads/2018/01/ESET_Turla_Mosquito.pdf

### T1547.001 Registry Run Keys / Startup Folder
- APT28: “APT28 has deployed malware that has copied itself to the startup directory for persistence.” Ref: TrendMicro (2020) https://www.trendmicro.com/en_us/research/20/l/pawn-storm-lack-of-sophistication-as-a-strategy.html
- APT29: “APT29 added Registry Run keys to establish persistence.” Ref: Mandiant No Easy Breach https://www.slideshare.net/slideshow/no-easy-breach-derby-con-2016/66447908
- Turla: “A Turla Javascript backdoor added a local_update_check value under the Registry key HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run to establish persistence. Additionally, a Turla custom executable containing Metasploit shellcode is saved to the Startup folder to gain persistence.” Refs: ESET Mosquito Jan 2018 https://www.welivesecurity.com/wp-content/uploads/2018/01/ESET_Turla_Mosquito.pdf ; ESET Mosquito May 2018 https://www.welivesecurity.com/2018/05/22/turla-mosquito-shift-towards-generic-tools/ ; ESET Lunar (2024) https://www.welivesecurity.com/en/eset-research/moon-backdoors-lunar-landing-diplomatic-missions/

### T1583.006 Web Services
- APT28: “APT28 has used newly-created Blogspot pages for credential harvesting operations.” Ref: Google TAG (2022) https://blog.google/threat-analysis-group/update-threat-landscape-ukraine
- APT29: “APT29 has registered algorithmically generated Twitter handles that are used for C2 by malware, such as HAMMERTOSS. APT29 has also used legitimate web services such as Dropbox and Constant Contact in their operations.” Refs: FireEye APT29 https://services.google.com/fh/files/misc/rpt-apt29-hammertoss-stealthy-tactics-define-en.pdf ; MSTIC (2021) https://www.microsoft.com/security/blog/2021/05/27/new-sophisticated-email-based-attack-from-nobelium/
- Turla: “Turla has created web accounts including Dropbox and GitHub for C2 and document exfiltration.” Ref: ESET Crutch (2020) https://www.welivesecurity.com/2020/12/02/turla-crutch-keeping-back-door-open/

### T1588.002 Tool
- APT28: “APT28 has obtained and used open-source tools like Koadic, Mimikatz, and Responder.” Refs: Palo Alto (2018) https://researchcenter.paloaltonetworks.com/2018/06/unit42-sofacy-groups-parallel-attacks/ ; Securelist (2018) https://securelist.com/a-slice-of-2017-sofacy-activity/83930/ ; FireEye (2017) https://web.archive.org/web/20171202185937/https://www.fireeye.com/blog/threat-research/2017/08/apt28-targets-hospitality-sector.html
- APT29: “APT29 has obtained and used a variety of tools including Mimikatz, SDelete, Tor, meek, and Cobalt Strike.” Refs: Mandiant No Easy Breach https://www.slideshare.net/slideshow/no-easy-breach-derby-con-2016/66447908 ; F-Secure (2015) https://www.f-secure.com/documents/996508/1030745/dukes_whitepaper.pdf ; Mandiant (2022) https://www.mandiant.com/resources/blog/unc3524-eye-spy-email
- Turla: “Turla has obtained and customized publicly-available tools like Mimikatz.” Ref: Symantec (2019) https://www.symantec.com/blogs/threat-intelligence/waterbug-espionage-governments

## 8) Mitigaciones asociadas (verificadas en STIX v20.1, relationship `mitigates`)

> Nota: se listan las mitigaciones mapeadas en el bundle v20.1 para las técnicas analizadas. La descripción se resume a partir del objeto `course-of-action` STIX; el texto completo está en el bundle.

| Técnica | Mitigación (ID) | Nombre | Descripción (resumen STIX) |
|---|---|---|---|
| T1005 | M1057 | Data Loss Prevention | Usar DLP para detectar/monitorear/controlar movimiento de datos sensibles y restringir acceso/exfiltración de datos no cifrados. |
| T1036.005 | M1022 | Restrict File and Directory Permissions | Restringir permisos de archivos/directorios (principio de mínimo privilegio) para proteger rutas sensibles (ej. System32). |
| T1036.005 | M1038 | Execution Prevention | Controlar ejecución (AppLocker/WDAC u otros) por atributos distintos al nombre. |
| T1036.005 | M1045 | Code Signing | Requerir binarios/imágenes firmadas. |
| T1059.001 | M1042 | Disable or Remove Feature or Program | Deshabilitar/quitar PowerShell/WinRM cuando no sea necesario (evaluando impacto). |
| T1059.001 | M1049 | Antivirus/Antimalware | Antimalware para detectar/cuarentenar archivos sospechosos. |
| T1059.001 | M1045 | Code Signing | Política de ejecución de PowerShell para permitir solo scripts firmados. |
| T1059.001 | M1026 | Privileged Account Management | Restringir uso de PowerShell a administradores; considerar JEA y Constrained Language Mode. |
| T1059.001 | M1038 | Execution Prevention | Control de aplicaciones (AppLocker/WDAC) y PowerShell Constrained Language Mode. |
| T1068 | M1051 | Update Software | Gestión de parches/actualizaciones para cerrar vulnerabilidades explotables. |
| T1068 | M1050 | Exploit Protection | Protecciones anti-explotación (ASR/Exploit Guard/EMET/CFI según plataforma). |
| T1068 | M1048 | Application Isolation and Sandboxing | Aislamiento/sandboxing para limitar impacto de explotación. |
| T1068 | M1019 | Threat Intelligence Program | Inteligencia de amenazas para priorizar vulnerabilidades y TTPs relevantes. |
| T1068 | M1038 | Execution Prevention | Bloquear drivers vulnerables conocidos (driver block rules) tras validación. |
| T1105 | M1031 | Network Intrusion Prevention | IDS/IPS con firmas para tráfico/herramientas conocidas. |
| T1105 | M1037 | Filter Network Traffic | Filtrado de red/egress para bloquear destinos/protocolos no aprobados. |
| T1204.001 | M1031 | Network Intrusion Prevention | IDS/IPS y escaneo para bloquear descargas maliciosas. |
| T1204.001 | M1017 | User Training | Capacitación para reconocer phishing/spearphishing y enlaces maliciosos. |
| T1204.001 | M1021 | Restrict Web-Based Content | Restringir contenido web/descargas y bloquear tipos de archivo riesgosos. |
| T1547.001 | (sin mapeo `mitigates` en v20.1) | — | Verificación: no se encontraron relaciones `mitigates` directas hacia T1547.001 en el bundle Enterprise v20.1 consultado. |
| T1583.006 | M1056 | Pre-compromise | Mitigación pre-compromiso (fuera del alcance de controles enterprise directos). |
| T1588.002 | M1056 | Pre-compromise | Mitigación pre-compromiso (fuera del alcance de controles enterprise directos). |

## 9) Tabla académica de riesgos (AMSC Ecuador — organización ficticia)

Contexto ficticio: AMSC gestiona trámites ciudadanos, ventanilla digital, correo institucional, expedientes y servicios municipales. Análisis conceptual/defensivo (sin instrucciones de explotación).

| Táctica | Técnica (ID) | Descripción del riesgo para AMSC | Grupo documentado (evidencia ATT&CK) | Referencia oficial (procedimiento/relación) | Mitigación (ID) | Prioridad | Riesgo residual |
|---|---|---|---|---|---|---|---|
| Collection | Data from Local System (T1005) | Exposición de expedientes, padrones o documentos internos almacenados en estaciones/servidores municipales. | APT28, APT29, Turla | APT28: https://cdn.cnn.com/cnn/2018/images/07/13/gru.indictment.pdf ; APT29: https://www.mandiant.com/resources/blog/unc3524-eye-spy-email ; Turla: https://www.welivesecurity.com/2019/05/29/turla-powershell-usage/ | M1057 Data Loss Prevention | Alta | Medio: DLP reduce exfiltración masiva, pero no evita todo acceso legítimo comprometido. |
| Stealth | Match Legitimate Resource Name or Location (T1036.005) | Archivos o componentes maliciosos camuflados como legítimos pueden pasar desapercibidos en equipos de ventanilla/servidores. | APT28, APT29, Turla | APT28: https://media.defense.gov/2021/Jul/01/2002753896/-1/-1/1/CSA_GRU_GLOBAL_BRUTE_FORCE_CAMPAIGN_UOO158036-21.PDF ; APT29: https://www.mandiant.com/resources/blog/apt29-continues-targeting-microsoft ; Turla: https://www.welivesecurity.com/en/eset-research/moon-backdoors-lunar-landing-diplomatic-missions/ | M1022, M1038, M1045 | Alta | Medio: controles reducen suplantación, pero requieren inventario y monitoreo continuo. |
| Execution | PowerShell (T1059.001) | Uso de PowerShell para ejecutar acciones no autorizadas en endpoints administrativos o de atención ciudadana. | APT28, APT29, Turla | APT28: https://media.defense.gov/2021/Jul/01/2002753896/-1/-1/1/CSA_GRU_GLOBAL_BRUTE_FORCE_CAMPAIGN_UOO158036-21.PDF ; APT29: https://www.slideshare.net/slideshow/no-easy-breach-derby-con-2016/66447908 ; Turla: https://www.welivesecurity.com/2019/05/29/turla-powershell-usage/ | M1042, M1049, M1045, M1026, M1038 | Alta | Medio: hardening limita abuso, pero PowerShell puede ser necesario para administración legítima. |
| Privilege Escalation | Exploitation for Privilege Escalation (T1068) | Escalada de privilegios en sistemas no parcheados podría permitir control amplio de servicios municipales. | APT28, APT29, Turla | APT28: https://www.volexity.com/blog/2024/11/22/the-nearest-neighbor-attack-how-a-russian-apt-weaponized-nearby-wi-fi-networks-for-covert-access/ ; APT29: https://www.welivesecurity.com/wp-content/uploads/2022/02/eset_threat_report_t32021.pdf ; Turla: https://unit42.paloaltonetworks.com/acidbox-rare-malware/ | M1051, M1050, M1048, M1019, M1038 | Crítica | Medio: el parcheo reduce exposición conocida; 0-days y rezagos de parcheo mantienen riesgo. |
| Command and Control | Ingress Tool Transfer (T1105) | Descarga de herramientas adicionales tras compromiso inicial, ampliando impacto en la red municipal. | APT28, APT29, Turla | APT28: https://media.defense.gov/2021/Jul/01/2002753896/-1/-1/1/CSA_GRU_GLOBAL_BRUTE_FORCE_CAMPAIGN_UOO158036-21.PDF ; APT29: https://www.mandiant.com/resources/blog/unc3524-eye-spy-email ; Turla: https://www.welivesecurity.com/2018/05/22/turla-mosquito-shift-towards-generic-tools/ | M1031, M1037 | Alta | Medio: filtrado/IDS reduce transferencias conocidas, pero canales legítimos pueden ser abusados. |
| Execution | Malicious Link (T1204.001) | Usuarios de correo institucional pueden activar acceso inicial mediante enlaces de spearphishing. | APT28, APT29, Turla | APT28: https://www.justice.gov/opa/page/file/1098481/download ; APT29: https://www.microsoft.com/security/blog/2021/05/27/new-sophisticated-email-based-attack-from-nobelium/ ; Turla: https://www.welivesecurity.com/wp-content/uploads/2018/01/ESET_Turla_Mosquito.pdf | M1031, M1017, M1021 | Alta | Medio: la concientización baja riesgo, pero el error humano persiste. |
| Persistence | Registry Run Keys / Startup Folder (T1547.001) | Persistencia en equipos comprometidos permite reingreso y continuidad del ataque. | APT28, APT29, Turla | APT28: https://www.trendmicro.com/en_us/research/20/l/pawn-storm-lack-of-sophistication-as-a-strategy.html ; APT29: https://www.slideshare.net/slideshow/no-easy-breach-derby-con-2016/66447908 ; Turla: https://www.welivesecurity.com/en/eset-research/moon-backdoors-lunar-landing-diplomatic-missions/ | (sin mapeo `mitigates` directo en v20.1; aplicar monitoreo de Run Keys/Startup y mínimo privilegio — control defensivo conceptual) | Alta | Medio/Alto: sin mitigación STIX mapeada directa en bundle; depende de detección y hardening. |

## 10) Capas generadas (importables)
- `taller-gobierno/capas/01_APT28.json` — APT28 (G0007), azul, score 1, 93 técnicas.
- `taller-gobierno/capas/02_APT29.json` — APT29 (G0016), morado, score 1, 66 técnicas.
- `taller-gobierno/capas/03_Turla.json` — Turla (G0010), naranja, score 1, 68 técnicas.
- `taller-gobierno/capas/04_Mapa_Calor.json` — unión, gradiente amarillo/naranja/rojo, scores 1-3, 170 técnicas.
- `taller-gobierno/capas/05_Defensa_Controles.json` — capa defensiva (verde) con 7 técnicas y mitigaciones verificadas.

Todas generadas desde el bundle local v20.1 con `attack=20.1`, `navigator=5.3.2`, `layer=4.5`.

## 11) Limitaciones
1. Conectividad: páginas MITRE reportadas como inaccesibles por el usuario; la descarga se hizo desde `raw.githubusercontent.com` (accesible en esta ejecución).
2. Versión: se usó Enterprise ATT&CK v20.1 (última v20.x en el índice). “v20.0” también existe; los conteos pueden variar por versión.
3. Puerto: 8080 ocupado por contenedor previo `loving_kirch`; se usó 8081.
4. Verificación UI: comprobación HTTP + captura headless real de la página. No se realizó automatización E2E interactiva completa (Playwright CLI disponible pero sin navegadores Playwright instalados; Chrome/Edge sí presentes). La importación visual debe confirmarse manualmente en el navegador.
5. Alcance de “técnicas documentadas”: relaciones STIX `uses` grupo→técnica (no revocadas/no deprecadas) en Enterprise v20.1. No se incluyeron mapeos indirectos por campaña/software salvo lo indicado en software.
6. T1547.001: sin relaciones `mitigates` directas en el bundle v20.1 (constatado por consulta). No se inventaron mitigaciones.
7. La capa defensiva es conceptual/defensiva para un taller académico; no contiene instrucciones operativas de explotación.
