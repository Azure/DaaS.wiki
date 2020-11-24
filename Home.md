## What is DaaS ?
DaaS (**D**iagnostics **A**s **A** **S**ervice) is a pre-installed site extension installed on Azure App Service Windows instances. It is installed in `%ProgramFiles(x86)%\SiteExtensions\DAAS` folder on the instances serving your web apps and it provides API's that are used by the Diagnose and Solve portal to run different Diagnostic tools like CLR Profiler, CPU Monitoring, Memory Dumps, Java Flight Recorder traces etc. 

There are two parts to DaaS :-
1. The DaaS Site Extension - The DAAS Site extension serves requests to all the DAAS API invoked via Diagnose and Solve Portal.
2. DaaSRunner Web Job - The DaasRunner webjob helps in collecting data on each instance where your app is running. On the first request to the DaaS site extension, this webjob is created.

## Known Issues
For DaaS to work smoothly, all the below requirements must be met. The Diagnose and Solve Portal 
- The Site should be running on a **Dedicated** SKU
- Since DaasRunner is a continuous web job, the **[Always On](https://docs.microsoft.com/en-us/azure/azure-functions/functions-scale#always-on)** option for the app should be enabled
-  [Local Cache](https://docs.microsoft.com/en-us/azure/app-service/overview-local-cache) should be turned OFF. With local cache enabled, you cannot invoke the Diagnostic Tools via Autohealing and you will see inconsistent experience when using the diagnostic tools even manually. The current workaround is to either disable Local Cache or switch to [Run your app from a Zip Package](https://docs.microsoft.com/en-us/azure/app-service/deploy-run-package).

## Identifying the current DaaS version
You can check the latest version by going to `D:\Program Files (x86)\SiteExtensions\DaaS` folder from the KUDU console for the web app.

## Why does the DaasRunner webjob keep coming back ?
The DaaS webjob is installed each time the DaaS site extension is started (whenever the `Application_Start `method of the DaaS site extension is called). If you deleted the DaaS webjob, it is possible that the web job will get re-created if you visit the **Diagnose and Solve** blade for your app because **Diagnose and Solve Portal** keeps calling the DaaS site extension periodically to check for new diagnostic sessions. It should be noted that the DaaSRunner webjob is mostly sitting idle and doing nothing. Only when a diagnostic session (like CPU Monitoring session) or a manual data collection session (like Profiler, Memory dump etc.) is invoked, the DaasRunner wakes up and starts collecting data required by that session so it is totally harmless to leave the DaasRunner Webjob in a running state.  