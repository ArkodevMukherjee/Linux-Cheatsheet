# Users and Groups Management in Linux

## User Commands
```bash
useradd username
passwd username
id username
su - username
logout
userdel username
usermod -l newname oldname
```

## Group Commands
```bash
groupadd developers
groupdel developers
groups username
gpasswd -a user group
gpasswd -d user group
```

## Sudo Commands
```bash
visudo
sudo useradd test
```

## Wheel Group
```bash
grep wheel /etc/group
gpasswd -a user wheel
```

## Notes
- `useradd` → Create user
- `passwd` → Set password
- `groupadd` → Create group
- `gpasswd` → Manage group members
