# Azure FinOps: Architectural Cost Audit, Budget Remediation & Environment Lifecycle Management

## 📌 Project Overview
This project showcases production-ready **Cloud Financial Operations (FinOps)**, proactive governance, and cost optimization strategies within Microsoft Azure. Following a routine cost-analysis sweep of a sandbox lab environment, a significant spending anomaly was identified, diagnosed, and remediated. This case study demonstrates how to aggressively manage cloud spend, enforce strict budget safety nets, and implement ephemeral infrastructure lifecycle management to eliminate "cloud sprawl."

---

## 🔍 Phase 1: Anomaly Detection & Resource Analysis
During a cost-monitoring audit of the active subscription, the tenant registered an unexpected baseline cost acceleration. 

*   **Total Subscription Spent**: $30.57  
*   **Primary Cost Driver**: `central-firewall` (Azure Firewall) generating **$29.73** of the total accumulation.
*   **Impact Metric**: A single security asset accounted for **97.2%** of the entire environment's financial footprint.

### Cost Analysis Dashboard Baseline
![Azure Cost Dashboard](./images/cost-dashboard-anomaly.png)

### Architectural Post-Mortem
While enterprise-grade firewalls offer critical packet filtering, their static, hourly base runtime fees make them highly cost-prohibitive for non-production sandboxes when left unmanaged. Leaving this resource active would completely deplete available cloud credits prematurely without delivering equivalent business utility.

---

## 🛠️ Phase 2: Remediative Actions & Scripted De-allocation
To mitigate the cost leak immediately without destroying the downstream network topology or security configurations, the firewall resource state was modified programmatically.

### Programmatic State Toggling via Azure CLI
The runtime billing metrics were frozen by spinning down the firewall instance using the Azure Command-Line Interface (CLI):
```bash
az network firewall stop --name central-firewall --resource-group prod-rg
```


---

## 🛡️ Phase 3: Proactive Governance & Budget Alerting
To prevent future architectural cost overruns, a strict subscription-wide financial tripwire policy was established using **Azure Cost Management + Billing**.

*   **Target Monthly Budget Threshold**: $35.00
*   **Alert Configuration**: Reactive trigger set at **80% ($28.00)** of actual monthly spend.
*   **Notification Vector**: Automated SMTP alerting routed directly to the systems administrator to initiate manual or automated remediation if breached.

### Budget Strategy Implementation
![Azure Budget Configuration](./images/budget-alert-remediation.png)

---

## 🤖 Phase 4: Sandbox Automation (Compute Optimization)
To guarantee that virtual machine infrastructure (such as `spoke-web-vm-02`) does not leak remaining tenant credits while developers or engineers are offline, an automated compute scheduling policy was applied.

### Automated Shutdown Implementation
Using **Azure Resource Schedules**, the virtual compute assets inside the workspace are restricted by a hard-stop policy:

*   **Scheduled Event**: Compute Auto-Shutdown
*   **Execution Cadence**: 19:00 UTC Daily
*   **Policy Outcome**: Ensures that even if an administrator fails to manually de-allocate virtual machines after a laboratory session, the tenant automatically drops to a zero-cost idle state overnight.

---

## 🛑 Phase 5: Complete Environment Tear-Down & Lifecycle Management
Once the necessary analytical data, system configurations, and dashboard screenshots were captured for portfolio documentation, the entire infrastructure footprint was completely decommissioned.

### Complete Footprint Deletion
Instead of manually purging individual component dependencies (which risks leaving behind "zombie" billing items like orphan public IPs or managed storage disks), the entire parent Resource Group was targeted for absolute destruction:
```bash
az group delete --name prod-rg --yes --no-wait
```

### Strategic Benefits
* **Absolute Cost Containment**: Immediate termination of the hourly billing run-rate across all child dependencies.
* **Ephemeral Infrastructure Mastery**: Demonstrates an understanding of spinning environments up on-demand for isolated testing and cleanly executing lifecycle tear-downs to optimize cloud efficiency.

---

## 🧠 Core Engineering
*   **Azure Cost Management + Billing**: Navigating data granules, scoping cost allocation, and isolating resource-level spend spikes.
*   **Cloud FinOps Frameworks**: Matching resource runtime profiles to exact environment utility tiers to maximize cost efficiency.
*   **Infrastructure Governance**: Structuring operational cost thresholds, building spending alerts, and configuring system-wide tripwires.
*   **Azure CLI Administration**: Executing resource management tasks programmatically to scale, suspend, or terminate environments.
