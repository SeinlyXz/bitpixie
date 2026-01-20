# AMD VI IOMMU Error Fix for PXE Booting

## Problem
AMD systems may fail during PXE booting with AMD VI errors related to IOMMU (Input-Output Memory Management Unit).

## Solution
The following kernel parameters have been added to the GRUB configuration to resolve this issue:

- `iommu=soft` - Uses software IOMMU instead of hardware IOMMU
- `amd_iommu=off` - Completely disables AMD IOMMU functionality
- `nomodeset` - Prevents kernel mode setting for graphics drivers (helps with some boot issues)

## Configuration Location
The fix has been applied to: `pxe/tftp/grub/grub.cfg`

## Alternative Parameters
If the above doesn't work, try these alternatives:

1. **Partial IOMMU disable:**
   - `iommu=pt` (passthrough mode)
   - `amd_iommu=on iommu=pt`

2. **Full IOMMU disable with interrupt remapping:**
   - `amd_iommu=off intremap=off`

3. **For specific AMD Ryzen systems:**
   - `idle=nomwait amd_iommu=on iommu=pt`

## Testing
After modifying the configuration:
1. Restart the PXE server: `./start-pxe.sh eth0`
2. Attempt PXE boot on the affected AMD system
3. Monitor boot messages for any remaining IOMMU errors

## Rollback
To restore original configuration, remove the added parameters from the `linux` line in grub.cfg.