# AI Employees Morning Report

n8n workflows in which AI "employees" prepare a morning report. It is then presented in a video call, either by a Tavus avatar (Zoom) or by an ElevenLabs voice agent sent through Recall.ai (Teams or Zoom).

| File | What it does |
| --- | --- |
| `workflows/real-data.json` | **Tavus.** Reads Outlook email and open ClickUp tasks. The GoHighLevel leads step is included but switched off. |
| `workflows/test-made-up-data.json` | **Tavus.** The same idea with invented emails, leads and support tickets. |
| `workflows/recall-ai.json` | **Recall.ai + ElevenLabs.** Real data, voice only. Tested in Teams; Zoom not tested yet. |

## How it works

1. ChatGPT writes one short report for each area (email, sales, and projects or support).
2. Claude combines them into one morning report.
3. If a meeting link is filled in, the avatar or voice agent joins the call with the report.

If the meeting link is empty, you only get the text report and nothing joins a call.

## Setting up the Tavus workflows

1. In n8n, create a workflow, then use **Import from File** with one of the JSON files.
2. Reconnect the credentials: OpenAI, Anthropic and, for real data, Microsoft Outlook and ClickUp.
3. Create a **Header Auth** credential with the name `x-api-key` and your Tavus API key as the value. Select it in every step that calls `tavusapi.com`.
4. In **Settings**, paste your meeting link into `meeting_link`.
5. In **Settings**, fill in `pal_id` with the Tavus avatar that joins. It needs a conferencing username in Tavus. Without one, add a `face_id`, make sure the avatar creation step is switched on, and copy the new `pal_id` into **Settings** after the first run.
6. Replace `you@example.com` with the email address allowed to use the avatar.
7. For real data, replace the `YOUR_...` ClickUp IDs in **ClickUp Lists**, **Get Open ClickUp Tasks** and **Prepare Tasks**.

## Setting up the Recall.ai workflow

1. Import `workflows/recall-ai.json` and reconnect OpenAI, Anthropic, Microsoft Outlook, ClickUp and ElevenLabs.
2. Create a **Header Auth** credential with the name `Authorization` and the value `Token YOUR_KEY`. Select it in **Send Recall Bot to Meeting**.
3. In the Recall dashboard, open **Agents > ElevenLabs** and save your ElevenLabs key there too. Recall cannot read it from n8n.
4. In **Settings**, check that `recall_region` matches your Recall account, then paste a link into `teams_link` or `zoom_link`. Zoom also needs Zoom app credentials in the Recall dashboard.
5. After the first run, copy the voice agent ID from **Bot Sent** into `voice_agent_id`.
6. Replace the `YOUR_...` ClickUp IDs as in the Tavus steps.

### If the voice agent does not work

- **It joins but says nothing:** check the ElevenLabs key saved in the Recall dashboard. It must start with `sk_`, be saved in the same Recall region and workspace as your Recall API key, and have the right data residency.
- **It speaks but does not answer:** check that `recording_config` in **Send Recall Bot to Meeting** is not `null`. Recall then captures no audio, so the agent hears nothing. This workflow uses audio-only capture with `retention: null`, so Recall stores no recording.

## Security

API keys, meeting links, email addresses and account IDs were removed from these files. Keep keys in n8n credentials, never in a step or in this repository.
