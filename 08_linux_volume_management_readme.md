# Linux Volume Management

## Disk Commands
```bash
lsblk
fdisk -l
blkid
mount
umount /dev/sdb1
```

## Partition Commands
```bash
fdisk /dev/sdb
mkfs.ext4 /dev/sdb1
```

## Mount Commands
```bash
mount /dev/sdb1 /mnt/data
df -h
```

## Notes
- `lsblk` → Show block devices
- `fdisk` → Manage partitions
- `mount` → Mount filesystem
- `mkfs` → Create filesystem
