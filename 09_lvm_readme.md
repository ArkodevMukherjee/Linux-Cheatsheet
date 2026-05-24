# LVM (Logical Volume Manager) In Linux

## Physical Volume Commands
```bash
pvcreate /dev/sdb1
pvdisplay
```

## Volume Group Commands
```bash
vgcreate myvg /dev/sdb1
vgdisplay
```

## Logical Volume Commands
```bash
lvcreate -L 5G -n mylv myvg
lvdisplay
```

## Resize LVM
```bash
lvextend -L +2G /dev/myvg/mylv
resize2fs /dev/myvg/mylv
```

## Notes
- `pvcreate` → Create physical volume
- `vgcreate` → Create volume group
- `lvcreate` → Create logical volume
- `lvextend` → Extend logical volume
