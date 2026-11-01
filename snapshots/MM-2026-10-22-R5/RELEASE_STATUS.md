# MM-2026-10-22-R5 — release-candidate snapshot

## Status

- Implementation and bug-fixing work: substantially complete for the tested scope
- Current pair: `GM_D19.html` + `PL_C23.html`
- Automated audit: 978 / 978 passed
- Manual coverage: macOS Chrome / Safari / Firefox and iPhone Safari major workflows passed
- iPad Safari and Microsoft Edge: explicitly skipped because no test environment was available; no pass/fail result
- Real quota exhaustion: not reproduced for safety; the real iPhone reported about 38.4 GiB available
- First-time-user observation and final approval: pending
- Formal distribution: still stopped until final approval

This directory is an archival release-candidate snapshot, not a declaration of final release approval.

## Excluded from GitHub snapshot

- Real-device screenshots and device-identifying evidence
- Temporary certificates, profiles and private keys
- Test-result ZIP archives
- Local server logs
- Real user data (none was used in the F88/F89 test flows)
