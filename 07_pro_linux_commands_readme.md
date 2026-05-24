# Pro Linux Commands AWK, GREP, FIND, SED

## GREP Commands
```bash
grep "hello" file.txt
grep -i "hello" file.txt
grep -r "hello" /var/log
grep -n "hello" file.txt
```

## FIND Commands
```bash
find /home -name "*.txt"
find / -user root
find / -group developers
find / -size +10M
```

## AWK Commands
```bash
awk '{print $1}' file.txt
awk '/error/ {print $0}' logs.txt
```

## SED Commands
```bash
sed 's/old/new/g' file.txt
sed -n '1,5p' file.txt
```

## Notes
- `grep` → Search text patterns
- `awk` → Text processing
- `sed` → Stream editing
- `find` → Search filesystem
