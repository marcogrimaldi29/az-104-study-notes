---
layout: home
title: AZ-104 Study Notes
nav_order: 1
description: "AZ-104 Microsoft Azure Administrator Associate — complete study notes covering all exam domains with Mermaid diagrams, tables, and quick reference guides. Based on the official Microsoft study guide (skills measured as of April 17, 2026)."
permalink: /
mermaid: true
---

# 📘 AZ-104 Study Notes
{: .no_toc }

**Microsoft Certified: Azure Administrator Associate**
{: .fs-5 .fw-300 }

[Start Studying →](/az-104-study-notes/00-azure-prerequisites/){: .btn .home-btn .home-btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }
[View on GitHub](https://github.com/marcogrimaldi29/az-104-study-notes){: .btn .home-btn .fs-5 .mb-4 .mb-md-0 }

---

> These notes are maintained by **[Marco Grimaldi](https://www.linkedin.com/in/marco-grimaldi29/){:target="_blank"}** and based on the **[official Microsoft AZ-104 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)** (skills measured as of April 17, 2026).
> Find more certification guides, study tips, and tech content at **[🏠 marcogrimaldi29.com](https://marcogrimaldi29.com){:target="_blank"}**.
> *Not affiliated with or endorsed by Microsoft. Always verify against the latest Microsoft documentation.*

---

## 🎯 Exam Overview

| Detail | Value |
|--------|-------|
| 🏅 Certification | **Microsoft Certified: Azure Administrator Associate** |
| 📝 Passing Score | **700 / 1000** |
| 💶 Price (EU) | **~€126** *(varies by country, VAT may apply)* |
| ⏱️ Duration | **~120 minutes** |
| 🔁 Renewal | **Annual** — free online assessment on Microsoft Learn |
| 🛡️ Prerequisite | **None** *(AZ-900 recommended)* |

---

## 📊 Domain Weights

<figure class="diagram diagram-pie">
<pre><code class="language-mermaid">%%{init: {"theme":"base","themeVariables":{
    "textColor":"#f0e6d8",
    "primaryColor":"#f0e6d8",
    "lineColor":"#f0e6d8",
    "background":"#382817",
    "pie1":"#805e13",
    "pie2":"#4e6589",
    "pie3":"#356d5e",
    "pie4":"#785f3a",
    "pie5":"#90534a",
    "pieOpacity":"1",
    "pieSectionTextColor":"#f0e6d8",
    "pieStrokeColor":"#27262b",
    "pieOuterStrokeColor":"#f0e6d8"
}}}%%
pie title AZ-104 — Official Exam Domain Weights
    accTitle: AZ-104 official exam domain weights
    accDescr: Identities and Governance 20 to 25 percent, Storage 15 to 20 percent, Compute 20 to 25 percent, Virtual Networking 15 to 20 percent, Monitor and Maintain 10 to 15 percent.
    "Manage Azure Identities &amp; Governance (20–25%)" : 25
    "Implement and Manage Storage (15–20%)" : 20
    "Deploy and Manage Compute Resources (20–25%)" : 20
    "Implement and Manage Virtual Networking (15–20%)" : 20
    "Monitor and Maintain Azure Resources (10–15%)" : 15
</code></pre>
<figcaption>AZ-104 official exam domain weights</figcaption>
</figure>

| # | Domain | Weight | Key Focus Areas |
|---|--------|--------|----------------|
| 1 | [Manage Azure Identities & Governance](./01-identity-governance/) | **20–25%** | Entra ID, RBAC, Azure Policy, Cost Management |
| 2 | [Implement and Manage Storage](./02-storage/) | **15–20%** | Storage Accounts, Blob, Azure Files, SAS, encryption |
| 3 | [Deploy and Manage Compute Resources](./03-compute/) | **20–25%** | VMs, VMSS, App Service, Containers, ARM/Bicep |
| 4 | [Implement and Manage Virtual Networking](./04-virtual-networking/) | **15–20%** | VNets, NSGs, Bastion, DNS, Load Balancer |
| 5 | [Monitor and Maintain Azure Resources](./05-monitor-maintain/) | **10–15%** | Azure Monitor, Log Analytics, Backup, Site Recovery |

---

## 🗂️ Notes Index

### 📘 Prerequisites — Azure Fundamentals

Core Azure architecture you must know cold before exam day: global infrastructure, ARM model, resource hierarchy, networking basics, identity concepts, and SLA math.

[Read →](./00-azure-prerequisites/){: .btn .btn-outline }

---

### 🔐 Domain 1 — Identity & Governance

**20–25%** of exam. Microsoft Entra ID, user and group management, RBAC roles and scopes, Azure Policy, resource locks, tagging, subscriptions, management groups, and Azure Cost Management.

[Read →](./01-identity-governance/){: .btn .btn-outline }

---

### 🗄️ Domain 2 — Storage

**15–20%** of exam. Storage account types and redundancy options, Blob storage tiers and lifecycle, Azure Files and SMB/NFS, SAS tokens, access keys, stored policies, identity-based access, AzCopy, and Storage Explorer.

[Read →](./02-storage/){: .btn .btn-outline }

---

### 🖥️ Domain 3 — Compute

**20–25%** of exam. ARM templates and Bicep, virtual machines and disks, availability sets and zones, VM Scale Sets, Azure Container Instances, Azure Container Apps, Container Registry, and Azure App Service including slots, TLS, and custom domains.

[Read →](./03-compute/){: .btn .btn-outline }

---

### 🌐 Domain 4 — Virtual Networking

**15–20%** of exam. VNet design, subnets and peering, NSGs and ASGs, route tables, Azure Bastion, service and private endpoints, Azure DNS (public and private zones), Azure Load Balancer, and Application Gateway basics.

[Read →](./04-virtual-networking/){: .btn .btn-outline }

---

### 📊 Domain 5 — Monitor & Maintain

**10–15%** of exam. Azure Monitor metrics and logs, Log Analytics workspaces, KQL queries, alert rules, action groups, VM Insights, Network Watcher, Azure Backup, Recovery Services vaults, and Azure Site Recovery.

[Read →](./05-monitor-maintain/){: .btn .btn-outline }

---

### ⚡ Quick Reference Cheatsheet

Key numbers, SLA tables, decision trees, CLI/PowerShell command reference, SKU comparison tables, exam traps by domain, and a pre-exam checklist.

[Read →](./06-quick-reference-cheatsheet/){: .btn .btn-outline }

---

## 🧠 How to Use These Notes

These notes follow the **official AZ-104 study guide** domain order. Recommended reading flow:

<figure class="diagram">
<pre><code class="language-mermaid">%%{init: {"theme":"base","themeVariables":{
    "primaryColor":"#382817",
    "primaryTextColor":"#f0e6d8",
    "primaryBorderColor":"#d4a574",
    "lineColor":"#f0e6d8",
    "textColor":"#f0e6d8"
}}}%%
flowchart TD
    accTitle: Recommended reading order
    accDescr: Prerequisites first, then Domain 1 Identity and Governance, Domain 2 Storage, Domain 3 Compute, Domain 4 Networking, Domain 5 Monitor and Maintain, and the Cheatsheet last.
    PRE["📘 Prerequisites\n(architecture fundamentals)"]
    D1["🔐 Domain 1\nIdentity &amp; Governance\n20–25%"]
    D2["🗄️ Domain 2\nStorage\n15–20%"]
    D3["🖥️ Domain 3\nCompute\n20–25%"]
    D4["🌐 Domain 4\nNetworking\n15–20%"]
    D5["📊 Domain 5\nMonitor &amp; Maintain\n10–15%"]
    SHEET["⚡ Cheatsheet\n(last-minute)"]
    PRE --&gt; D1 --&gt; D2 --&gt; D3 --&gt; D4 --&gt; D5 --&gt; SHEET
</code></pre>
<figcaption>Recommended reading order</figcaption>
</figure>

### 💡 Study Tips

- 🎯 The exam tests **hands-on skills** — use the Azure portal, PowerShell, and CLI regularly
- ⚠️ Each section has **`Exam Caveats`** callouts — these are high-frequency exam traps
- 🔄 Each domain ends with a **quick-reference scenario table** for final review
- 💶 Know **SKU tier feature gates** — Premium vs Standard differences decide many answers
- 📊 **SLA uptime percentages** appear in scenario maths — the cheatsheet has a full table

---

## 📄 Official Resources

| Resource | Link |
|----------|------|
| 🎓 Microsoft Certification Path | [AZ-104 Certification](https://learn.microsoft.com/en-us/credentials/certifications/azure-administrator/) |
| 📋 Skills Measured Guide | [Official Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104) |
| 🧪 Free Practice Assessment | [Practice Test](https://learn.microsoft.com/en-us/credentials/certifications/exams/az-104/practice/assessment?assessment-type=practice&assessmentId=21) |
| 🎬 Exam Readiness Videos | [Exam Readiness Zone](https://learn.microsoft.com/en-us/shows/exam-readiness-zone/?terms=az-104) |
| 🏗️ Azure Documentation | [Azure Docs](https://learn.microsoft.com/en-us/azure/?product=popular) |
| 💶 EU Exam Booking | [Pearson VUE Microsoft](https://home.pearsonvue.com/microsoft) |

---

## 📚 About the Study Notes

The site includes full-text search, Mermaid diagram rendering, and mobile-friendly navigation for on-the-go review. 

These notes are designed to be a structured, exam-focused summary of the most important concepts and services based on the official **[Microsoft AZ-104 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104){:target="_blank"}** and its criteria.

Additional study notes maintained by me are also available for those pursuing Microsoft and Azure certifications at the following Landing Page:

👉 **[🛬 Landing Page: Study Notes](https://marcogrimaldi29.com/study-notes/)**

### 🔗 Companion repos

The AZ-104 is a *prerequisite* for obtaining the AZ-305. Companion deep-dive and study notes on key services and topics covering both AZ-104 and AZ-305 are also available at the following URLs:
- **[📘 AZ-305 Study Notes](https://marcogrimaldi29.com/az-305-study-notes/)**
- **[🥽 AZ-305: Azure Compute Services — Deep Dive](https://marcogrimaldi29.com/az-305-compute/)**
- **[🥽 AZ-305: Azure Messaging Services — Deep Dive](https://marcogrimaldi29.com/az-305-messaging/)**
- **[🥽 AZ-305: Data & Analytics Services — Deep Dive](https://marcogrimaldi29.com/az-305-data-analytics/)**
- **[🥽 AZ-305: Migration, HA & BCDR — Deep Dive](https://marcogrimaldi29.com/az-305-bcdr/)**

---

## ✍️ About the Author

These notes are maintained by **[Marco Grimaldi](https://www.linkedin.com/in/marco-grimaldi29/){:target="_blank"}** — Cloud Consultant, Language Trainer & Lifelong Learner.

📍 **Find more content at [🏠 marcogrimaldi29.com](https://marcogrimaldi29.com){:target="_blank"}**

> The website is continuously updated and based on my personal study notes and experiences. If you have any feedback, suggestions, or corrections, feel free to [reach out](https://marcogrimaldi29.com/contact/){:target="_blank"}!

---

## 📈 Analytics

This site uses **[Umami](https://umami.is/)** for privacy-friendly analytics.

---

## ©️ Credits & Acknowledgements

The **[Just the Docs](https://github.com/just-the-docs/just-the-docs)** theme is used for a clean, documentation-style layout. Licensed under [MIT](https://opensource.org/license/MIT).

Created with the help of AI. Models used: several versions of **[Claude Sonnet](https://www.anthropic.com/claude/sonnet)** and **[Claude Opus](https://www.anthropic.com/claude/opus)**. The content has been reviewed and edited by the author for accuracy and clarity, but may contain errors. Always verify against the latest [Microsoft documentation](https://learn.microsoft.com/en-us/azure/).

> *Not affiliated with or endorsed by Microsoft.*