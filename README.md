# LinkedIn Auto Publisher (Airtable + n8n + LinkedIn)

## 📸 System Overview

![Architecture](docs/n8n-workflow.jpg)

---

## Problem Statement (Motivation)

Consistent posting on LinkedIn is a routine that is easy to postpone:

- Posts are written in advance but published manually
- Publishing at the planned time requires being online
- Image + text posts need several manual steps every time
- It is hard to track which posts are already published and which failed

As a result, a content plan quickly falls apart.

This project removes the manual step by introducing a **table-driven publishing pipeline**: you prepare posts in Airtable, and the automation publishes them to LinkedIn at the scheduled time.

---

## Solution Overview

Airtable acts as a simple content calendar. The n8n workflow checks it on a schedule and, when a post is due, it automatically:

- finds posts with status `READY` whose `Scheduled_At` time has already come
- takes only one post per run (the oldest overdue one)
- downloads the attached image from Airtable
- formats the title in bold (Unicode) and combines it with the post text
- publishes an image post with a description to LinkedIn
- updates the record status in Airtable (`PUBLISHED` or `ERROR`)

---

## Architecture

```text
Schedule Trigger (every 2 hours) / Manual Trigger
        ↓
Airtable Search (Status = READY AND Scheduled_At <= NOW)
        ↓
Sort by Scheduled_At (ascending)
        ↓
Limit (1 post per run)
        ↓
Airtable Get Record + Download Attachment
        ↓
Code Node: Bold Title + Post Text
        ↓
LinkedIn Create Post (image + description)
        ↓                         ↓
      success                   error
        ↓                         ↓
Status = PUBLISHED         Status = ERROR
Published_At = now
```

---

## Publishing Logic

A post is published only if **all** conditions are true:

- `Status` is `READY`
- `Scheduled_At` is not empty
- `Scheduled_At` is equal to or earlier than the current time

Example: a post is planned for 13:00, the workflow runs at 13:26 → the post is published.

If several posts are due at the same time, one post is published per run, starting with the oldest `Scheduled_At`. The rest stay `READY` and are published on the next runs.

Statuses:

| Status | Meaning |
|---|---|
| `READY` | Ready for publication, picked up by the automation |
| `PROCESSING` | Not ready yet (draft / in progress), ignored by the automation |
| `PUBLISHED` | Successfully published, `Published_At` is filled in |
| `ERROR` | Publication failed |

---

## Airtable Table Structure

| Field | Type | Purpose |
|---|---|---|
| `Title` | Single line text | Post headline (converted to bold) |
| `Notes` | Long text | Post text shown under the image |
| `Attachments` | Attachment | Post image (the first file is used) |
| `Status` | Single select | `READY`, `PROCESSING`, `SENT`, `APPROVED`, `PUBLISHED`, `ERROR` |
| `Scheduled_At` | Date with time | When the post should be published |
| `Published_At` | Date with time | Filled in automatically after publishing |

> `Scheduled_At` must include time and have the correct timezone.

---

## Tech Stack

- **n8n** – workflow automation
- **Airtable** – content calendar and status tracking
- **LinkedIn API** (n8n LinkedIn node, OAuth2) – publishing
- **JavaScript (n8n Code node)** – title formatting

---

## Project Structure

```text
.
├── README.md
├── docs/
│   └── n8n-workflow.jpg
└── workflows/
    └── linkedin-publisher.json
```

---

## Setup

1. Import `workflows/linkedin-publisher.json` into n8n.
2. Create an Airtable base and table with the fields described above.
3. Connect credentials in n8n:
   - Airtable Personal Access Token
   - LinkedIn OAuth2
4. Select your Airtable base and table in the Airtable nodes.
5. In the LinkedIn node, select your profile (Person).
6. In the `Create a post` node, check that **Binary Property** matches the field name produced by `Get a post` (usually `Attachments_0`).
7. Set the workflow timezone (Settings → Timezone).
8. Run it manually once on a test post, then activate the workflow.

The schedule is set to every 2 hours (`0 */2 * * *`) and can be changed in the `Schedule Trigger` node.

---

## Key Features

- Table-driven content calendar
- Time-based publishing (publishes overdue posts, not only exact-time matches)
- One post per run, oldest first
- Image post with description under the image
- Automatic status tracking (`PUBLISHED` / `ERROR`)
- Manual run for testing

---

## Limitations

- Bold title uses Unicode characters and works only for Latin letters and digits (Cyrillic stays regular). Screen readers may read such text poorly.
- Only the first attached image is used.
- The built-in n8n LinkedIn node does not support video upload (video requires direct LinkedIn API calls).
- LinkedIn limits post text length (up to 3000 characters), so keep `Notes` short.
- A failure before the LinkedIn step (for example on record loading) is not written to Airtable, and the record stays `READY`.
- The error reason is not stored in Airtable (see n8n Executions history).

---

## Possible Improvements

- Mark the record as `PROCESSING` right after it is picked up (protection against duplicates)
- Save the error message to Airtable and send a Telegram / email notification
- Error handling on all steps, not only on publishing
- Posts without images (IF branch)
- Text length check before publishing
- Video posts through the LinkedIn API

---

## Security Note

The workflow file in this repository contains no credentials, tokens or personal identifiers. Connect your own credentials after importing.
