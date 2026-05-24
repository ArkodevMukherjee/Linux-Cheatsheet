# Linux Networking Commands

## IP Commands
```bash
ip a
ifconfig
hostname
ping google.com
```

## NMCLI Commands
```bash
nmcli con show
nmcli con show --active
nmcli dev status
nmcli con up citynet
nmcli con down citynet
```

## Network Troubleshooting
```bash
netstat -tulnp
ss -tulnp
traceroute google.com
dig google.com
```

## Notes
- `ip a` → Show IP addresses
- `ping` → Test connectivity
- `ss` → Show socket statistics
- `nmcli` → Manage network connections
