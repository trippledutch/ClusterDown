# Check a Hyper-V, HCI or Azure Local cluster after patching

These checks only read, so you can run them on a cluster in production. Run them before the maintenance window too, and keep both results: the difference is what you want to see.

1. **All nodes back, none left paused**

   ```powershell
   Get-ClusterNode | Format-Table Name, State, DrainStatus
   ```

2. **Every resource online**

   ```powershell
   Get-ClusterResource | Where-Object State -ne 'Online'
   ```

3. **Same operating system build on every node**

   ```powershell
   Invoke-Command -ComputerName (Get-ClusterNode).Name {
       $v = Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion'
       "$($v.CurrentBuild).$($v.UBR)"
   } | Select-Object PSComputerName, @{ n = 'Build'; e = { "$_" } }
   ```

4. **Same network drivers on every node**

   ```powershell
   Invoke-Command -ComputerName (Get-ClusterNode).Name { Get-NetAdapter -Physical } |
       Sort-Object InterfaceDescription, PSComputerName |
       Format-Table PSComputerName, Name, InterfaceDescription, DriverVersion, LinkSpeed
   ```

5. **Storage repaired, before you start the next node**

   ```powershell
   Get-StorageJob
   Get-VirtualDisk | Format-Table FriendlyName, HealthStatus, OperationalStatus
   ```

6. **Volumes with the same access as before, and spread over the nodes**

   ```powershell
   Get-ClusterSharedVolumeState | Format-Table Name, Node, StateInfo
   Get-ClusterSharedVolume | Group-Object OwnerNode | Format-Table Name, Count
   ```

   A volume formatted with ReFS on Storage Spaces Direct shows file system redirected access. That is by design, so compare with the state before the update.

7. **VMs spread over the nodes**

   ```powershell
   Get-ClusterGroup | Where-Object GroupType -eq 'VirtualMachine' | Group-Object OwnerNode | Format-Table Name, Count
   ```

8. **What Cluster-Aware Updating reported**

   ```powershell
   Get-CauReport -Last -Detailed
   ```

Do the numbers differ between nodes? Then the cluster may run fine today and still behave differently at the next failover. More background: [Cluster-Aware Updating: runbook and audit scripts](https://clustertriage.com/en/blog/cluster-aware-updating-runbook-audit-trail/).

To have the whole configuration measured and judged, on your own cluster, start with a [free measurement](https://portal.clustertriage.com/signup/).
