# n8n workflows

Two small scheduled workflows I built while learning [n8n](https://n8n.io/). Each one is a single trigger feeding a single action, which makes them a good starting point to import and extend.

| File | What it does | Needs |
|---|---|---|
| `slack-standup-reminder.json` | Posts a standup prompt (yesterday, today, blockers) to a Slack channel at 9:00 AM New York time every day | Slack credentials and your channel ID |
| `daily-email.json` | Sends an email at 8:00 AM New York time every day | SMTP credentials, and from/to addresses |

## Using one

1. In n8n, go to **Workflows → Import from File** and pick the JSON file.
2. Open the action node and attach your own credentials. None are included in these files.
3. For Slack, replace the placeholder channel ID `C0123456789`. For email, replace the `example.com` addresses.
4. Save, then activate.

The schedule's time zone is set in the workflow settings, so change it there if you're not on Eastern time.

## Ideas for next

The email workflow sends fixed text. It gets useful once something sits between the trigger and the send: an RSS or calendar read, or a small summary step that gathers the day's items into the message.
