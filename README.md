<div align="center">

# ☁️ Azure-Arc-Dashboards

**Azure portal dashboard templates for Arc-enabled hybrid estates**

A small repository holding one project: eight Azure portal dashboard templates for Arc-connected servers, SQL servers, and Defender posture.

[![Mode](https://img.shields.io/badge/Mode-Docs-334155?style=for-the-badge)](#-overview)
[![Projects](https://img.shields.io/badge/Projects-1%20Project-10B981?style=for-the-badge)](#-project-entry)
[![Platform](https://img.shields.io/badge/Platform-Azure%20Portal-0078D4?style=for-the-badge)](#%EF%B8%8F-requirements)
[![License](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)](#-license)
[![Version](https://img.shields.io/badge/Version-1.0.0-334155?style=for-the-badge)](#-overview)

[Overview](#-overview) • [Features](#-core-features) • [Structure](#-project-structure) • [Project](#-project-entry) • [Requirements](#%EF%B8%8F-requirements) • [License](#-license)

</div>

---

# 📖 Overview

This repository holds one project: [`Azure Arc Dashboards`](Azure%20Arc%20Dashboards/README.md). It has eight JSON templates you can import into the Azure portal to see Arc-enabled servers, SQL resources, and Defender data from Azure Resource Graph queries.

The dashboard catalog, customization notes, and requirements are in the project's own README.

---

# ✨ Core Features

### 🔹 Eight Importable Dashboards
* Import the JSON files straight into the Azure portal. No deployment is involved.
* They cover Arc-enabled servers, SQL, and Defender.

### 🔹 Azure Resource Graph Backing
* Each dashboard queries Azure Resource Graph when you open it, so the tiles show current resource state.

---

# 📂 Project Structure

```text
Azure-Arc-Dashboards/
│
├── Azure Arc Dashboards/
│   ├── README.md               # Full project documentation
│   └── *.json                  # Eight importable dashboard templates
└── README.md                   # This repository index
```

---

# 🚀 Project Entry

Open [`Azure Arc Dashboards/README.md`](Azure%20Arc%20Dashboards/README.md) for the dashboard catalog, import steps, customization notes, and requirements.

---

# ⚙️ Requirements

### Environment
* Azure portal access with permission to import shared dashboards.
* Azure Resource Graph read access for the queried subscriptions.

### PowerShell
* Not required to import the dashboard JSON templates.

---

# 🛡 Operational Notes

* The templates are read-only views. Importing them does not change Azure resources.
* Check resource providers and permissions in a non-production subscription before rolling the dashboards out widely.

---

## 👤 Author

**Mohammad Abdelkader Omar**  
GitHub: [@mabdulkadr](https://github.com/mabdulkadr)  
Website: [momar.tech](https://momar.tech)

---

## 📜 License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT).

---

## ⚠ Disclaimer

This skill and every script it generates are provided as-is with no warranty of any kind. Test generated tools in a staging environment before deploying to production. The authors assume no liability for any damage or data loss resulting from their use.

---
<div align="center">

⭐ **If this skill saves you time, star the repo — it helps others find it.**

[Report an Issue](../../issues) · [momar.tech](https://momar.tech)

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/mabdulkadrx)

Built with [**PowerShell Enterprise Admin**](https://github.com/mabdulkadr/powershell-enterprise-admin)

</div>
