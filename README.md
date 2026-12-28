# AI Employees Morning Report (Zoom + Tavus)

n8n workflows in which AI "employees" prepare a morning report and a Tavus avatar presents it in a Zoom call. This is the Tavus version, saved before the move to Recall.ai.

| File | What it does |
| --- | --- |
| `workflows/real-data.json` | Reads Outlook email and open ClickUp tasks. The GoHighLevel leads step is included but switched off. |
| `workflows/test-made-up-data.json` | The same idea with invented emails, leads and support tickets. |

## How it works

1. ChatGPT writes one short report for each area (email, sales, and projects or support).
2. Claude combines them into one morning report.
3. If a meeting link is filled in, Tavus sends the avatar to the call with the report.

If the meeting link is empty, you only get the text report and nothing goes to Tavus.

## Setting it up

1. In n8n, create a workflow, then use **Import from File** with one of the JSON files.
2. Reconnect the credentials: OpenAI, Anthropic and, for real data, Microsoft Outlook and ClickUp.
3. Create a **Header Auth** credential with the name `x-api-key` and your Tavus API key as the value. Select it in every step that calls `tavusapi.com`.
4. In **Settings**, paste your meeting link into `meeting_link`.
5. In **Settings**, fill in `pal_id` with the Tavus avatar that joins. It needs a conferencing username in Tavus. Without one, add a `face_id`, make sure the avatar creation step is switched on, and copy the new `pal_id` into **Settings** after the first run.
6. Replace `you@example.com` with the email address allowed to use the avatar.
7. For real data, replace the `YOUR_...` ClickUp IDs in **ClickUp Lists**, **Get Open ClickUp Tasks** and **Prepare Tasks**.

## Security

API keys, meeting links, email addresses and account IDs were removed from these files. Keep keys in n8n credentials, never in a step or in this repository.
