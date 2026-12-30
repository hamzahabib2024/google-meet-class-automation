# Class Recording Automation

A Python service that finds each finished Google Meet class recording and files it in the right Google Drive folder. I built it during my internship at Prepreneurship, for staff who were finding, renaming and moving every recording by hand.

## What it does

- Imports the batch list (name, subject, permanent Meet link) from Excel
- Reads Google Calendar to know which classes to expect
- Closes the Meet room after class, once a grace period has passed
- Finds the finished recording and files it as `Recordings/{Batch}/{YYYY-MM-DD} - {Subject}.mp4`
- Keeps retrying while Google processes the video, and emails an alert if it never appears
- Saves its progress in a database, so a restart carries on where it left off

## How it works

```mermaid
flowchart LR
  A[Excel batch list] --> D[(SQLite)]
  B[Google Calendar] --> D
  D --> S[Scheduler]
  S --> C[Close Meet room]
  S --> R{Recording ready?}
  R -- yes --> F[File in Drive folder]
  R -- not yet --> S
  R -- retries used up --> E[Email alert]
```

## Hardest problem I solved

Each batch uses the same Meet link for every class, so one link leads to many recordings. Taking the newest one could file yesterday's class as today's.

I match by time instead. The service compares each meeting's real start with the calendar and accepts only the closest one within two hours. If Google Meet has no answer, it searches Drive, but it moves a file only when there is exactly one match. When it can't be sure, it leaves the file alone.

The logic is in [`src/drive_recording.py`](src/drive_recording.py).

## Built with

Python, Google Calendar, Meet, Drive and Gmail APIs, OAuth, APScheduler, SQLAlchemy, pandas

## Run it

You need a Google Workspace account that can record meetings, and a Google Cloud project with the Calendar, Meet, Drive and Gmail APIs enabled.

```bash
python3 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env              # then set ALERT_EMAIL_TO
```

1. Create a Desktop app OAuth client in Google Cloud and save it as `credentials/client_secret.json`. Set `GOOGLE_CLIENT_SECRET_PATH` in `.env` to that path.
2. Import your batches. The Excel columns are Batch Name, Subject and Meet Link.
3. Start the service. The first run opens a browser to sign in.

```bash
python -m scripts.add_batch path/to/batches.xlsx
python -m src.main
```

See [TESTING_GUIDE.md](TESTING_GUIDE.md) for testing it safely. Never commit `credentials/` or `.env`.

## Limits

- The computer running it must stay on and connected during class hours.
- Starting the recording is a Google Workspace admin setting, not part of this code.
