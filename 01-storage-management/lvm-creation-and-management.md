# Logical Volume Management (LVM)

## Objective

To create, configure, manage and extend logical
volumes on a RHEL virtual machine.

## Lab Environment

- Operating System: RHEL
- Virtualization: VMware Workstation
- Storage Management: LVM
- Filesystem: XFS

## Architecture Diagram

![LVM Architecture](./LVM-architecture.png.png)

## 1. Pre-implementation Checks

```bash
cat /etc/os-release
uname -r
uptime
lsblk
df -hT
pvs
vgs
lvs
```

Verify that the additional disk is unused before
performing any storage operations.

## 2. Create a Physical Volume

```bash
pvcreate /dev/sda
```

Purpose: Initializes the physical disk for LVM.

Verification:

```bash
pvs
```

## 3. Create a Volume Group

```bash
vgcreate newgroup /dev/sda
```

Purpose: Creates a storage pool using the
physical volume.

Verification:

```bash
vgs
```

## 4. Create a Logical Volume

```bash
lvcreate -n newpart -L 2G newgroup
```

Purpose: Creates a 2 GiB logical volume.

Verification:

```bash
lvs
```

## 5. Create a Filesystem

```bash
mkfs.xfs /dev/newgroup/newpart
```

Alternatively, for an EXT4 filesystem:

```bash
mkfs.ext4 /dev/newgroup/newpart
```

Note: Choose only one filesystem.
Formatting destroys existing filesystem data.

## 6. Mount the Logical Volume

```bash
mkdir -p /temp
mount /dev/newgroup/newpart /temp
```

Verification:

```bash
df -hT /temp
findmnt /temp
```

## 7. Configure a Bind Mount

```bash
mkdir -p /backup
mount --bind /temp /backup
```

Purpose: Access the same filesystem content
through another directory.

Verification:

```bash
findmnt /backup
```

## 8. Configure Persistent Mounts

Edit the /etc/fstab file:

```bash
vi /etc/fstab
```

Add the following entries for XFS:

```text
/dev/newgroup/newpart /temp xfs defaults 0 0
/temp /backup none bind 0 0
```

Verification:

```bash
findmnt --verify
systemctl daemon-reload
mount -a
```

## 9. Extend the Volume Group

Add an unused additional disk.

```bash
pvcreate /dev/sdb
vgextend newgroup /dev/sdb
```

Verification:

```bash
pvs
vgs
```

## 10. Extend the Logical Volume

```bash
lvextend -r -L +1G /dev/newgroup/newpart
```

Purpose: Increases the logical volume and its
filesystem size by 1 GiB.

Verification:

```bash
lvs
df -hT /temp
```

## 11. Allocate Remaining Free Storage

```bash
lvextend -r -l +100%FREE /dev/newgroup/newpart
```

Purpose: Allocates all remaining free space
in the volume group to the logical volume.

## 12. Final Verification

```bash
lsblk
pvs
vgs
lvs
df -hT
findmnt /temp
findmnt /backup
```

## Real-world Applications

- Resolving filesystem capacity issues.
- Dynamic storage expansion.
- Storage provisioning for application servers.
- Persistent filesystem management.
- Storage expansion with minimal disruption.

## Key Learnings

- Physical and logical storage architecture.
- LVM provisioning and management.
- XFS and EXT4 filesystems.
- Persistent mounts and bind mounts.
- Dynamic storage expansion.
