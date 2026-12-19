# wardwise-renders (public): the free render factory for WardWise

**What this is:** GitHub gives public repositories free computer time. This repo holds ONLY the workflows. The notes,
video sources and podcast scripts stay in the PRIVATE repo `Emalyris/wardwise-explainers`. Each run fetches them with
the secret `RENDER_TOKEN` and never saves them here.

| Workflow | When | What it does |
|---|---|---|
| Record note voices | every night 05:13 Uganda, or Run (one unit or all) | Note voices + two-host podcasts on 20 computers, published to `wardwise-voices`. Only changed notes are recorded; the old voice goes to the archive (release files + archive.json). |
| Archive old voices (once) | Run, once | Keeps the voices deleted by the 19 Dec 2026 re-recording (from the git history) in the archive. |
| Publish (scheduled) | every morning 08:17 Uganda, or Run | Makes the videos in `schedule/queue.json` due in 36 hours, uploads to YouTube (if its secrets are here), Release in the private repo. |
| Render a video | Run (type the slug) | One video; download the files from the run. |

## Secrets (Settings > Secrets and variables > Actions). Never paste them anywhere else.
- `RENDER_TOKEN` (needed): a fine-grained token. Repositories: `wardwise-explainers` and `wardwise-voices`.
  Permission: Contents = Read and write.
- `YT_CLIENT_ID`, `YT_CLIENT_SECRET`, `YT_REFRESH_TOKEN` (optional): the same YouTube values as in PUBLISHING.md of
  wardwise-explainers. Without them the videos are made and you upload them by hand.

## Safety rules
- Triggers are only: Run, the timetable. A pull request from a stranger never runs here and never sees the secrets.
- Never put notes text, keys or student data in this repo. Artifacts here are public (videos and voices are public anyway).
- Change the recording or video code in `wardwise-explainers`, not here.

## Notes to the site (notes.yml)

Every 3 hours it takes the clean topics from the private repo Mistra-notes and puts them in the WardWise inbox
(`ops/inbox` of Emalyris/wardwise), at most 15 a run. Netlify then uploads them: notes wait in Admin > Reviews,
papers are saved unpublished. It also gives the notes and podcast scripts to the voice recorder.
It needs the secret **NOTES_TOKEN**: a fine-grained token with "Contents: Read and write" on Emalyris/wardwise,
Emalyris/Mistra-notes and Emalyris/wardwise-explainers. Without it the run ends green and does nothing.
By hand: Actions > "Notes to the site" > Run workflow (units, for example CN121; tick "Dry run" to only see the list).
