# Advanced Linux Commands For DevOps

## Process Management
```bash
ps aux
top
htop
kill PID
kill -9 PID
jobs
bg
fg
```

## Disk Usage
```bash
df -h
du -sh *
```

## Package Management
```bash
yum install nginx
apt install nginx
rpm -ivh package.rpm
```

## Compression Commands
```bash
tar -cvf backup.tar folder/
tar -xvf backup.tar
tar -czvf backup.tar.gz folder/
tar -xzvf backup.tar.gz
```

## Service Management
```bash
systemctl start nginx
systemctl stop nginx
systemctl restart nginx
systemctl status nginx
```

## Notes
- `top` → Monitor processes
- `df -h` → Show disk usage
- `tar` → Archive/compress files
- `systemctl` → Manage services
