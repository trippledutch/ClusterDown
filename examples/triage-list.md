# Example of a triage list

This example is made up. It shows the form of the result; names, values and times do not come from a real cluster.

**Cluster:** DEMO-CL01, four nodes, Storage Spaces Direct
**Incident window:** 14 October, 01:00 to 07:00

| # | Severity | Signal | Measured value | Node | Time |
| --- | --- | --- | --- | --- | --- |
| 1 | Critical | Cluster lost quorum | Event 1177 | DEMO-N1 | 02:14:37 |
| 2 | High | Witness unreachable | File share witness offline on 4 of 4 nodes | all | 02:11:05 |
| 3 | High | Node removed from the cluster | Event 1135, 3 times | DEMO-N3 | 02:13:52 |
| 4 | Medium | Network driver differs between nodes | 1 of 4 nodes on another version | DEMO-N3 | at measurement |
| 5 | Medium | Windows updates behind | More than 3 months | DEMO-N3, DEMO-N4 | at measurement |

**Signals found in total:** 11
**Could not be read:** System log on DEMO-N2 before 01:40, because the log had rolled over

## How to read it

The list says where to look first. Here the witness was gone before a node dropped out, so the witness and the network of DEMO-N3 come first. The list does not say why the witness became unreachable. That takes a reconstruction across all nodes, which is what a Root cause analysis does.

Want to see real report pages? The [ClusterTriage portal demo](https://portal.clustertriage.com/demo/request/) is a read-only view of two clusters from a fictional company.
