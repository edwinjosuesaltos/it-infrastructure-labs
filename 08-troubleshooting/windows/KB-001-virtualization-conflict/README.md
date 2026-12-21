# KB-001 — Windows Virtualization Conflict

**EDWIN.SN / Technical Knowledge Base**

| Field | Value |
| --- | --- |
| Category | Windows / Virtualization |
| Status | Historical case — revalidation required |
| Environment | Windows 11, VMware and nested virtualization labs |
| Risk | Security-sensitive configuration changes |

## 01 / Problem description

The original lab notes describe virtualization performance problems and unavailable hardware virtualization options while preparing a Windows host for virtual machines. The exact Windows build and VMware version were not recorded reliably.

## 02 / Root cause analysis

Hyper-V and virtualization-based security (VBS) can cause third-party hypervisors to use a Windows hypervisor compatibility backend. Depending on product version and configuration, this can affect performance or nested virtualization. Modern VMware and VirtualBox versions can coexist with Hyper-V in supported configurations. Firmware virtualization settings and software compatibility must also be checked. The original evidence does not establish a single confirmed root cause.

## 03 / Read-only diagnostics

Run in PowerShell (administrator where required):

```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber, HyperVisorPresent
Get-CimInstance -Namespace root/Microsoft/Windows/DeviceGuard -ClassName Win32_DeviceGuard | Select-Object VirtualizationBasedSecurityStatus, SecurityServicesConfigured, SecurityServicesRunning
Get-WindowsOptionalFeature -Online | Where-Object FeatureName -Match 'Hyper-V|VirtualMachinePlatform|HypervisorPlatform' | Select-Object FeatureName, State
msinfo32.exe
```

Check firmware VT-x/AMD-V support, hypervisor compatibility and guest nested virtualization requirements. Record baseline results before changes.

## 04 / Resolution strategy

1. Prefer supported hypervisor versions and configurations that retain Windows security protections.
2. Check firmware virtualization and guest processor settings against vendor documentation.
3. If nested virtualization remains incompatible, prefer a dedicated isolated lab host or Linux-based lab environment.
4. Treat changes to VBS or Hyper-V as a last resort on an authorized lab device only.

### Historical intervention

The original case used Microsoft's Device Guard and Credential Guard hardware readiness tool v3.6 with a disable operation and automatic restart. The screenshots are retained as historical evidence, not as a current executable procedure. Compatibility with current Windows builds and the exact outcome have not been independently verified.

## 05 / Security considerations

Disabling VBS, memory integrity (HVCI), or Credential Guard can weaken protection against kernel attacks and credential theft. Hypervisor changes can also disrupt WSL2, Windows Sandbox and other workloads. Do not apply this intervention to managed or production endpoints without authorization. Preserve recovery keys securely before firmware or boot changes. Do not bypass organizational policy.

## 06 / Rollback plan

Before any authorized change, record Windows optional features, VBS and Credential Guard policy, boot configuration and firmware settings. Restore the recorded settings using the supported Windows and vendor procedures, reboot and verify the original protections and dependent workloads. Firmware-locked policies may require a specific documented recovery procedure. A successful rollback was not recorded in the original case.

## 07 / Validation criteria

- [ ] Record Windows build and hypervisor version.
- [ ] Verify required security protections remain active or document approved exceptions.
- [ ] Start the intended VM and test nested virtualization if required.
- [ ] Compare performance against baseline.
- [ ] Verify rollback and dependent workloads.

## 08 / Visual evidence

See [historical screenshots](evidence/README.md). These document the original troubleshooting activity, not a newly validated fix.

## References

- [Microsoft — Virtualization-based security](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/oem-vbs)
- [Microsoft — Configure Credential Guard](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/configure)
- [EDWIN.SN](https://edwinsn.com)

[Knowledge base index](../../README.md) · [Repository home](../../../README.md)
