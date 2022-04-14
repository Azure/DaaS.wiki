DAAS has throttling mechanism in place to ensure that DaaS does not end up collecting too much data which might impact the disk space for your app :-
1. We keep only the last 10 DaaS sessions. Older DaaS sessions and their data (logs collected and reports generated) will be deleted. If more than 10 sessions are needed,  then the setting `MaxSessionsToKeep`can be increased (Please see below more on how and where to configure these)
2. Sessions older than the last 20 days are also deleted to save disk space. Can be overridden by `MaxSessionAgeInDays` setting.
3. We only allow a maximum of 6 DAAS Sessions to be collected via AutoHealing per day. This can be increased by increasing the `MaxSessionsPerDay `setting.
4. If we detect there is less than 85% of Free Disk space, then memory dump collector doesn't collect any dumps.

These are typically a result of loosely configured Auto-Heal rules. To check if you are running in to any of the limits imposed by DaaS throttling, you can check the Auto-heal history tab under the Auto-Heal tool in **Diagnose and Solve problems** blade for your app.

## Where to specify these settings and what are the default values ?
All these settings can be specified in the `PrivateSettings.json` file present under `d:\home\data\DaaS` folder.

```json
{
  "MaxSessionAgeInDays": 20,
  "MaxSessionsToKeep": 10,
  "MaxSessionsPerDay": 6,
  "MaxSessionCountThresholdPeriodInMinutes": 120,
  "MaxSessionCountInThresholdPeriod": 5,
}
```

> IMPORTANT NOTE - To ensure that the changes take effect, please restart the site from the Azure Portal.
