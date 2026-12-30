<div align="center">

# ☁️ Azure Arc Dashboards

**Azure portal dashboard templates for Arc-enabled hybrid estates**

Eight Azure portal dashboard templates for Arc-connected servers, SQL servers, and Defender posture.

[![Platform](https://img.shields.io/badge/Platform-Azure%20Portal-0078D4?style=flat-square)](#️-requirements)
[![Format](https://img.shields.io/badge/Format-JSON-FF6B35?style=flat-square)](#-index)
[![Data](https://img.shields.io/badge/Data-Azure%20Resource%20Graph-0078D4?style=flat-square)](#-overview)
[![CI](https://github.com/mabdulkadr/Azure-Arc-Dashboards/actions/workflows/ci.yml/badge.svg)](https://github.com/mabdulkadr/Azure-Arc-Dashboards/actions)
[![License](https://img.shields.io/badge/License-MIT-F59E0B?style=flat-square)](#-license)

</div>

---

## 📋 Overview

This repository holds one project: [Azure Arc Dashboards](<Azure Arc Dashboards/README.md>). It has eight JSON templates you can import into the Azure portal to see Arc-enabled servers, SQL resources, and Defender data from Azure Resource Graph queries.

The dashboard catalog, customization notes, and requirements are in the project's own README.

## ✨ Features

### Eight Importable Dashboards

- Import the JSON files straight into the Azure portal. No deployment is involved
- They cover Arc-enabled servers, SQL, and Defender

### Azure Resource Graph Backing

- Each dashboard queries Azure Resource Graph when you open it, so the tiles show current resource state

## ⚙️ Requirements

### Environment

- Azure portal access with permission to import shared dashboards
- Azure Resource Graph read access for the queried subscriptions

### PowerShell

- Not required to import the dashboard JSON templates

## 🚀 Installation

Open the [project README](<Azure Arc Dashboards/README.md>) and follow its import steps: in the Azure portal, go to **Dashboard**, then **Upload**, and select a template `.json` file.

## 💻 Usage

After import, a dashboard appears under **Private dashboards** in the Azure portal. Use the portal toolbar to filter by subscription, resource group, or tags; every tile responds to these filters. See the project README for the full catalog and customization guide.

## 📚 Index

| File | Dashboard | Focus | Tiles |
|---|---|---|---|
| `Arc - Defender Overview.json` | Defender Overview | Security posture & Defender for Endpoint coverage | 11 |
| `Arc - Estate Profile.json` | Estate Profile | Estate KPIs, OS mix, EOL exposure, tag distribution | 32 |
| `Arc - ESU Tracker.json` | ESU Tracker | Windows 2012 / SQL 2012 / SQL 2014 ESU assignment | 17 |
| `Arc - Linux Servers.json` | Linux Servers | Linux Arc agent & extension health | 6 |
| `Arc - Rollout Progress Tracker.json` | Rollout Progress Tracker | Phase-based adoption & rollout KPIs | 33 |
| `Arc - SQL Server Inventory.json` | SQL Server Inventory | SQL instances, databases, editions, licenses | 14 |
| `Arc - Unified Server Inventory.json` | Unified Server Inventory | Combined Windows + Linux inventory | 16 |
| `Arc - Windows Servers.json` | Windows Servers | Windows Arc agent, ESU & benefits | 10 |

Full documentation: [Azure Arc Dashboards/README.md](<Azure Arc Dashboards/README.md>)

## 🗂️ Project Structure

```text
Azure-Arc-Dashboards/
├── Azure Arc Dashboards/
│   ├── README.md               # Full project documentation
│   └── *.json                  # Eight importable dashboard templates
└── README.md                   # This repository index
```

## 🛡️ Safety

- The templates are read-only views. Importing them does not change Azure resources
- Check resource providers and permissions in a non-production subscription before rolling the dashboards out widely

## 📊 Logging & Exit Codes

Not applicable — these are Azure portal dashboard templates, not scripts.

## 📜 Changelog

See [CHANGELOG.md](CHANGELOG.md) for the full release history.

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to propose changes.

## 👤 Author

**Mohammad Abdelkader Omar**
GitHub: [@mabdulkadr](https://github.com/mabdulkadr)
Website: [momar.tech](https://momar.tech)

Tool page: [Azure Arc Dashboards on momar.tech](https://www.momar.tech/p/azure-arc-dashboards-tool.html)

## 📄 License

This project is licensed under the [MIT License](LICENSE).

## ⚠️ Disclaimer

These templates are provided as-is with no warranty of any kind. The authors assume no liability for any damage or data loss resulting from their use.

---

<div align="center">

⭐ **If these templates save you time, star the repo — it helps others find it.**

[Report an Issue](https://github.com/mabdulkadr/Azure-Arc-Dashboards/issues) · [momar.tech](https://momar.tech)

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/mabdulkadrx)

</div>
