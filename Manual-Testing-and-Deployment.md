# Manual Testing Steps
## Forward requests sent to /node to brightid node API
Sponsorship dashboard ui query `/node/` to access brightid node API and load apps available for assigning sponsorships.
To test the dashboard ui locally, you should define a reverse proxy to direct requests being sent to `/node/` on your server to `http://node.brightid.org/brightid/`. One possible way to do that is to put `ui` folder behind an nginx server and add the following lines under `server` block in the nginx server configuration file (e.g. `/etc/nginx/sites-enabled/default`).
```
location /node/ {
    proxy_pass http://test.brightid.org/brightid/;
}
```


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
