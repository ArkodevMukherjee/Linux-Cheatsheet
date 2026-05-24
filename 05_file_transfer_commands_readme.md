# File Transfer Commands

## SCP Commands
```bash
scp file.txt user@server:/home/user/
scp -r folder user@server:/home/user/
```

## RSYNC Commands
```bash
rsync -av source/ destination/
rsync -avz file.txt user@server:/backup/
```

## WGET & CURL
```bash
wget https://example.com/file.zip
curl -O https://example.com/file.zip
```

## Notes
- `scp` → Secure file transfer
- `rsync` → Fast incremental sync
- `wget` → Download files
- `curl` → Transfer data via URLs
