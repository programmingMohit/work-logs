## Monthly Summary — November 2026

### Highlights
- **Fixed the audit-lite stuck-submission problem and shipped the fixes.** I traced the Punthai stuck reports to an attachment upload that kept looping (#2189). Fixes for stranded upload rows (#2194), the upload kill loop (#2196) and the orphan sweep (#2197) went out in `v2.18.0-ota.20261111`, which reached 100% rollout on 11-13. Reports that completed were also showing as stuck, so `submitV2` now sends its own server-side PostHog event (`api-reports` #404). By 11-25 the outbox failure rate was about 0.16% against 0.57% on legacy, with the outbox carrying about 38% of submissions.
- **Built Pulse calibration end to end in `ai`:**
  - push registration, live and offline cards, Devices view, and submit fixes so calibrations post once (#1050–#1080)
  - PostHog feature flags in the app (#1196)
  - the two-part walk replacing the 5-spot walk (#1253, about 4.1k lines removed)
  - two iOS fixes for leaving the Pulse Wi-Fi (#1272, #1274)
  - the redesigned Get Online / Device Setup screens (#1302, #1310, #1315)
  - registering a router to an org by its PLS code (#1317)
- **Ran release QA for audit-lite milestone 51 (`v2.18.0-ota.20261111`).** Decided which scenarios the lab-blr device lab could run, ran them on Android and iOS, triaged the "Worth a dev look" findings into Fizzy cards, and ran the staged rollout from 10% to 100%. Maestro also showed a likely fresh-install photo-upload blocker.
- **Cleared a run of audit-lite bugs late in the month:** Fizzy 3523, 3524, 3549, 3550, 3563 and 3564. 3564 also needed a new submitter-only status endpoint in `api-reports` (#427). The CS-reported questionnaire save failure was fixed in `api-questionnaires` #287 and `admin-lite` #405, both deployed the same day.
- **Set `assist-web` up properly.** Moved it to a private GitHub repo, added CI that deploys `master`, a rollback workflow and an AI reviewer. Then shipped UI work (chat polish, connectors page, reply action bar, live admin monitor) and sent the session user to Hermes (#11) so about $133 of web-session usage can be traced to a person.

### By Repository
- **`ai`:** Pulse calibration (push, cards, walk sets, iOS Wi-Fi leave, Get Online redesign, register by PLS code), PostHog flags, Pulse observability (#1271), version bump to 1.2.0, a non-interactive EAS env pull, and 19 PR reviews (proposal A1, walk sets, Audio Monitoring billing, live walk events and others). 28 commits. +5,093 / -184 on days with only `ai` work, plus some of the +5,538 / -4,265 from 11-02 and 11-10, which were shared with `audit-lite`.
- **`audit-lite`:** Upload pipeline hardening (re-drive loop, stranded rows, kill-loop cap, orphan sweep), submit observability, Cancel and Cancel & Resubmit behind a flag, Submit Again on a failed row, mock network errors, a 720p selfie cap, launch-mode analytics, and fixes for Fizzy 3523, 3524, 3549, 3550, 3563 and 3564. 35 commits. Lines can't be split out: they're inside the shared 11-02/11-10 totals and the +1,762 / -125 for 11-25.
- **`assist-web`:** GitHub repo, CI deploy and rollback, AI review, master sync, UI polish, connectors redesign, tool-step labels, team picker, `/admin/monitor`, reply action bar, and Hermes user attribution. 0 commits in the local data (14 PRs). No line data.
- **`api-reports`:** server-side `report_submission_server_accepted` event (#404) and the submitter-only submission-status endpoint (#427). 1 commit. No line data.
- **`api-questionnaires`:** returns 400 instead of 404 when the auto-assignee isn't in the department (#287), deployed. 1 commit. Lines are inside the 11-25 total.
- **`admin-lite`:** shows the server's validation message when a questionnaire save fails (#405). 1 commit. Lines are inside the 11-25 total.
- **`compass`:** AI Pulse calibration docs after the Get Online redesign (#192). 1 commit. No line data.
- **`claude-skills`:** Testlab treats relay-powered phones as paused but reservable (#68–#70). 0 commits. No line data.

### Stats
- Days worked: 17 (18 days logged; 11-24 was an India holiday with no work recorded)
- Total commits: 67 (some are push heads, because commit messages were missing on 11-03, 11-11, 11-13, 11-16 and 11-26)
- Total lines: +12,393 / -4,574 (from only 8 days; the other days had no line stats, so this undercounts)
- PRs authored (66):
  - `ai`: [#1050](https://github.com/Nimbly-Technologies/ai/pull/1050) [#1054](https://github.com/Nimbly-Technologies/ai/pull/1054) [#1072](https://github.com/Nimbly-Technologies/ai/pull/1072) [#1075](https://github.com/Nimbly-Technologies/ai/pull/1075) [#1077](https://github.com/Nimbly-Technologies/ai/pull/1077) [#1080](https://github.com/Nimbly-Technologies/ai/pull/1080) [#1094](https://github.com/Nimbly-Technologies/ai/pull/1094) [#1135](https://github.com/Nimbly-Technologies/ai/pull/1135) [#1196](https://github.com/Nimbly-Technologies/ai/pull/1196) [#1197](https://github.com/Nimbly-Technologies/ai/pull/1197) [#1201](https://github.com/Nimbly-Technologies/ai/pull/1201) [#1226](https://github.com/Nimbly-Technologies/ai/pull/1226) [#1253](https://github.com/Nimbly-Technologies/ai/pull/1253) [#1271](https://github.com/Nimbly-Technologies/ai/pull/1271) [#1272](https://github.com/Nimbly-Technologies/ai/pull/1272) [#1274](https://github.com/Nimbly-Technologies/ai/pull/1274) [#1289](https://github.com/Nimbly-Technologies/ai/pull/1289) [#1302](https://github.com/Nimbly-Technologies/ai/pull/1302) [#1310](https://github.com/Nimbly-Technologies/ai/pull/1310) [#1311](https://github.com/Nimbly-Technologies/ai/pull/1311) [#1315](https://github.com/Nimbly-Technologies/ai/pull/1315) [#1317](https://github.com/Nimbly-Technologies/ai/pull/1317) [#1318](https://github.com/Nimbly-Technologies/ai/pull/1318) [#1320](https://github.com/Nimbly-Technologies/ai/pull/1320)
  - `audit-lite`: [#2189](https://github.com/Nimbly-Technologies/audit-lite/pull/2189) [#2190](https://github.com/Nimbly-Technologies/audit-lite/pull/2190) [#2191](https://github.com/Nimbly-Technologies/audit-lite/pull/2191) [#2193](https://github.com/Nimbly-Technologies/audit-lite/pull/2193) [#2194](https://github.com/Nimbly-Technologies/audit-lite/pull/2194) [#2196](https://github.com/Nimbly-Technologies/audit-lite/pull/2196) [#2197](https://github.com/Nimbly-Technologies/audit-lite/pull/2197) [#2222](https://github.com/Nimbly-Technologies/audit-lite/pull/2222) [#2229](https://github.com/Nimbly-Technologies/audit-lite/pull/2229) [#2235](https://github.com/Nimbly-Technologies/audit-lite/pull/2235) [#2270](https://github.com/Nimbly-Technologies/audit-lite/pull/2270) [#2307](https://github.com/Nimbly-Technologies/audit-lite/pull/2307) [#2309](https://github.com/Nimbly-Technologies/audit-lite/pull/2309) [#2325](https://github.com/Nimbly-Technologies/audit-lite/pull/2325) [#2326](https://github.com/Nimbly-Technologies/audit-lite/pull/2326) [#2327](https://github.com/Nimbly-Technologies/audit-lite/pull/2327) [#2331](https://github.com/Nimbly-Technologies/audit-lite/pull/2331) [#2332](https://github.com/Nimbly-Technologies/audit-lite/pull/2332) [#2342](https://github.com/Nimbly-Technologies/audit-lite/pull/2342) [#2343](https://github.com/Nimbly-Technologies/audit-lite/pull/2343)
  - `assist-web`: [#1](https://github.com/Nimbly-Technologies/assist-web/pull/1) [#2](https://github.com/Nimbly-Technologies/assist-web/pull/2) [#3](https://github.com/Nimbly-Technologies/assist-web/pull/3) [#4](https://github.com/Nimbly-Technologies/assist-web/pull/4) [#5](https://github.com/Nimbly-Technologies/assist-web/pull/5) [#6](https://github.com/Nimbly-Technologies/assist-web/pull/6) [#7](https://github.com/Nimbly-Technologies/assist-web/pull/7) [#11](https://github.com/Nimbly-Technologies/assist-web/pull/11) [#15](https://github.com/Nimbly-Technologies/assist-web/pull/15) [#16](https://github.com/Nimbly-Technologies/assist-web/pull/16) [#17](https://github.com/Nimbly-Technologies/assist-web/pull/17) [#18](https://github.com/Nimbly-Technologies/assist-web/pull/18) [#19](https://github.com/Nimbly-Technologies/assist-web/pull/19) [#20](https://github.com/Nimbly-Technologies/assist-web/pull/20)
  - `api-reports`: [#404](https://github.com/Nimbly-Technologies/api-reports/pull/404) [#427](https://github.com/Nimbly-Technologies/api-reports/pull/427)
  - `claude-skills`: [#68](https://github.com/Nimbly-Technologies/claude-skills/pull/68) [#69](https://github.com/Nimbly-Technologies/claude-skills/pull/69) [#70](https://github.com/Nimbly-Technologies/claude-skills/pull/70)
  - `compass`: [#192](https://github.com/Nimbly-Technologies/compass/pull/192) · `api-questionnaires`: [#287](https://github.com/Nimbly-Technologies/api-questionnaires/pull/287) · `admin-lite`: [#405](https://github.com/Nimbly-Technologies/admin-lite/pull/405)
- PRs reviewed (19):
  - `ai`: [#1134](https://github.com/Nimbly-Technologies/ai/pull/1134) [#1138](https://github.com/Nimbly-Technologies/ai/pull/1138) [#1139](https://github.com/Nimbly-Technologies/ai/pull/1139) [#1140](https://github.com/Nimbly-Technologies/ai/pull/1140) [#1141](https://github.com/Nimbly-Technologies/ai/pull/1141) [#1153](https://github.com/Nimbly-Technologies/ai/pull/1153) [#1157](https://github.com/Nimbly-Technologies/ai/pull/1157) [#1161](https://github.com/Nimbly-Technologies/ai/pull/1161) [#1166](https://github.com/Nimbly-Technologies/ai/pull/1166) [#1167](https://github.com/Nimbly-Technologies/ai/pull/1167) [#1168](https://github.com/Nimbly-Technologies/ai/pull/1168) [#1175](https://github.com/Nimbly-Technologies/ai/pull/1175) [#1221](https://github.com/Nimbly-Technologies/ai/pull/1221) [#1321](https://github.com/Nimbly-Technologies/ai/pull/1321) [#1322](https://github.com/Nimbly-Technologies/ai/pull/1322) [#1345](https://github.com/Nimbly-Technologies/ai/pull/1345) [#1378](https://github.com/Nimbly-Technologies/ai/pull/1378) [#1456](https://github.com/Nimbly-Technologies/ai/pull/1456)
  - `api-reports`: [#415](https://github.com/Nimbly-Technologies/api-reports/pull/415)

### In Progress
- **`audit-lite` PRs waiting on review or testing:**
  - #2325, #2326, #2327, #2331 and #2332 are waiting for review.
  - #2342 (3550) still needs device testing.
  - #2343 (3563) phone testing is blocked: every lab-blr and lab-jkt phone was offline on 11-27.
  - After #2331 testing, turn the outbox back on for the test org.
- **Earlier PRs the logs never confirmed as merged:** `audit-lite` #2190, #2193 (flagged; needs a rollout plan), #2235, #2270, #2307 and #2309; `assist-web` #15–#20. #2235 also has a Submit Again re-test that the 11-16 standup marked as a blocker.
- **Echo Vision 1.2.0 store release (#1311):** blocked because this Google account has no Play Console access to the Nimbly Echo app. #1271 (observability) needs `SENTRY_DSN` and `POSTHOG_API_KEY` set before it's turned on. #1302, #1310 and #1317 were last seen waiting to merge.
- **Outbox stuck reports (card 1776):**
  - Recover the 2 reports stuck for under 24 h, then add the other 9 to the ledger.
  - Confirm whether JD Sport Grand Batam Mall is the active store that isn't being audited.
  - The force-stop retry-cap fix needs migration 0010.
- **Root causes still open:**
  - The v2.18.0 fresh-install photo-upload failure (suspects were #2196 and #2197); no later log says it was resolved.
  - The prod Firebase Hosting outage (looks like a Google policy enforcement, not yet confirmed with Google).
- **Pulse:**
  - FZ-2998: the offline alert (push or email) isn't built.
  - FZ-3118: still needs an iPhone check of the OTA.
  - Placeholder walk copy needs designer sign-off.
  - Walk-id ownership with Andi (Fizzy 3073) wasn't settled in the logs.
- **`assist-web` #11:** needs the matching Hermes change (`_handle_create_session` reading `body.user`) deployed first.
- **Ops follow-ups:**
  - Port Sentry alerts to self-hosted and fix the `prod`/`production` environment mismatch.
  - Grant the Release Engineer role access to `#app-release-alerts`.
  - Rerun the cut-off STB research.
  - The November release-notes email is drafted but not sent, and the 20 Nov update was never announced.
- **Security leftovers:**
  - Move the two plaintext API keys out of `~/.zshrc`.
  - Rotate the test-account password that appears in Claude Code session history.
  - An org owner needs to check for a leftover Bitrise GitHub App.
  - The api-reports submission-status lookup isn't scoped by org or site access; a security card was requested.

**How the stats were counted:**
- **Commits:** I counted every SHA in the logs, including push heads that had no commit message.
- **Lines:** only 8 of the 18 days had line stats, and several of those days covered more than one repo. Lines per repo are approximate, and the monthly total is a floor.
- **Days worked:** I didn't count 11-24, since it was a holiday with only a DSM on the calendar.