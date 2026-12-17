# Create Systemd Service with Cron-Driven Restart

Inside /etc/systemd/system/palworld.service
```
[Unit]

Description=Palworld Dedicated Server

After=network-online.target

[Service]

User=steam

WorkingDirectory=/working/palworld/directory

ExecStartPre=/usr/games/steamcmd +login anonymous +app_update 2394010 validate +quit

ExecStart=/wherever/palserver.sh/currently/is

Restart=always

RestartSec=10

[Install]

WantedBy-multi-user.target
```
Adding a cron entry for this service.
```
crontab -e (as steam user)

0 4 * * * /usr/bin/sudo systemctl restart palworld
```
(After doing this you should restart the systemctl daemon , I orignially forgot to do this causing a few errors that will be documented later.)



# Backup Script
```
#!/bin/bash

BACKUP_DIR="/home/steam/backups"  (where you want your backups to be saved to)

SERVER_DIR="/home/steam/PalServer" (Working Server directory containing the PalServer.sh)

DATE=$(date +%F)

mkdir -p "$BACKUP_DIR"

# Stop server

sudo systemctl stop palworld

# Tar the entire Pal/Saved tree (world + config)

tar -czf "$BACKUP_DIR/palworld-$DATE.tar.gz" -C "$SERVER_DIR" Pal/Saved

# Delete backups older than 3 days
find "$BACKUP_DIR" -name "palworld-*.tar.gz" -mtime +3 -delete

# Start server again

sudo systemctl start palworld   
```
After this is saved under whatever name you prefer run

chmod +x /wherever/you/created/this/script.sh

Adding this Entry into cron
```
crontab -e (as steam user)

0 4 * * * /wherever/the/backup/script-is.sh
```
Again reloading Daemon will allow it act correctly.




# Testing the backup script
```
running /wherever/backup/script-is.sh

#confirming the Archive exists

ls -lh /home/steam/backups/palworld-$(date +%F).tar.gz

tar -tzf /home/steam/backups/palworld-$(date +%F).tar.gz | head   
```
# Testing Retention
```
touch -d "4 days ago" /home/steam/backups/palworld-fake.tar.gz

ls /home/steam/backups/   (Should show before)

/home/steam/palworld-backup.sh

ls /home/steam/backups/    (Should show after)
```

# Crash Recovery
```
sudo systemctl stop palworld   # simulate a crash

sleep 15

systemctl status palworld      # should be "active (running)"   
```

# Verify a Restore
```
mkdir /tmp/restore-test

tar -xzf /home/steam/backups/palworld-$(date +%F).tar.gz -C /tmp/restore-test

ls /tmp/restore-test/Pal/Saved/SaveGames/   
```











































































