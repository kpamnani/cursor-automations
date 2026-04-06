# QA Automation Triage Report — 2026-04-06

## Run Summary
- **Triggered:** Monday Apr 6, 2026 (cron: weekly)
- **Project:** SATHREE
- **Open Sprints:** SA 26.07: Sprint Gusteau, SA 26.06: Sprint Fifi

## Tickets Scanned: 5

| Ticket | Type | Summary | Result | Reason |
|--------|------|---------|--------|--------|
| SATHREE-42036 | Bug | Profile: User not interactive after Admin Approve IDV | **ELIGIBLE** | No existing QA Task |
| SATHREE-42035 | Bug | Payments declined - email not passed | **ELIGIBLE** | No existing QA Task |
| SATHREE-41883 | Bug | Wrong Read receipt for Standard attractive users | SKIP | Already has QA Task (SATHREE-41913) |
| SATHREE-41872 | Bug | Quick Profile View unable to scroll on mobile | SKIP | Already has QA Task (SATHREE-41914) |
| SATHREE-41795 | Improvement | Profile Auto-Approval Criteria additions | SKIP | Already has QA Task (SATHREE-41912) |

## QA Tasks Created: 2

| QA Task | Source Ticket | Summary |
|---------|--------------|---------|
| SATHREE-42047 | SATHREE-42036 | QA Automation: Add coverage for SATHREE-42036 - Profile status restoration after IDV approval for suspended users |
| SATHREE-42048 | SATHREE-42035 | QA Automation: Add coverage for SATHREE-42035 - Payment email parameter fallback for card payments |

## Details

### SATHREE-42047 (for SATHREE-42036)
- **Scenarios:** 2 (simple)
- **Testing Approach:** API/Integration test
- **Key Focus:** Verify `is_searchable` and `can_interact` profile fields are correctly restored after IDV approval removes suspension

### SATHREE-42048 (for SATHREE-42035)
- **Scenarios:** 3 (medium)
- **Testing Approach:** API/Integration test
- **Key Focus:** Verify billing email fallback from profile email when email parameter is missing from card payment requests
