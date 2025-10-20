# Gmail Cleanup Builder

A streamlined desktop tool that crafts Google Apps Script code to triage Gmail threads and move them to the Trash safely.

## Download
- [Download the latest build](https://github.com/sagarsorathiya/GmailCleanupBuilder/blob/main/GmailCleanupBuilder.exe) (Windows 64-bit)

## Core Features
- Filter by age in days or a specific date (before/after) with a calendar picker.
- Optional label, sender, and subject filters; supports multiple values with Gmail OR syntax.
- Batch execution helper to respect Apps Script time limits.
- Tooltips, confirmations, and a quick guide embedded in the app.

## Quick Start
1. Launch the executable and configure the cleanup filters.
2. Use `(alice@example.com OR promos@example.com)` style filters for multiple senders.
3. Generate the Apps Script and paste it into <https://script.google.com/>.
4. Run `cleanupAgedEmailThreads` once, then create a scheduled trigger for `cleanupInBatches`.
5. Monitor the Apps Script **Executions** dashboard to confirm results and adjust filters as needed.

## Support & Credit
Created by [Sagar Sorathiya](https://github.com/sagarsorathiya). Report issues or request enhancements via the [GitHub repository](https://github.com/sagarsorathiya/GmailCleanupBuilder).
