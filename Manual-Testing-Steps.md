# Manual Testing Steps
## Sponsorships
### Apps
- [ ] All expected apps should appear in the list 
- [ ] Balance should be correct for one of the apps

# How to deploy
```
cd /opt/sp
git pull
systemctl restart sp-gunicorn
```
# How to revert a deployment
```
git reset --hard 56b85359e143cac47ab381e04e94a766976bb924
systemctl restart sp-gunicorn
```
