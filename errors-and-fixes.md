
## Errors and Corrections

### "Unit palworld.service has a bad unit file setting"

**Cause:** `systemctl daemon-reload` was not run after creating the unit file.
**Fix:**
```bash
sudo systemctl daemon-reload   
```

## Testing with Simulated Crash

Error Inactive (dead) startup

```bash
journalctl -u palworld --no-pager -n 30   

sudo -u steam /usr/games/steamcmd +login anonymous +app_update 2394010 validate +quit   

ls -l /home/steam/PalServer/PalServer.sh     
head -1 /home/steam/PalServer/PalServer.sh   
```



### Sentry 429 spam in logs

**Cause:** Unreal Engine crash reporter hitting Sentry rate limit on every startup.
**Fix:**
```bash
echo "0.0.0.0 o1291919.ingest.sentry.io" | sudo tee -a /etc/hosts   
```
