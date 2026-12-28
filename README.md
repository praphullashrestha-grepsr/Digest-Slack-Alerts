# Digest Monitor

A Google Apps Script that reads Grepsr digest emails from your Gmail and posts one Slack table of the reports that need attention, at the times your team picks.

## Update to the December 2026 version

For teams already using Digest Monitor. New teams can skip to [Setup](#setup).

**What's new**

* A **Remark** column in Slack says what is wrong and for how long, for example "0 data count · day 3".
* A **Zero Data Rules** tab in your sheet lists reports where 0 data is fine, and for how many days.

**Before you start**

* Use the Google account that runs your alerts, and stay at least 15 minutes away from your next alert time.
* In Apps Script, search your current code for `ALERT_TIMES` (Ctrl+F). If it is not there, your team has the old 10:30 version: follow **Upgrading from the old 10:30 version** under [Setup](#setup), then continue from step 5 here.

**Steps**

1. **Back up.** Open your team's Google Sheet, then **Extensions > Apps Script**. Copy all the code into a text file and keep it.
2. **Note your settings.** In that code, find `ignoredProjects`, `reportTimezone`, `ignoredSections` and `PROJECT_OWNERS`, and write down your team's values. Pasting the new code replaces them.
3. **Paste the new code.** Open [`Code.gs`](Code.gs) on GitHub and click **Copy raw file**. In Apps Script, select everything (Ctrl+A), paste and save (Ctrl+S).
4. **Put your settings back.** Enter the values from step 2 and save again.
5. **Create the new tab.** Run **refreshDigestSheet**. It posts nothing to Slack. If Google asks for permission, allow it. Your sheet now starts with a **Zero Data Rules** tab.
6. **Add your rules (optional).** In that tab, pick a project, pick a report and type the days allowed at 0. See [Reports where 0 data is fine](#reports-where-0-data-is-fine).
7. **Check.** Run **previewPlannedAlert**. The log shows the next alert without posting it. "Nothing needs attention" is fine.

Your Script Properties and alert times stay as they are, and you don't need to run **setupMonitoring**.

**After the next alert, check that**

* the Slack table has four columns: Project, Report, Status and Remark
* Status shows only the colored dot
* reports within their Zero Data Rules limit are not in the alert

On the first day, most remarks have no "new" or day count yet. That starts the next day.

**If something looks wrong,** paste your backup over the code and save. The extra tabs do no harm.

## What the alert looks like

| Project | Report | Status | Remark |
|---|---|---|---|
| Acme (weekly) | Store list | 🔴 | 0 data count · day 8 |
| Beta | Reviews | 🟡 | 412 records, usually 980 · new |
| Beta | Prices | ⏳ | Still running |

🔴 act now (0 data count, failed run, failed QA rules, failed child process) · 🟡 worth a look (count or fill rate alert, long run) · ⏳ still running

Remark says what is wrong and for how long. **new** means the report got this color today, **day 3** means it has had it since two days ago. The count comes from the daily tabs in the sheet, so keep the last 35 days of them. It starts the day after you install this version.

Each alert covers the digests since the previous one. Nothing is posted if nothing needs attention. Every digest is also logged to a daily tab in the sheet.

## Setup

Use the Google account that receives the digest emails.

1. In a new Google Sheet, open **Extensions > Apps Script**, paste `Code.gs` and save.
2. Invite the bot to your Slack channel (`/invite @[bot name]`) and copy the channel's **Channel ID** (click the channel name, it's at the bottom).
3. In **Project Settings > Script Properties**, add:

   | Property | Example |
   |---|---|
   | `SLACK_BOT_TOKEN` | `xoxb-...` (ask [owner]) |
   | `SLACK_CHANNEL_ID` | `C0123ABCD9` (several allowed, comma separated) |
   | `ALERT_TIMES` | `10:00, 13:00, 16:00` or `10am, 1pm, 4pm` |

4. Run **setupMonitoring** and allow the permissions. The log shows the booked runs.

**Upgrading from the old 10:30 version:** delete all triggers in the **Triggers** page, note your team's changes in `CONFIG`, paste the new `Code.gs`, put your changes back, add `ALERT_TIMES` (keep the other properties, including `LAST_ALERT_STATE`), then run **setupMonitoring**.

## Alert times

Don't add triggers by hand. `setupMonitoring` books one trigger per time in `ALERT_TIMES`, and each run books the next day's, weekends included. To change times, edit `ALERT_TIMES` and run **setupMonitoring** again. Don't delete the `runScheduledAlert` triggers; those are the bookings.

## Reports where 0 data is fine

Some reports have no data on most days. List them in the **Zero Data Rules** tab, the first tab of the sheet, so they alert only after too many days at 0. The tab appears after the first run, or right away if you run **refreshDigestSheet**.

1. Pick the **Project**.
2. Pick the **Report**.
3. Type the **Days allowed at 0**, for example 7.

The gray columns show when the report last had data and what the rule is doing. With 7, the report stays quiet for 7 days at 0 and alerts from day 8 until data returns. A failed run still alerts. To remove a rule, clear its three cells. Weekly and monthly digests are listed as separate projects. Leave the hidden **Report List** tab in place; the dropdowns use it.

## Functions

| Function | Use |
|---|---|
| `setupMonitoring` | Start or repair the schedule, or apply new `ALERT_TIMES` |
| `previewPlannedAlert` | Show the next alert in the log without posting |
| `postAlertThreadNow` | Post the alert now (try a test channel first) |
| `checkReportLinks` | List recent reports with no link |
| `testSlackBot` | Check the bot can post in your channels |
| `checkWeeklyAndMonthlyDigests` | Check weekly and monthly digests can be read |
| `refreshDigestSheet` | Update the sheet tabs, including **Zero Data Rules**, without posting |
| `resetWindowTo` | Re-post a past period (edit the date inside first) |
| `testLatestDigest`, `testDailySummarySheet` | Debugging |

## Customizing

In `CONFIG` at the top of `Code.gs`:

* `ignoredProjects`: projects to skip, written as in the digest subject
* `reportTimezone`: change if your team isn't on Nepal time
* `ignoredSections`: digest sections that never alert

Below it, `PROJECT_OWNERS` tags a person next to their project (project name and Slack member ID).

## Troubleshooting

* **No message:** probably nothing was flagged. Check **Executions**.
* **`not_in_channel`:** invite the bot to the channel.
* **Wrong hour:** check `reportTimezone`.
* **Anything else:** send [owner] the error from **Executions**.
