# VMware-to-Azure Virtual Machine Migration Architecture

> **Project case study:** Qualcomm — VMware vSphere to Microsoft Azure Virtual Machines  
> **Document type:** Infrastructure architecture and migration workflow  
> **Status:** Reference architecture / portfolio case study  
>
> **Accuracy note:** This document describes a representative enterprise migration pattern. Replace the assumptions, services, quantities, network ranges, tooling versions, and responsibilities with details you can personally verify before presenting this as the exact production design you worked on. Do not publish confidential company information, hostnames, IP addresses, diagrams, credentials, or internal procedures.

## 1. Executive summary

The project migrates selected workloads from an on-premises VMware vSphere environment to Azure Infrastructure as a Service (IaaS). The goal is to move virtual machines while maintaining application availability, security, network connectivity, operational visibility, and recoverability.

The migration is treated as a controlled lifecycle:

1. Discover and assess the VMware estate.
2. Build or validate the Azure landing zone.
3. Map application dependencies and migration waves.
4. Replicate VMware virtual machines to Azure.
5. Test migrated machines in an isolated network.
6. Execute production cutover and validate applications.
7. Optimize, secure, monitor, back up, and decommission source resources.

The migration strategy is selected per workload. A server may be rehosted with minimal changes, resized before migration, or scheduled for a later modernization effort.

## 2. Scope and assumptions

### In scope

- VMware vCenter / ESXi inventory and virtual machine discovery.
- Azure subscription, resource group, network, identity, and policy readiness.
- VM replication, test migration, cutover, and post-migration validation.
- DNS, routing, firewall, monitoring, backup, and operational handover.
- Migration tracking, change records, runbooks, and rollback planning.

### Assumptions to validate

- Source workloads run as virtual machines on VMware vSphere.
- Azure is the target IaaS platform.
- Azure Migrate is used for discovery, assessment, and migration orchestration where supported.
- Connectivity is provided through an approved site-to-site VPN or ExpressRoute design.
- Azure landing-zone controls, naming, tagging, security, and monitoring standards already exist or are delivered as a prerequisite.
- Application owners provide dependency, test, and acceptance criteria.

## 3. High-level architecture

```mermaid
flowchart LR
    subgraph DC["On-premises data center"]
      V["VMware vCenter / ESXi"]
      VM["Source virtual machines"]
      V --> VM
      AP["Application owners and dependency inventory"]
    end

    subgraph MIG["Migration management"]
      AM["Azure Migrate project"]
      APPL["Discovery and assessment"]
      REPL["Replication / migration orchestration"]
      AM --> APPL
      AM --> REPL
    end

    subgraph AZ["Microsoft Azure"]
      subgraph LAND["Azure landing zone"]
        SUB["Subscription and resource groups"]
        ID["Microsoft Entra ID / RBAC"]
        POL["Azure Policy and governance"]
        NET["Hub-spoke network, DNS, firewall"]
      end
      subgraph WORK["Workload resources"]
        VNET["Workload subnet"]
        AVM["Azure virtual machines"]
        DISK["Managed disks"]
        MON["Azure Monitor / Log Analytics"]
        BK["Azure Backup"]
        VNET --> AVM
        AVM --> DISK
        AVM --> MON
        AVM --> BK
      end
      SUB --> VNET
      ID --> AVM
      POL --> SUB
      NET --> VNET
    end

    VM --> REPL
    REPL --> AVM
    AP --> APPL
    APPL --> AM
```

### Architecture components

| Layer | Representative components | Purpose |
|---|---|---|
| Source platform | VMware vCenter, ESXi, source VMs, datastores | Hosts the workloads before migration |
| Discovery and assessment | Azure Migrate project and appliance, dependency analysis, assessment reports | Collects inventory, readiness, sizing, and dependency information |
| Migration | Azure Migrate: Server Migration / supported replication workflow | Replicates disks and coordinates test migration and cutover |
| Landing zone | Azure subscriptions, resource groups, policy, RBAC, tags | Provides governed target foundations |
| Network | Hub-spoke VNets, subnets, NSGs, Azure Firewall or approved NVA, VPN / ExpressRoute, DNS | Provides secure connectivity and name resolution |
| Compute and storage | Azure VMs, managed disks, availability options | Runs migrated workloads |
| Operations | Azure Monitor, Log Analytics, alerts, Azure Backup, Update Manager | Provides monitoring, backup, patching, and operational support |
| Documentation | CMDB / inventory, migration tracker, change records, runbooks, diagrams | Maintains traceability and operational readiness |

> Exact Azure Migrate capabilities and supported source/target combinations change. Confirm current Microsoft support matrices and the selected migration method before execution.

## 4. End-to-end migration workflow

### Phase 1 — Discover and inventory

1. Confirm business owner, technical owner, application, environment, criticality, and maintenance window for every VM.
2. Inventory vCPU, memory, disk capacity and utilization, operating system, IP configuration, DNS, installed services, and backup status.
3. Collect application dependencies: upstream/downstream servers, databases, file shares, authentication, certificates, scheduled jobs, and external integrations.
4. Identify special cases: clustered systems, appliances, unsupported operating systems, licensing constraints, static IP dependencies, and latency-sensitive workloads.
5. Reconcile the inventory with the CMDB and application-owner records.

**Deliverables:** source VM inventory, application dependency map, exclusions list, ownership matrix, and discovery findings.

### Phase 2 — Assess and plan

1. Create or use the approved Azure Migrate project.
2. Deploy and configure the discovery appliance according to Microsoft's current documentation and security requirements.
3. Discover VMware inventory and collect performance data for an agreed observation period.
4. Assess Azure readiness, VM sizing, disk requirements, target region, and estimated cost.
5. Group workloads into migration waves based on dependencies, business criticality, complexity, and change windows.
6. Select a migration strategy for each workload: rehost, rehost with resizing, or defer for remediation / modernization.
7. Define acceptance criteria and rollback triggers with application owners.

**Deliverables:** assessment report, right-sizing recommendations, wave plan, migration runbook, risk register, and cost estimate.

### Phase 3 — Prepare the Azure landing zone

1. Confirm subscription ownership, resource groups, region, quotas, and role assignments.
2. Establish approved VNet and subnet design, address-space non-overlap, routing, NSGs, firewall rules, and connectivity to on-premises networks.
3. Validate DNS forwarding, private DNS zones where required, and name-resolution paths in both directions.
4. Apply naming and tagging standards, for example:
   - Name: `prod-payments-vm-eastus-01`
   - Tags: `Environment`, `Application`, `Owner`, `CostCenter`, `ManagedBy`
5. Apply Azure Policy, Defender for Cloud configuration, least-privilege RBAC, and approved security baselines.
6. Configure monitoring, log collection, backup policy, patching ownership, and alert routing.
7. Validate connectivity from a representative test VM or approved test endpoint.

**Deliverables:** landing-zone readiness checklist, network diagram, firewall matrix, RBAC matrix, policy compliance evidence, and operational monitoring plan.

### Phase 4 — Replicate and test

1. Configure the selected Azure Migrate migration workflow for the VMware source.
2. Select the VM, target subscription/resource group/region, VNet/subnet, VM size, disk type, and availability settings.
3. Start replication and monitor initial synchronization and ongoing replication health.
4. Resolve replication errors before the planned test window.
5. Run a test migration into an isolated test network; do not connect a test copy to production systems in a way that creates duplicate identity, hostname, or IP conflicts.
6. Validate boot, OS health, disk visibility, time synchronization, agents, DNS, routes, firewall access, application services, and dependencies.
7. Obtain application-owner test evidence and sign-off.

**Deliverables:** replication status evidence, test-migration results, defect log, and test sign-off.

### Phase 5 — Production cutover

1. Obtain change approval and confirm the migration window.
2. Notify application owners, service desk, network, security, database, and operations teams.
3. Freeze or control application changes as agreed.
4. Quiesce application activity and perform final synchronization according to the approved runbook.
5. Execute the planned cutover and start the Azure VM.
6. Apply approved DNS, routing, firewall, load-balancer, and configuration changes.
7. Validate service health, authentication, transactions, integrations, scheduled tasks, and monitoring.
8. Obtain business acceptance before declaring the migration complete.

**Rollback:** define objective rollback triggers in advance. If critical validation fails within the agreed decision window, stop further changes and follow the approved recovery plan. The exact rollback method depends on whether the source VM has been shut down, whether writes have occurred on the target, and the replication product's supported failback capabilities. Never assume that simply powering on both copies is safe.

**Deliverables:** approved change record, cutover checklist, validation evidence, business sign-off, and rollback decision record.

### Phase 6 — Stabilize and decommission

1. Monitor availability, CPU, memory, disk latency, network, application response time, and event logs.
2. Compare actual utilization with the selected Azure VM size and adjust only through change control.
3. Confirm Azure Backup recovery points and perform a restore test according to policy.
4. Confirm patching, endpoint protection, vulnerability management, alert ownership, and support escalation.
5. Update CMDB, diagrams, asset inventory, DNS records, and service documentation.
6. Retain the VMware source for the approved rollback period; then decommission only after owner approval and retention checks.
7. Close migration tasks and record lessons learned.

## 5. Integration workflows

### A. VMware discovery to Azure Migrate

```mermaid
sequenceDiagram
    participant V as VMware vCenter
    participant A as Azure Migrate appliance
    participant M as Azure Migrate project
    participant E as Engineering team
    A->>V: Read inventory and performance data
    A->>M: Send discovery metadata securely
    M->>E: Present inventory and assessment
    E->>M: Review readiness, sizing and dependencies
    E->>E: Approve migration wave
```

The appliance's exact permissions, outbound connectivity, proxy support, and deployment prerequisites must follow the current Microsoft guide. Use a dedicated least-privilege account and approved network egress.

### B. Replication and cutover

```mermaid
sequenceDiagram
    participant S as VMware source VM
    participant R as Replication service
    participant T as Azure target VM
    participant O as Operations / app owner
    S->>R: Initial disk replication
    S->>R: Ongoing changed-block replication
    R->>T: Create isolated test instance
    O->>T: Run technical and application tests
    O->>R: Approve production cutover
    R->>T: Final sync and cutover
    O->>T: Validate and accept service
```

### C. Operational integration after migration

- **Identity:** domain join or approved identity integration, computer-object lifecycle, service accounts, privileged access, and RBAC.
- **DNS:** update records and validate forward/reverse lookup and conditional forwarding.
- **Network security:** approve required source/destination/port flows; avoid broad any-to-any rules.
- **Monitoring:** onboard Azure VM and application telemetry to Azure Monitor / Log Analytics or the enterprise monitoring platform.
- **Backup:** assign policy, verify recovery-point creation, and test restore.
- **Patch management:** define maintenance rings, exclusions, reboot coordination, and compliance reporting.
- **ITSM / CMDB:** update asset records, ownership, change and incident references, and support groups.

## 6. Security and governance controls

- Use least-privilege RBAC and time-bound privileged access where available.
- Use managed identities for Azure resource-to-resource authentication where supported.
- Protect secrets in an approved secret-management service; never place credentials in scripts or Git.
- Encrypt data at rest and in transit using approved platform capabilities.
- Restrict management ports; use Bastion, VPN, or approved privileged access paths rather than exposing RDP/SSH to the internet.
- Apply approved OS hardening, endpoint protection, vulnerability scanning, and patch baselines.
- Use Azure Policy to enforce required tags, allowed regions/SKUs, diagnostics, and security settings.
- Keep audit logs and change evidence according to company retention requirements.

## 7. Documentation and tooling set

| Activity | Example tool / artifact | Evidence to retain |
|---|---|---|
| Source inventory | VMware vCenter export, CMDB, approved scripts | VM inventory with owner and application |
| Discovery and assessment | Azure Migrate | Discovery status, readiness and sizing reports |
| Dependency mapping | Azure Migrate dependency analysis, application-owner workshops, diagrams | Dependency map and port/flow matrix |
| Architecture | diagrams.net (draw.io), Visio, Mermaid | Current-state and target-state diagrams |
| Network | IPAM, DNS records, firewall request system | Address plan, routes, DNS and firewall approvals |
| Migration execution | Azure Migrate, Azure portal / CLI where approved | Replication, test and cutover evidence |
| Change management | ServiceNow or enterprise ITSM | Approved change, implementation and rollback plan |
| Infrastructure configuration | Terraform / Bicep / approved templates, PowerShell | Reviewed IaC and deployment logs |
| Operations | Azure Monitor, Log Analytics, Backup, Update Manager | Dashboards, alerts, backup and patch evidence |
| Documentation | GitHub Markdown, Wiki, SharePoint / Confluence | Versioned runbooks and decision records |

Tools listed are representative options, not a claim that every tool was used on the project.

## 8. Sample migration wave tracker

| Wave | Workload group | Prerequisites | Test evidence | Cutover status |
|---|---|---|---|---|
| 0 | Pilot / non-production | Landing zone, connectivity, monitoring | Boot, network and application smoke tests | Planned |
| 1 | Low-dependency production | Owner approval, backup, DNS and firewall | Application owner sign-off | Planned |
| 2 | Multi-tier application group | Dependency sequencing, database coordination | End-to-end transaction tests | Planned |
| 3 | Critical / complex workloads | Special design, resilience and rollback review | Formal business acceptance | Planned |

## 9. Operational acceptance checklist

- [ ] VM boots successfully and has the approved size and disks.
- [ ] Hostname, domain membership, time sync, DNS, and IP configuration are correct.
- [ ] Required routes and firewall flows are approved and tested.
- [ ] Application and dependent services are healthy.
- [ ] Authentication, authorization, and service accounts work.
- [ ] Monitoring, logs, and alert routing are active.
- [ ] Backup policy is assigned and a restore test is scheduled or complete.
- [ ] Patch and vulnerability-management ownership is assigned.
- [ ] CMDB, diagrams, runbooks, and support contacts are updated.
- [ ] Application owner has accepted the service.
- [ ] Source-retention and decommission approvals are recorded.

## 10. Suggested GitHub repository layout

```text
qualcomm-vmware-to-azure-migration/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── migration-runbook.md
│   ├── landing-zone-checklist.md
│   ├── network-and-firewall-matrix.md
│   ├── test-plan.md
│   ├── rollback-plan.md
│   └── operations-handover.md
├── diagrams/
│   ├── source-to-target.mmd
│   └── migration-sequence.mmd
├── templates/
│   ├── vm-inventory.csv
│   ├── migration-wave-tracker.csv
│   └── application-validation-checklist.md
└── decisions/
    └── ADR-001-migration-strategy.md
```

## 11. Interview explanation

“I worked on an enterprise infrastructure migration involving VMware virtual machines moving to Azure IaaS. The work required more than creating Azure VMs: we needed to understand the source estate, application dependencies, target sizing, network and identity requirements, and operational controls. The migration lifecycle included discovery and assessment, landing-zone readiness, wave planning, replication, isolated test migration, production cutover, validation, and post-migration stabilization. Key integration areas were DNS, routing, firewall rules, identity, monitoring, backup, patching, and CMDB updates. I would explain my exact contribution by separating the tasks I personally executed from the activities owned by the cloud, network, application, and security teams.”

## 12. References

- Microsoft Learn — Azure Migrate: https://learn.microsoft.com/azure/migrate/
- Microsoft Learn — VMware migration with Azure Migrate: https://learn.microsoft.com/azure/migrate/tutorial-migrate-vmware
- Microsoft Cloud Adoption Framework — Azure landing zones: https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/
- Microsoft Learn — Azure Monitor: https://learn.microsoft.com/azure/azure-monitor/
- Microsoft Learn — Azure Backup: https://learn.microsoft.com/azure/backup/

Review current documentation before implementation because service capabilities and portal workflows can change.
