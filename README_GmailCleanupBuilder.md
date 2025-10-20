# Gmail Cleanup Script Builder

Standalone GUI for generating Google Apps Script code that bulk-moves unwanted Gmail threads to the Trash using safe filters and optional batching.

## Features
- Relative age filter (days) plus specific-date picker with before/after switch.
- Gmail filters for label, sender, subject, with confirmation guardrails.
- Batching controls to respect execution limits and reusable `cleanupInBatches` helper.
- Tooltips, quick guide, and calendar date picker for clarity.
- Packaged executable shows attribution for Sagar Sorathiya.

## Requirements
- Windows 10/11 (64-bit) with internet access.
- Google account with Gmail and Google Apps Script access.

## Installing & Launching
1. Download `GmailCleanupBuilder.exe` from the `dist/` folder.
2. Keep the executable in a writable directory (no admin rights needed).
3. Double-click to launch. Bypass SmartScreen by choosing “More info” → “Run anyway” if prompted.

## Using the Builder
1. **Select filters**:
   - Age in days (set to 0 to disable) or use **Select…** to pick a concrete date.
   - Optional label, sender, and subject filters; confirmations warn if you attempt a broad cleanup.
   - Combine multiple senders or subject phrases with Gmail OR syntax, e.g. `(alice@example.com OR bob@example.com)`.
2. Adjust batch size (10–500) depending on how aggressively you want to process threads.
3. Click **Generate Script** to preview the generated Apps Script.
4. Copy or save the script as a `.gs` file.

## Deploying the Apps Script
1. Open <https://script.google.com> and create a new project.
2. Paste the generated script and save it.
3. Run `cleanupAgedEmailThreads` once to authorize Gmail access.
4. Configure a time-driven trigger for `cleanupInBatches` (daily is common).
5. Monitor the **Executions** dashboard to confirm processing and watch for quota limits.

## Tips
- Start with conservative filters (label + sender) and dry-run the search in Gmail to confirm results.
- The script moves threads to Trash, keeping them recoverable for 30 days. Modify manually if you need permanent deletions.
- Re-run the builder whenever you want to change filters; re-deploying is as simple as replacing the Apps Script contents.

## Support & Credit
Created by [Sagar Sorathiya](https://github.com/sagarsorathiya). For assistance, open an issue or reach out through the project repository with details about your filters and environment.
