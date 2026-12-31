# What each clinic role should be allowed to do

**Plan only — these permissions are not configured yet.**

I want to deny access unless the job requires it. These are proposed rules, not actual account settings.

| Role | Appointments | Made-up patient demographics | Made-up clinical notes | System administration |
| --- | --- | --- | --- | --- |
| Secretary | Create and update assigned appointments | Only what's needed | No | No |
| Aide | View assigned appointments | Only what's needed | No unless the job requires it | No |
| Therapist | View assigned appointments | Assigned patients only | Assigned patients only | No |
| IT support | No routine access | No routine access | No routine access | Separate admin account with necessary permissions |

WS01 will be the secretary's computer. That does not mean I have set up AD or database permissions for it yet. I need to decide exactly where these permissions will be enforced, how exceptions are handled, how I log access and which test accounts I will use.
