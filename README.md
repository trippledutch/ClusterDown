# ClusterDown

**Free, read-only triage for a failing Hyper-V, HCI or Azure Local cluster.**

![ClusterDown: free cluster triage](images/clusterdown.png)

One PowerShell script reads your cluster configuration and the event channels of every node around the incident. You get the triage list: the five heaviest signals, sorted by severity, each with the measured value, the node and the time.

**[Request the script at clusterdown.com](https://clusterdown.com/en/)**

This repository holds the documentation, an example of the result and checklists you can use without the script. The script itself comes from the ClusterTriage portal, together with its instructions.

## When to use it

- A node dropped out of the cluster, or keeps doing so
- Quorum was lost or the witness is unreachable
- A Cluster Shared Volume went offline or runs in redirected mode
- A Storage Spaces Direct repair does not finish
- Live migration fails, or VMs freeze
- The cluster went down during patching or an Azure Local update

It covers Windows Server failover clusters with Hyper-V, Azure Stack HCI and Azure Local, on SAN (iSCSI or Fibre Channel), SMB3, Storage Spaces Direct or local storage.

## How it works

1. **Request the script.** One short form at [clusterdown.com](https://clusterdown.com/en/). You download it straight away.
2. **Run it** from a management server or a cluster node. It shows its plan first and asks one yes-or-no question.
3. **Open the triage list.** The encrypted zip is uploaded to your ClusterTriage portal. Without Internet access you upload it yourself.
4. **Decide what comes next.** When the list points at a real problem, you can order a Root cause analysis from there.

See [an example of the triage list](examples/triage-list.md).

## What the script does on your cluster

- It reads. It changes no cluster settings, moves no roles and restarts nothing.
- It is plain PowerShell, so you can read it before you run it.
- When a PowerShell module is missing, it asks before installing anything.
- It checks its own output for values that look like credentials before it writes the zip.
- `Get-ClusterLog` writes its `cluster.log` files on the nodes, as it always does.
- A copy of the zip stays in the temp folder on your management server.
- With `-NoUpload` the result stays local.

The portal is hosted in the EU under the GDPR. Data is stored encrypted and kept separate per customer, and on request all of it is deleted.

## Next to the tools you already have

| Tool | What it gives you |
| --- | --- |
| `Get-ClusterLog` | The full debug log of each node |
| `Test-Cluster` | Whether the configuration is supported as it is now |
| Failover Cluster Manager, Event Viewer | Current state and events, per node or cluster |
| ClusterDown | The five heaviest signals across all nodes, ranked, with value, node and time |

Triage sorts the signals. Finding the cause is the step after it.

## Checklists

- [Cluster down: the first checks](checklists/cluster-down-first-checks.md)
- [Check a cluster after patching](checklists/after-patching.md)

## Verify your download

SHA-256 checksums of every script package are published at [clustertriage.com/checksums](https://clustertriage.com/checksums/).

## Who makes this

ClusterDown is part of [ClusterTriage](https://clustertriage.com/en/), the independent assessment of Hyper-V, HCI and Azure Local clusters. It is run by Hans Vredevoort, Microsoft MVP for Failover Clustering from 2008 to 2018 and co-author of *Microsoft Private Cloud Computing* (Sybex, 2012).

Questions or a correction to a checklist? Open an issue. Please leave out logs, names and addresses from your own environment.
