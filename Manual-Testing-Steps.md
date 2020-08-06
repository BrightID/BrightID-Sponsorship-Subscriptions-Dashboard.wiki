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
git reset --hard $COMMIT_ID
systemctl restart sp-gunicorn
```
