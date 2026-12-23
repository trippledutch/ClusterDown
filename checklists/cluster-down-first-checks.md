# Cluster down: the first checks

Run these from a node or a management server with cluster rights. They only read, apart from step 6, which writes log files on the nodes and copies them to the folder you choose.

1. **Are all nodes up?**

   ```powershell
   Get-ClusterNode | Format-Table Name, State, StatusInformation
   ```

2. **Is quorum healthy and the witness online?**

   ```powershell
   Get-ClusterQuorum
   Get-ClusterResource | Where-Object State -ne 'Online' | Format-Table Name, State, OwnerNode, ResourceType
   ```

3. **Are the Cluster Shared Volumes online, and is the redirected access expected?**

   ```powershell
   Get-ClusterSharedVolume
   Get-ClusterSharedVolumeState | Format-Table Name, Node, StateInfo, FileSystemRedirectedIOReason, BlockRedirectedIOReason
   ```

   ReFS on Storage Spaces Direct shows `FileSystemRedirected` with reason `FileSystemReFs`. That is by design. Other reasons deserve a look.

4. **On Storage Spaces Direct: are the disks healthy and is a repair running?**

   ```powershell
   Get-VirtualDisk | Format-Table FriendlyName, HealthStatus, OperationalStatus
   Get-PhysicalDisk | Where-Object HealthStatus -ne 'Healthy'
   Get-StorageJob
   ```

5. **What did every node log around the incident?** 1135: a node was removed from the cluster. 1177: quorum was lost. 5120: I/O to a Cluster Shared Volume was paused.

   ```powershell
   $start = (Get-Date).AddHours(-6)
   foreach ($node in (Get-ClusterNode).Name) {
       Get-WinEvent -ComputerName $node -FilterHashtable @{ LogName = 'System'; Id = 1135, 1177, 5120; StartTime = $start } -ErrorAction SilentlyContinue |
           Select-Object TimeCreated, MachineName, Id, Message
   }
   ```

   Sort the result by time and compare the nodes. The node that complains first is often not the node that has the problem.

6. **Save the cluster logs before they roll over.**

   ```powershell
   New-Item -ItemType Directory -Path C:\Temp\ClusterLogs -Force
   Get-ClusterLog -TimeSpan 360 -UseLocalTime -Destination C:\Temp\ClusterLogs
   ```

## Leave these alone for now

- `-FixQuorum` or `-ForceQuorum`, until you know why quorum was lost. Forcing it on the wrong side can split the cluster.
- The storage tests of `Test-Cluster` on a cluster in production. `Test-Cluster -Ignore Storage` leaves the disks alone.
- Restarting nodes to see whether it helps. It overwrites evidence.

[ClusterDown](https://clusterdown.com/en/) does this reading across all nodes at once and ranks what it finds.
