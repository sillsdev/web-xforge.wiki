# Need for AVX
SF uses MongoDB. MongoDB [requires](https://www.mongodb.com/docs/manual/administration/production-notes/#platform-support-notes) AVX in the CPU.

If AVX is not enabled, or perhaps also by other CPU-level requirements not being met, then you may [1](https://www.mongodb.com/community/forums/t/mongodb-community-5-0-12-illegal-instruction-core-dumped-ubuntu-20-04-5-lts/204332) [2](https://www.mongodb.com/community/forums/search?q=status%3D4%2FILL) see
```bash
$ mongod --version
Illegal instruction
```
or
```bash
$ systemctl status mongod.service
...
code=killed, signal=4/ILL
```

Running SF may produce output such as
```bash
$ dotnet run
... web-xforge/src/SIL.XForge.Scripture/bin/Debug/net8.0/RealtimeServer/node_modules/mongodb/lib/sdam/topology.js:292
                const timeoutError = new error_1.MongoServerSelectionError(`Server selection timed out after ${serverSelectionTimeoutMS} ms`, this.description);
                                     ^
MongoServerSelectionError: connect ECONNREFUSED 127.0.0.1:27017
    at Timeout._onTimeout
```

You can check if AVX is enabled by running the following in a virtual guest or on your host.
```bash
lscpu | grep avx
```
If available, it should give a `Flags:` line with a number of items, including "avx" and "avx2". If not available, there will be no output.

Check for references to AVX and Hyper-V in your VirtualBox log:

1. Launch VirtualBox Manager.
2. Right-click the vagrant machine in the list and choose **Show Log**. Log Viewer opens.
3. Press Ctrl+F and search for `AVX Support`. The value should be "1 (1)".
4. Search for `AVX2`. The value may be "1 (1)".
5. Search for `Hyper-V` to see if there are any problems with Hyper-V being active.

# Enabling AVX

It could be that you need to enable AVX in your computer's ([[BIOS|Enable-virtualization#get-into-computer-biosuefi]]). Reboot and open up your computer's BIOS/UEFI setup. Look for a setting to enable AVX.

In Windows, Hyper-V can interfere with AVX in VirtualBox. This [article](https://learn.microsoft.com/en-us/troubleshoot/windows-client/application-management/virtualization-apps-not-work-with-hyper-v) discusses the problem.
To disable Hyper-V in the host Windows machine, you can run the following in an administrative command prompt and then reboot your host.
```
Disable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-Hypervisor
bcdedit /set hypervisorlaunchtype off
```
There may be additional benefit by running commands: (?)
```
Disable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-All
Disable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform
Disable-WindowsOptionalFeature -Online -FeatureName HypervisorPlatform
Disable-WindowsOptionalFeature -Online -FeatureName Windows-Hypervisor-Platform
Disable-WindowsOptionalFeature -Online -FeatureName Containers   
```

The [article](https://learn.microsoft.com/en-us/troubleshoot/windows-client/application-management/virtualization-apps-not-work-with-hyper-v) also directs to disable [Credential Guard](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/configure) and [Memory Integrity](https://learn.microsoft.com/en-us/windows/security/hardware-security/enable-virtualization-based-protection-of-code-integrity). The following command might be helpful toward that end:  (?)
```
Set-ItemProperty -Path "HKLM:\System\CurrentControlSet\Control\DeviceGuard" -Name "EnableVirtualizationBasedSecurity" -Value 0
Set-ItemProperty -Path "HKLM:\System\CurrentControlSet\Control\DeviceGuard" -Name "RequirePlatformSecurityFeatures" -Value 0   
```