# Azure Local Ranger

![Azure Local Ranger — Know your ground truth.](docs/assets/images/azurelocalranger-banner.svg)

[![Azure Local](https://img.shields.io/badge/Azure%20Local-azurelocal.cloud-0078D4?logo=microsoft-azure)](https://azurelocal.cloud)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Docs: MkDocs Material](https://img.shields.io/badge/docs-MkDocs%20Material-0f766e)](docs/index.md)
[![PowerShell: 7.x](https://img.shields.io/badge/PowerShell-7.x-3b82f6)](https://github.com/PowerShell/PowerShell)

Documentation: [azurelocal.cloud](https://azurelocal.cloud) | Solutions: [Azure Local Solutions](https://azurelocal.cloud)

> *Know your ground truth.*

Azure Local Ranger is a read-only discovery, documentation, audit, and reporting solution for Azure Local. It builds a manifest-first view of one deployment: the physical platform, the cluster fabric, hosted workloads, and the Azure resources that represent, manage, monitor, or extend that environment.

AzureLocalRanger `2.7.1` is the current release. Install from PSGallery or import from source while developing locally.

## What Ranger Covers

| Layer | What Ranger Covers |
|-------|-------------------|
| Physical platform | Nodes, hardware, firmware, BMC, NICs, disks, GPUs, TPM |
| Cluster and fabric | Cluster identity, quorum, fault domains, update posture, registration |
| Storage | S2D, pools, volumes, CSVs, storage health, QoS, and replication |
| Networking | Virtual switches, host vNICs, RDMA, ATC, SDN, DNS, proxy, and firewall posture |
| Workloads | VM inventory, placement, density, Arc VM overlays, and workload-family detection |
| Identity and security | AD or local identity, certificates, BitLocker, WDAC, Defender, and audit posture |
| Azure resources | Arc registration, resource bridge, custom locations, policy, monitoring, update, backup, and recovery |
| OEM and management | OEM tooling, WAC, SCVMM, SCOM, and operational agents |
| Operational state | Health, performance baseline, event patterns, and maintenance posture |

## Installation

```powershell
Install-Module AzureLocalRanger -Scope CurrentUser -Force
Import-Module AzureLocalRanger
Connect-AzAccount                 # once per session
```

## Prerequisites

Full checklist: [Prerequisites Guide](docs/prerequisites.md). Run `Test-AzureLocalRangerPrerequisites` to check the machine (add `-InstallPrerequisites` from an elevated session to install what is missing).

| Area | Requirement |
|---|---|
| PowerShell | PowerShell 7.0 or later (`PowerShellVersion = '7.0'`, `CompatiblePSEditions = Core`). Windows PowerShell 5.1 is not supported |
| Execution host | A Windows management workstation or jump box (Windows Server or Windows 10/11, including AVD multi-session). Not designed to run on a cluster node |
| Required modules | `Az.Accounts` 2.13.0 or later, `Az.Resources` 6.0.0 or later, `Az.KeyVault` 4.0.0 or later, `Az.ConnectedMachine` 0.7.0 or later (versions are the minimums the startup module check enforces) |
| Optional modules | `Az.StackHCI` 2.0.0+, `Az.ResourceGraph` 0.13.0+, `Az.Storage` (Azure Blob publishing), `Az.Advisor` (WAF Advisor recommendations), `PwshSpectreConsole` (progress display), RSAT ActiveDirectory (only for AD collection), GroupPolicy tools (GPO posture), Azure CLI (fallback when `useAzureCliFallback` is on) |
| Azure permissions | Reader on the subscription or resource group of the cluster; Key Vault secret read (`Key Vault Secrets User` or an access policy) when `keyvault://` credential references are used. `Test-RangerPermissions` audits RBAC and provider registration before a run |
| Cluster access | Local administrator or equivalent read access over WinRM to every node; Active Directory read for domain-joined environments |
| Network ports | TCP 5985/5986 (WinRM) to nodes; TCP 443 to Azure Resource Manager, Azure Arc, Key Vault and monitoring endpoints; TCP 389/636 to a domain controller for AD collection; TCP 443 to each BMC (Redfish) only when hardware discovery is enabled (BMC credentials required; Dell iDRAC is the supported Redfish path) |
| Credentials | Never stored in the config file. Use `keyvault://<vault>/<secret>` references, the runtime prompt, or an Azure managed identity. Azure auth methods: existing context, runtime prompt, service principal with a certificate, managed identity, device code, Azure CLI |
## Quick Start

Three ways to run Ranger, ranked. Pick the one that matches how thorough you want to be.

### Path 1 — Guided wizard (recommended for first runs)

```powershell
Invoke-AzureLocalRanger -Wizard
```

The wizard walks every question it needs (environment, cluster, Azure auth, optional BMC, output, scope), validates GUIDs inline, shows a review screen before anything runs, and saves a reusable YAML config for next time. Supports all six Azure auth methods: `existing-context`, runtime prompt, `service-principal`, `managed-identity`, `device-code`, and `azure-cli`.

### Path 2 — Config file + run

```powershell
New-AzureLocalRangerConfig -Path .\ranger.yml
# edit .\ranger.yml in your editor
Invoke-AzureLocalRanger -ConfigPath .\ranger.yml
```

Best for version-controlled configs, CI / scheduled runs, and team-standard deployments.

### Path 2b — The instance's infrastructure.yml (planning to discovery to day 2)

```powershell
# Discovery: the cluster, nodes, BMC endpoints and Azure scope come from the file
Invoke-AzureLocalRanger -InfrastructureFile .\infrastructure.yml

# Day 2: compare the run with the same file (the drift report; Ranger never writes to the file)
Compare-RangerDesign -ManifestPath .\manifest\audit-manifest.json -DesignPath .\infrastructure.yml
```

`infrastructure.yml` (schema 5) is the one environment file of the [azurelocal-toolkit variables registry](https://github.com/AzureLocal/azurelocal-toolkit/tree/main/config/variables); Ranger reads `cluster`, `nodes[]`, `azure`, `hardware.bmc` and the networking and storage sections it compares. It replaces the `variables.yml` companion file. A value in your Ranger config file or a parameter wins over the file. See [Design versus as-built](docs/reference/design-vs-as-built.md) for the key mapping.

### Path 3 — Parameters or zero-config

```powershell
# Minimum: 2 fields — Ranger lists HCI clusters in the subscription and picks one
Invoke-AzureLocalRanger -TenantId <guid> -SubscriptionId <guid>

# Named cluster: skip the selection prompt
Invoke-AzureLocalRanger -TenantId <guid> -SubscriptionId <guid> -ClusterName <name>

# Bare: prompts interactively for whatever is missing
Invoke-AzureLocalRanger
```

Fastest for ad-hoc runs. Azure Arc auto-discovery fills in the resource group, cluster FQDN, nodes, and AD domain.

Reports land under `C:\AzureLocalRanger\<environment>-<mode>-<timestamp>\` by default.

### For contributors — import from source

```powershell
git clone https://github.com/AzureLocal/azurelocal-ranger.git
Set-Location .\azurelocal-ranger
Import-Module .\AzureLocalRanger.psd1 -Force
```

## Where Ranger fits in the Azure Local tool chain

Ranger is the **day 2** tool: it reads a running cluster and says whether it still matches the design. It is read-only. After the deployment it is **compare-only**: the drift report is the output, and nothing is written back to `infrastructure.yml` or the registry.

```text
Surveyor (sizing handoff) -> Trailwright (infrastructure.yml) -> hardware discovery -> ZTP -> toolkit OS configuration, gate, ARM deploy -> Ranger (as-built, drift) -> Sonar / S2D Cartographer / Load Tools
```

| Direction | What | Name |
|---|---|---|
| In (design) | The environment file the whole chain shares | `infrastructure.yml` (schema 5) or its ranger cut. `-InfrastructureFile` on `Invoke-AzureLocalRanger`, `Test-RangerPermissions` and `Test-AzureLocalRangerPrerequisites` resolves the cluster, nodes, BMC endpoints and Azure scope; a value in your Ranger config file or a parameter wins. `Compare-RangerDesign -DesignPath` reads it as the design record |
| In (older files) | Trailwright schema 4 `infrastructure.yml`, the retired deploy automation `environment.yml` | Still read for one more release, with a warning |
| Out | The as-built record | `audit-manifest.json` and the HTML, Excel and Word reports under `C:\AzureLocalRanger\<environment>-<mode>-<timestamp>\`, and `as-built-snapshot.v1` |
| Out | The drift report | `design-comparison.json` and `design-comparison.html` from `Compare-RangerDesign` (`design-comparison.v1`: match, drift, missing, not captured, not comparable) |

The deployment tools write the file (Trailwright, the toolkit's discovery write-back); Ranger only reads it. The newest platform evidence Ranger collects was added in Azure Local 12.2609 and carries into Azure Local 12.2611, the current release (newest build checked: 12.2611.1004.12, OS 26100.34029, available 2026-12-10, per [Azure Local release information](https://learn.microsoft.com/azure/azure-local/release-information-23h2?view=azloc-2611)).

## Commands

| Command | Purpose |
|---|---|
| `Invoke-AzureLocalRanger` | Main entry point. Runs discovery, builds the manifest, and renders the requested outputs. Pass `-Wizard` for the guided first-run experience |
| `Invoke-RangerWizard` | Standalone wrapper around the same wizard — kept for script compatibility. New code should prefer `Invoke-AzureLocalRanger -Wizard` |
| `New-AzureLocalRangerConfig` | Generate an annotated YAML or JSON config scaffold |
| `Export-AzureLocalRangerReport` | Re-render reports and diagrams from a saved manifest without live access |
| `Test-AzureLocalRangerPrerequisites` | Validate the execution environment and optionally install missing prerequisites |
| `Test-RangerPermissions` | Dedicated pre-run RBAC and provider-registration audit (#202) |
| `Export-RangerWafConfig` / `Import-RangerWafConfig` | v2.0.0 (#226) hot-swap WAF rule config |
| `Compare-RangerDesign` / `ConvertTo-RangerAsBuiltSnapshot` | v2.7.0 compare the build with a design record; export `as-built-snapshot.v1` ([docs](docs/reference/design-vs-as-built.md)) |
| `-Redact` (on `Invoke-AzureLocalRanger`, `Export-AzureLocalRangerReport`, `Publish-RangerRun`) | v2.7.0 pseudonymise identifiers in every output format ([docs](docs/operator/redaction.md)) |

## Output Model

Ranger produces a normalized audit manifest first and generates all outputs from that cached data:

- HTML and Markdown narrative reports
- DOCX and PDF handoff reports
- XLSX delivery workbooks for inventories and findings
- SVG and draw.io diagrams
- a saved manifest and package index for offline re-rendering

## Start Here

| Audience | Start Here |
|----------|------------|
| Operators | [Prerequisites Guide](docs/prerequisites.md) |
| Operators | [Quick Start](docs/operator/quickstart.md) |
| Operators | [Command Reference](docs/operator/command-reference.md) |
| Everyone | [What Ranger Is](docs/what-ranger-is.md) |
| Everyone | [Ranger vs Scout](docs/ranger-vs-scout.md) |
| Everyone | [Scope Boundary](docs/scope-boundary.md) |
| Everyone | [Deployment Variants](docs/deployment-variants.md) |
| Architects and operators | [Architecture Overview](docs/architecture/system-overview.md) |
| Architects and operators | [Discovery Domain Pages](docs/discovery-domains/cluster-and-node.md) |
| Contributors | [Getting Started](docs/contributor/getting-started.md) |
| All | [Roadmap](docs/project/roadmap.md) |

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
