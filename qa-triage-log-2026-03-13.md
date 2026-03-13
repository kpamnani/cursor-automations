# QA Automation Triage Log — 2026-03-13

## Run Details
- **Triggered:** 2026-03-13T04:09:14.180Z (cron: weekly Monday 01:00 UTC)
- **Project:** SATHREE
- **Sprint:** SA 26.05: Sprint Ercole (active)
- **Assigned to:** Kamna Pamnani (5ebb473eddd45f0b946a2017)

## JQL Query
```
project = SATHREE
AND issuetype in (Bug, Improvement)
AND sprint in openSprints()
AND labels not in (spec, specification, no-qa, MobileAppRelated, DevRelated, DBRelated, exitreasons)
ORDER BY created DESC
```

## Results Summary
- **Tickets found:** 3
- **Skipped:** 0
- **QA Tasks created:** 3

## Tickets Processed

| Source Key | Type | Summary | Status | QA Task Created | Link |
|---|---|---|---|---|---|
| SATHREE-41758 | Bug | Users not joining via BUC Campaign still seeing BUC popup | Closed | SATHREE-41853 | Relates |
| SATHREE-41605 | Bug | Vision Events not reflecting current screen and action during Onboarding (IPCF) | Testing | SATHREE-41854 | Relates |
| SATHREE-37480 | Improvement | Google SSO popup card blocks UI elements during Sign Up | Closed (Won't Do) | SATHREE-41855 | Relates |

## QA Tasks Created

### SATHREE-41853
- **Summary:** QA Automation: Add coverage for SATHREE-41758 - BUC popup shown to non-campaign users
- **Complexity:** Medium (3-4 scenarios)
- **Focus:** Cookie lifecycle, campaign validation, sign-up flow E2E

### SATHREE-41854
- **Summary:** QA Automation: Add coverage for SATHREE-41605 - Vysion events during IPCF onboarding
- **Complexity:** Complex (5+ scenarios)
- **Focus:** Network intercept for Vysion event payloads, step-by-step onboarding validation

### SATHREE-41855
- **Summary:** QA Automation: Add coverage for SATHREE-37480 - Google SSO popup blocking UI during Sign Up
- **Complexity:** Simple (1-2 scenarios)
- **Focus:** SSO button accessibility on desktop sign-up (mobile is browser-controlled limitation)
