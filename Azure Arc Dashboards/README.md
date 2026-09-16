<div align="center">

# 📦 Azure Arc Dashboards

**Eight Azure portal dashboard templates for Arc-enabled servers, SQL, and Defender — import JSON to get instant hybrid visibility.**

For IT administrators who manage hybrid and multi-cloud resources connected through Azure Arc.

[![Tools](https://img.shields.io/badge/Tools-8%20Dashboards-10B981?style=for-the-badge)](#-scripts-included)
[![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-5391FE?style=for-the-badge&logo=powershell&logoColor=white)](https://learn.microsoft.com/en-us/powershell/)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-0F172A?style=for-the-badge)](#%EF%B8%8F-requirements)
[![Format](https://img.shields.io/badge/Format-JSON-FF6B35?style=for-the-badge)](#-scripts-included)
[![Azure](https://img.shields.io/badge/Azure-Arc-0078D4?style=for-the-badge)](#-overview)
[![Data](https://img.shields.io/badge/Data-Azure%20Resource%20Graph-0078D4?style=for-the-badge)](#-overview)
[![License](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)](#-license)
[![Version](https://img.shields.io/badge/Version-1.0.0-334155?style=for-the-badge)](#-overview)

[Overview](#-overview) • [Features](#-core-features) • [Dashboards](#-scripts-included) • [Customization](#-customization-guide) • [Requirements](#%EF%B8%8F-requirements) • [License](#-license)

</div>

---

# 📖 Overview

**Azure Arc Dashboards** is a collection of eight Azure portal dashboard templates in JSON format. Import them into the Azure portal to gain visibility into Arc-enabled servers (Windows and Linux), SQL workloads, Extended Security Updates, rollout progress, and Defender integration — without building dashboards from scratch.

All dashboards query **Azure Resource Graph (ARG/KQL)** at render time against Arc-enabled resource types — `microsoft.hybridcompute/machines`, `microsoft.hybridcompute/machines/extensions`, and `microsoft.azurearcdata/sqlserverinstances` / `SqlServerLicenses`. No agents, no log ingestion, no data collection rules: every tile reflects the live state of resources already onboarded to Arc.

### 🎯 Coverage at a Glance

| Focus area | Dashboards |
|---|---|
| Server estate & health | `Estate Profile`, `Windows Servers`, `Linux Servers`, `Unified Server Inventory` |
| SQL workloads | `SQL Server Inventory`, `Rollout Progress Tracker` (SQL phases) |
| Extended Security Updates / licensing | `ESU Tracker`, `Windows Servers` (ESU tiles) |
| Security posture | `Defender Overview` |

---

# ✨ Core Features

### 🔹 Instant Hybrid Visibility
* Pre-built layouts for estate profile, server inventory, and rollout tracking — zero dashboard work required.

### 🔹 KPI-First Layouts
* Single-value tiles surface the headline numbers (server counts, cores, provisioned/connected states, ESU exposure) so leadership and ops teams read the same page.

### 🔹 Defender and ESU Coverage
* Dedicated views for Microsoft Defender for Cloud posture, Defender for Endpoint (MDE) extension coverage, and Extended Security Updates assignment state.

### 🔹 Platform-Specific Dashboards
* Separate Windows, Linux, and SQL Server dashboards plus a combined unified inventory.

### 🔹 Tag-Driven Distribution Views
* Charts break the estate down by `Application`, `Data Center`, `Business Unit`, and `Location` tags — edit one query line to match your own tagging scheme.

### 🔹 Portal-Native Import
* JSON files import directly via Azure Portal Dashboard Upload and can be shared with the team.

---

# 📂 Project Structure

```text
Azure Arc Dashboards
│
├── Arc - Defender Overview.json         # Security posture + MDE coverage (11 tiles)
├── Arc - Estate Profile.json            # Estate KPIs, OS mix, EOL exposure (32 tiles)
├── Arc - ESU Tracker.json               # Windows/SQL ESU assignment tracking (17 tiles)
├── Arc - Linux Servers.json             # Linux Arc agent & extension health (6 tiles)
├── Arc - Rollout Progress Tracker.json  # Phase-based adoption & rollout KPIs (33 tiles)
├── Arc - SQL Server Inventory.json      # SQL instances, DBs, editions, licenses (14 tiles)
├── Arc - Unified Server Inventory.json  # Combined Windows + Linux inventory (16 tiles)
├── Arc - Windows Servers.json           # Windows Arc agent, ESU & benefits (10 tiles)
├── Screenshot.png
└── README.md
```

---

# 🚀 Scripts Included

Each template is a self-contained Azure portal dashboard. Tile counts include Markdown section headers and all data tiles.

### 📊 Comparison

| Dashboard | Focus | Tiles |
|---|---|---|
| Defender Overview | Security posture & Defender for Endpoint coverage | 11 |
| Estate Profile | Estate KPIs, OS mix, EOL exposure, tag distribution | 32 |
| ESU Tracker | Windows 2012 / SQL 2012 / SQL 2014 ESU assignment | 17 |
| Linux Servers | Linux Arc agent & extension health | 6 |
| Rollout Progress Tracker | Phase-based adoption & rollout KPIs | 33 |
| SQL Server Inventory | SQL instances, databases, editions, licenses | 14 |
| Unified Server Inventory | Combined Windows + Linux inventory | 16 |
| Windows Servers | Windows Arc agent, ESU & benefits | 10 |

---

## 🔎 Arc - Defender Overview

**File**
```powershell
Arc - Defender Overview.json
```

### Purpose
Security posture overview of Arc-enabled resources integrated with Microsoft Defender for Cloud and Defender for Endpoint.

### Key Views
* **Coverage tiles** — Defender coverage per subscription and across the entire Azure estate, including percentage-wise coverage.
* **Health & status** — Defender-enabled resource health status, coverage details, and combined Arc + Defender status per machine.
* **MDE extension coverage** — Defender for Endpoint extension coverage, machines with the MDE extension deployed, plus totals for Arc servers that are MDE-enabled, connected, offline, and expired.

---

## 🔎 Arc - Estate Profile

**File**
```powershell
Arc - Estate Profile.json
```

### Purpose
High-level profile of the Arc estate: resource counts, OS distribution, SQL discovery, end-of-life exposure, and tag-based breakdowns.

### Key Views
* **KPI row** — all servers, Windows servers, Windows Server Datacenter/Standard, SQL Server VMs, SQL Server instances, SQL Standard/Enterprise.
* **EOL counters** — Windows Server 2012 (EOL 10 Oct 2023), SQL Server 2012 Std/Ent (EOL 12 Jul 2022), SQL Server 2014 (EOL 9 Jul 2024).
* **OS analysis** — Windows and Linux servers by OS version, cores by OS version, OS type distribution, distinct OS SKUs/versions.
* **Inventory grids** — servers per subscription/resource group, OS version by OS SKU.
* **Tag distribution** — server and SQL distribution by `Application`, `Data Center`, `Business Unit`, and `Location` tags.

---

## 🔎 Arc - ESU Tracker

**File**
```powershell
Arc - ESU Tracker.json
```

### Purpose
Tracks Extended Security Updates eligibility and assignment for Windows Server 2012 and SQL Server 2012/2014 Arc-connected workloads.

### Key Views
* **ESU coverage charts** — Windows 2012 servers by ESU license state, SQL Server 2012 by state, and the full SQL 2014 estate.
* **Unassigned analysis** — Windows 2012 and SQL 2012 servers with **no** ESU assigned, broken down by `Application` tag.
* **Assignment visibility** — Windows 2012 / SQL 2012 ESU assignment by subscription and resource group; percentage of Windows ESUs assigned per subscription.
* **Edition mix** — Windows Server 2012 Standard vs Datacenter, SQL 2012 and SQL 2014 edition distribution, SQL by application.

> Data source: ESU state is read from `licenseProfile.esuProfile.licenseAssignmentState` and the SQL extension's `enableExtendedSecurityUpdates` setting. Eligible machines must carry Arc SQL license (PAYG) definitions for the assigned-versus-eligible math to populate.

---

## 🔎 Arc - Linux Servers

**File**
```powershell
Arc - Linux Servers.json
```

### Purpose
Focused dashboard for Arc-enabled Linux servers: agent health, versions, extensions, and OS mix.

### Key Views
* Linux Azure Arc agent overview and current status.
* Arc agent version counts and the operating systems running the agent.
* Linux machines connected by Arc.
* Extension status — whether extensions are allowed for Arc agents and which are enabled/installed, including extensions deployed per server.

---

## 🔎 Arc - Rollout Progress Tracker

**File**
```powershell
Arc - Rollout Progress Tracker.json
```

### Purpose
Phase-based rollout progress: tracks adoption of Azure Arc across servers and SQL workloads from onboarding through connectivity and SQL enablement.

### Key Views
* **Phase 1 — Server onboarding** — all servers, physical core count, provisioned (state = Succeeded) and connected (status = Success) servers; same four KPIs filtered to Windows servers.
* **Phase 2 — SQL discovery** — servers with SQL Server discovered, SQL agent installed, at least one SQL instance, total SQL instances, servers with Standard/Enterprise editions, and SQL VMs on paid license types.
* **Phase 3 — SQL enablement** — total databases, provisioned instances, and instances fully connected to Arc.
* **Analytics** — servers onboarded by subscription and location, servers by OS, SQL Server by version, SQL license type (Enterprise/Standard).
* **Detail grids** — server and SQL summaries by subscription/resource group/OS version, plus full per-server and per-SQL detail lists.

---

## 🔎 Arc - SQL Server Inventory

**File**
```powershell
Arc - SQL Server Inventory.json
```

### Purpose
Deep inventory of Arc-enabled SQL Server instances using Azure Arc SQL extension data.

### Key Views
* Instance and database counts, plus databases per SQL instance.
* Server distribution by SQL Server edition and cores per edition.
* Compatibility mode, Defender for SQL coverage, encrypted databases, and SQL Server version mix.
* Software Assurance edition summary, extension license type, and SQL Server licenses.
* Azure Arc SQL engine instances and non-database (SSIS/SSRS/etc.) instances.

---

## 🔎 Arc - Unified Server Inventory

**File**
```powershell
Arc - Unified Server Inventory.json
```

### Purpose
Combined inventory of all Arc-enabled servers (Windows and Linux) in a single view.

### Key Views
* All servers with breakdowns by OS, cores by OS, and OS type.
* OS type breakdown by `Application` and `Location`, SQL servers per application, and physical core count per application.
* Servers per subscription/resource group and OS version by OS SKU.
* Tag distribution — servers by `Application`, `Location`, `Data Center`, and `Business Unit`.
* Arc Server Management benefits activation status.

---

## 🔎 Arc - Windows Servers

**File**
```powershell
Arc - Windows Servers.json
```

### Purpose
Dashboard for Arc-enabled Windows servers with agent health, ESU license utilization, and Windows benefits status.

### Key Views
* Windows Azure Arc agent overview, agent version count, OS count, and machines connected by Arc.
* **ESU & licensing** — Windows ESU license utilization, ESU assignment status per server, benefits activated, benefits and license type.
* Extension status — whether extensions are allowed for Arc agents and which are enabled/installed, including extensions deployed per server.

---

### How to Import

1. Go to the [Azure Portal](https://portal.azure.com/).
2. Navigate to **Dashboard** then **Upload**.
3. Select the desired `.json` file from this folder.
4. The dashboard appears under **Private dashboards** — click **Share** to publish for the team.
5. If tiles appear empty, verify the dashboard's subscription/resource-group scope includes your Arc-enabled resources (see [Troubleshooting](#-troubleshooting)).

---

## 🖼️ Screenshots

![Dashboard Upload Example](Screenshot.png)

*Uploading a dashboard in the Azure portal.*

---

# 🧰 Customization Guide

### Tag-Based Distribution Views
Several tiles distribute the estate by `Application`, `Data Center`, `Business Unit`, and `Location` tags. The queries read `tags.Application`, `tags.DataCenter`, `tags.BusinessUnit`, and `tags.Location`.

* **Option A (recommended):** apply the matching tag keys to your Arc machines — the tiles populate automatically.
* **Option B:** edit a tile's query and change the `extend` line (e.g. `extend businessUnit = tostring(tags.BusinessUnit)`) to use your existing tag names.

### Scope and Filters
* Use the portal dashboard toolbar to set the time range, or filter by **subscription**, **resource group**, or **tags** — every tile on the dashboard responds to these global filters.
* For a fully scoped view, edit a specific tile and change its Query scope / resource picker.

### Editing a Tile
1. Hover the tile and click the pencil - **Edit**.
2. Adjust the KQL query (the `//` comments inside the queries mark the lines to edit — OS version, tag name, edition filter).
3. Change the chart type, or pin the tile to another dashboard.
4. Click **Done** (or **Save** to copy) to persist.

---

# ⚙️ Requirements

### Operating System
* Any OS with a browser for the Azure portal

### PowerShell
* Not required — these are JSON dashboard templates

### Permissions
* Access to the **Azure portal** with permission to create and share dashboards (Reader or above on the subscriptions you want to visualize)
* Arc-enabled resources onboarded to Azure (`microsoft.hybridcompute/machines` registered)

### Optional Services (per dashboard)
| Dashboard | Needs |
|---|---|
| Defender Overview | Microsoft Defender for Cloud plan + Defender for Endpoint license assigned to machines |
| SQL Server Inventory | Azure Arc SQL Server extension deployed on the machines |
| ESU Tracker | Arc SQL Server licenses (PAYG) + ESU-enabled settings on eligible machines |
| Rollout Progress Tracker | SQL Server extension/agent on servers you want to count as SQL-enabled |

---

# 🔍 Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| Tiles show no data | No Arc resources in scope, or the dashboard's subscription/resource-group filter excludes your machines. Confirm the machines appear under **Azure Arc → Servers** and widen the scope filter. |
| Defender tiles are empty | Defender for Cloud plan or Defender for Endpoint is not enabled/licensed for the machines — coverage tiles rely on extension + security posture reporting. |
| SQL tiles are empty | The SQL Server extension (`WindowsAgent.SqlServer` / `LinuxAgent.SqlServer`) is not deployed, or the machine does not report `mssqlDiscovered = true`. |
| ESU tiles show "not assigned" for everything | Arc SQL license (PAYG) definitions are missing, or `enableExtendedSecurityUpdates` is not configured. Check the `licenseProfile.esuProfile.licenseAssignmentState` property. |
| Tag tiles show all values blank | Machines are not tagged (see the Customization Guide). |
| Dashboard fails to import / load | Re-download the file and upload the entire JSON; ensure you have Reader on at least one subscription. |

---

# 🛡 Operational Notes
* Ensure Arc-enabled resources are properly onboarded before importing.
* Some dashboards require additional Azure services such as Defender for Cloud or SQL assessment solutions — enable them when those views matter.
* Filters for subscription, resource group, and tags can be customized per dashboard after import.
* Tag-based distribution tiles only populate for resources carrying the `Application`, `Data Center`, `Business Unit`, or `Location` tags.
* Dashboards are read-only views — importing never modifies Arc resources.
* Keep the templates under version control: the import path is the same path teams use when they need a consistent view across tenants.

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

Built with [**PowerShell Enterprise Admin**](https://github.com/mabdulkadr/powershell-enterprise-admin-skill)

</div>