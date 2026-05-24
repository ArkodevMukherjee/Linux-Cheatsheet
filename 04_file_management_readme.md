# File Management In Linux

## File Permissions
```bash
ls -l
chmod 755 file.sh
chmod u+r file.txt
chmod g+rw file.txt
chmod o-r file.txt
```

## Ownership Commands
```bash
chown user file.txt
chgrp developers file.txt
```

## ACL Commands
```bash
getfacl file.txt
setfacl -m u:user:rwx file.txt
setfacl -x u:user file.txt
```

## File Search
```bash
find /home -name file.txt
find / -perm -4000
find / -size +10M
```

## Notes
- `chmod` → Change permissions
- `chown` → Change owner
- `setfacl` → Set ACL permissions
- `find` → Search files/directories
