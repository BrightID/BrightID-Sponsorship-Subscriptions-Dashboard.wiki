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
### Connecting Metamask
- [ ] Metamask login/connect should pop up when page is loaded
- [ ] The value of `Inactive Balance` and `Active Balance` should be changed from `_` (underline) to `0` or bigger numbers (when you have active/inactive subscriptions) after Metamask account is connected to the dashboard
### Purchase Subscriptions
- [ ] Editing the `Subs` value should result in updating the `DAI` value based on the subs price in the dashboard main page
- [ ] `INSUFFICIENT DAI BALANCE` should be shown if you don't have enough dai shown in `DAI` field
- [ ] `Purchage` button should be disabled and enabled after selecting the `I have read and agree to the privacy policy and terms of use` checkbox
- [ ] Having dai, users should be able to purchage subscriptions and see their `Inactive Balance` increased in the dashboard main page 
### Activate Subscriptions
- [ ] Inactive subs balance should automatically be loaded into `Subs` field
- [ ] `Activate` button should be disabled and enabled after selecting the `I have read and agree to the privacy policy and terms of use` checkbox
- [ ] Having inactive subs, users should be able to activate them (or part of them) and see their `Inactive Balance` decreased and `Active Balance` increased in the dashboard main page
### Claim Sponsorships from Subscriptions
- [ ] `Claim` button should be disabled and enabled after selecting the `I have read and agree to the privacy policy and terms of use` checkbox
- [ ] Having active subs, users should be able to claim sponsorships and see their sponsorships balance increased in the dashboard main page
### Assign Sponsorships
- [ ] All expected apps should appear in the list
- [ ] Selecting one of the apps and clicking the `Balance` should display `Total Assigned` and `You Assigned` values correctly
- [ ] Having sponsorships, users should be able to assign sponsorships to one of the apps and see the `Total Assigned` and `You Assigned` balance increased after transaction mined, by clicking on `Balance`
### Check App Balance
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
