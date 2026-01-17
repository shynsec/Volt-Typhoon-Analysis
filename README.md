# 🌪️ Volt Typhoon: APT Analysis & MITRE ATT&CK Mapping

This repository contains the technical mapping and analysis of **Volt Typhoon** (G1017), a PRC-nexus threat actor targeting critical infrastructure. 

This project was developed as part of a Cyber Threat Intelligence (CTI) deep dive to bridge the gap between high-level geopolitical intent and tactical defense.

## 🔗 Quick Links
* 📝 **[Full Analysis Report (Dev.to)](https://dev.to/shynsec/analysing-volt-typhoon-strategic-infrastructure-targeting-mitre-attck-mapping-2ldb)** - Read the strategic and operational breakdown.
* 🗺️ **[Interactive Navigator Heatmap](https://mitre-attack.github.io/attack-navigator/#layerURL=https://raw.githubusercontent.com/shynsec/Volt-Typhoon-Analysis/main/volt_typhoon_heatmap.json)** - View the TTPs live in the ATT&CK Navigator.

---

## 🚀 Project Overview
Volt Typhoon is known for its "Living off the Land" (LotL) philosophy, avoiding custom malware to evade detection. This repository focuses on the **Technical Evidence** layer of the threat, specifically mapping over 100 techniques used across recent campaigns in the US (Guam/Navy) and Australia (2025).

### Key Features:
- **116 Mapped Techniques:** Comprehensive coverage from Reconnaissance to Impact.
- **Scored Heatmap:** Prioritized techniques based on confidence levels (e.g., Initial Access and Defense Evasion scored at 100).
- **Actionable Data:** JSON format ready to be imported into SOC tools or internal ATT&CK Navigators.

## 🛠️ How to Use the Heatmap
1. Go to the [MITRE ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/).
2. Click **Open Existing Layer** > **Upload from local file**.
3. Select `volt_typhoon_heatmap.json` from this repository.
4. (Optional) Alternatively, use the "Quick Link" above to load it directly via URL.

## 📊 Technical Highlights
Based on the analysis, the following tactics are primary focus areas for defenders:
- **Initial Access:** Heavy reliance on **T1190 (Exploit Public-Facing Application)** specifically targeting Ivanti and Fortinet edge devices.
- **Defense Evasion:** Significant use of **T1078 (Valid Accounts)** and **T1027 (Obfuscated Files)** to maintain a stealthy footprint.
- **Command & Control:** Utilization of the **KV Botnet** (SOHO routers) to mask traffic origin.

## 📚 References & Data Sources
This mapping was synthesized from the following primary sources:
- Microsoft Threat Intelligence (Volt Typhoon Profile)
- Mandiant M-Trends 2025
- CISA Advisory (AA24-038A)

---
*Feel free to connect with me on [Dev.to]((https://dev.to/shynsec/analysing-volt-typhoon-strategic-infrastructure-targeting-mitre-attck-mapping-2ldb).*
