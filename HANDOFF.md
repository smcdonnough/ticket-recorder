# HANDOFF — ticket-recorder (as of 2026-09-26)

Built 9/22–9/25 in a session that started in the pipeline-routine repo; moved here 9/26.
Nothing about the recorder depends on that session. The scheduled check-ins below were
re-created in the ticket-recorder session on 9/26.

## What runs, end to end

1. **Start.** A run of `record.yml` with `show: Musers` or `show: Hardline`. **GitHub's own cron
   is unreliable for this repo** (9/23: the 5 AM trigger never fired, others fired ~4 h late).
   Since 11/13 (Sean: "whatever you think best") the `wait.yml` chain starts every weekday show
   itself, Musers 4:10 AM and Hardline 1:40 PM Central, hopping in 5.5 h sleeps between shows;
   one chain at a time. The Claude check-ins (see Check-ins) are the backup: they start a
   missing show and re-seed the chain (`wait.yml` with no inputs) if no link is running. The
   cron entries stay as a last backup; the per-show concurrency group de-dupes and late
   triggers exit cleanly once the show is over. A runner that hears nothing from the stream for
   10 min hands the show to a fresh run (`attempt` input). Since 12/8 the chain also starts a
   **backup** run (`backup: true`, group `record-<Show>-backup`, no Drive upload, no restart).
   After the show it waits up to 20 min for another run's `audio` artifact; if one appears it
   stops (its remove-ads shows "skipped", which is normal), otherwise it hands off its own copy.
2. **Record** (`record.sh`). KTCK AAC stream (StreamTheWorld, HE-AACv2 48 kbps, ~22 MB/h). It
   reconnects on drops and records until 9:05 AM / 7:05 PM Central, then crops to air time ±2 min
   (Musers 6:00–9:00, Hardline 3:00–7:00; the 5:30 pregame is cropped by design). It uploads
   "<Show> <date> (<Day>) full with ads.m4a" to the Drive subfolder and hands the file to the
   next job as a 1-day artifact encrypted with the `DRIVE_UPLOAD_URL` secret (the repo is public).
3. **Remove ads** (`process.py`). faster-whisper base.en with word timestamps, each 30 s window
   transcribed fresh (`condition_on_previous_text=False`), lines split at sentence ends/pauses. Claude (`claude-opus-5`) reviews ~2,500-line slices and returns line
   ranges to remove. ffmpeg (static 7.0.2 from the pinned `imageio-ffmpeg` pip package since
   11/5, not apt) drops them, re-encodes AAC 64k, and uploads
   "<Show> <date> (<Day>).m4a" to the main folder plus the transcript and cut list (with
   approximate clock times and AI cost) to the subfolder. It then asks the Apps Script to
   rebuild the podcast feed.
4. **Apps Script** (`drive-upload.gs`, deployed from Sean's account at script.google.com).
   `?key=…&name=…&size=…[&sub=…]` returns a one-time resumable Drive upload link (needs a cookie
   jar: the redirect to googleusercontent 404s without it). Each call trashes files older than
   30 days. `?key=…&action=feed` rebuilds `feed.xml` and shares the episodes "anyone with link".
   **The deployed version = the repo file minus the `GH_TOKEN` / `setupSchedule` block** (Sean
   held off on that, 9/23).

## Where things are

- Drive main folder "The Ticket": `1simlYEztkruDeFOsxzQCck0_U32PkmUN` (only ad-free episodes).
- Subfolder "Full recordings & transcripts": `1oLvwwjvZ-WRy9Vo6xb3f-BZ1yb_apMSQ`.
- Podcast feed (Sean follows it in Apple Podcasts; works): `feed.xml` in the subfolder, at
  `https://drive.usercontent.google.com/download?id=<feed.xml id>&export=download&confirm=t`.
  Keep the real address out of this public repo: anyone with it can download every episode.
  (`confirm=t` is required: Drive flags .xml as executable and serves a warning page otherwise.)
- Secrets: repo secrets `DRIVE_UPLOAD_URL` (Apps Script URL + `?key=`) and `ANTHROPIC_API_KEY`.
  The Apps Script key is in Sean's deployed script. Never commit either.

## Sean's decisions

- Cut: commercials, paid live reads (with the host's lead-in), traffic/weather/news, the sports
  ticker, station promos/IDs/imaging (including lone ones between segments).
- Keep: host talk, time checks, teases, segment intros, short "brought to us by" tags in intros,
  and the hosts' own events/charity (e.g. the DNM Open golf tournament), thank-yous and podcast
  plugs. He accepts missing an occasional mid-segment read.
- Crop to actual show times. Only review the show.
- Keep full recordings as a backup for now; 30-day retention on everything.
- Cost: keep him close on it (weekly check). Budget ~$23/month at current settings. Planned
  savings: limit the AI review to the usual break windows once there is data (reminder 10/1), and
  maybe a cheaper model later after an A/B on the same show.
- 9/23: declined for now to set up the Google-started schedule (needs a GitHub token in his
  Apps Script). Offer it again only if manual starts become a burden or fail.

## Quality so far (verified against full transcripts)

- 9/23 Musers v2: all ads, reads and ticker caught; host talk kept. The hosts' own golf thank-you
  was kept. One 3 s tease clipped.
- 9/23 Hardline: ~10 s of host talk cut, ~3 min of lone station IDs/promos left in. The rules
  were tightened afterward (9/24).
- Break pattern seen so far (Musers): roughly :11–:19, :36–:42 and :51–:01 each hour. The
  Hardline has 13 breaks of 5–9 min and a ticker at about :03 and :23.
- Cost per show: Musers ~45¢, Hardline ~66¢.
- 9/23–9/25: Whisper stopped punctuating for the last 1.5–2.5 h of every Hardline (and 2 h of
  the 9/24 Musers), so lines ran host talk into ad copy and three 9/24 Hardline cuts took a few
  seconds of host talk. Cause: `condition_on_previous_text` (on by default). Turned off 9/26.
  Tested on the 9/24 Hardline episode: longest unpunctuated stretch 24 min → 75 s (the rest are
  isolated ≤75 s lapses, ~20 of 144 min), same speed, same amount of text, ~50% more lines.
- Input cost is ~1,900 tokens per call + ~12.3 tokens per transcript line (line number and
  timestamp) + ~0.27 per character of text (fit to all 11 calls 9/23–9/25, within 4%). The line
  labels are 32–53% of input. The turn-off above changes line counts only where punctuation
  used to drift (test: −8% tokens where it was fine, +38% where it had drifted), so expect
  ~15–20% more per Hardline and about the same per Musers, ~$2–3/month.
- 9/28 Musers: the first slice's answer (mostly adaptive thinking) hit the 16,000-token cap,
  the job failed and no ad-free copy was made (~$0.70 spent). The same slice re-run took 970
  output tokens, so it was a one-off runaway. Now streamed with a 64,000 cap; re-run through
  `reprocess.yml` on the fix ($0.48, in the feed 9:33 AM). A runaway can now cost up to ~$1.60
  in output per slice before the cap, so watch for large "out" counts in the log.
- 9/29 Musers: the review failed at 14:16 UTC with a 500 "credential validation failed" after
  the SDK's ~20 s of retries, during a provider outage (status page: 14:21–16:27 UTC). The key
  was fine. Failed job re-run at 17:27. Server-side errors (5xx, 429, overloaded, connection)
  are now retried every 5 min for ~3 h; auth and bad-request errors still fail at once.
  Outages were frequent in September (9/3, 9/10, 9/11, 9/15, 9/22, 9/29).
- 9/29 Hardline: remove-ads died 4 s in. av 19.0.0 (released 9/29 17:47 UTC, Python >= 3.12
  only, which the runner has) dropped `av.open(metadata_errors=...)`, which faster-whisper
  1.2.1 passes. The Python packages are now pinned in `requirements.txt` (the versions the
  shows ran on that week); bump them on purpose and check with a reprocess run. Recovered with
  `reprocess.yml` the same night. That run's first two upload-link requests got a Google HTML
  page instead of a link; `upload()`'s retry got through 20 s later. Watch for it recurring.
- The first transcript with the fix (9/28 Musers) stayed punctuated the whole show (54–75% of
  lines per 10 min end in . ? !; longest gap 2.4 min).
- AI spend 9/22–9/25: $3.70 (incl. ~$0.52 one-off: two 10-min tests and the 9/23 Musers run
  twice). 9/28: Musers $0.48 + the failed ~$0.70. The credit started at $10 prepaid (Open
  items); if never topped up, ~$5 was left after the 9/28 Musers, about a week of shows.
- Review-window check (9/26, 3 days, windows learned from 2 days and tested on the third):
  Musers breaks repeat within a couple of minutes (~:11–:21, :35–:45, :51–:02); ±3 min windows
  missed nothing and would send 75% of the tokens. Hardline breaks drift up to ~5 min: ±5 min
  windows miss nothing but send 93%; ±3 min send 78% and leave ~70 s of ads per show.
- Redone 10/1 with 7 Musers / 6 Hardline days (leave-one-out): Musers ±2 min reviews 74% and
  missed nothing; Hardline ±3 min reviews 89% and missed nothing (±2 min reviews 80% but left
  ~30 s/show, incl. a 57 s All Pro Foundation Repair read 9/29 5:33 PM). Avg cost per show
  Musers $0.49, Hardline $0.60 (~$24/month); windows would save ~$4/month. Proposed to Sean 10/1
  along with the still-open line-label trim (~20%) and batch (50%) options.
- 9/30 Hardline: the AI listed 3:27:22–3:27:51 (~6:25 PM, 29 s) with the note "actually host
  content, keep", and it was cut: everything in the answer is cut. Only case in 13 shows. Add
  "list only what to remove; leave out anything you decide to keep" to `INSTRUCTIONS` with the
  next ad-rule change that gets a reprocess run anyway, not as its own paid run. Done 10/17
  with the no-speech cut below.
- 10/5 Hardline: GitHub runner outage (status page: from 19:11 UTC). Queued jobs got no runner
  and were cancelled after ~15 min (the 19:32 scheduled trigger and the 19:46 dispatch); the
  20:02 dispatch got a runner at 20:12 and recorded from 3:13 PM, so the episode (3:49 long, in
  the feed 7:20 PM) misses the first ~13 min. During such an outage, re-dispatch every ~15 min.
  A backup of 2:47–3:45 PM was recorded with curl in the session scratchpad; moving it to
  GitHub was blocked by the session's safety settings and Sean didn't answer the "go ahead" ask,
  so it was deleted 10/8 (the hand-off copy had expired).
- 10/6 Hardline check: starting the run returned HTTP 500 three times over ~1.5 min (status
  page all green), then worked; recording from 2:47 PM. Retry for a few minutes before worrying.
- 10/7 Hardline: two runners hung in apt (see Open items); the third run, on the background-
  install fix, recorded from 2:59 PM; full 4:02:54 episode in the feed 7:22 PM, so the fix
  held on a real show. The curl backup kept in the scratchpad meanwhile was deleted.
- 10/13 Hardline: remove-ads failed with "The hosted runner lost communication with the
  server" (job logs 404). `gh api -X POST .../runs/<id>/rerun-failed-jobs` re-ran just that
  job from the saved hand-off copy; no change needed.
- 10/17: Sean heard "elevator music between segments" in a Hardline. The station's internet
  stream fills ad slots it has no ad for with stock music (~-19 dB, no speech): 65 s + 133 s on
  10/9, 68 s + 110 s on 10/15, 132 s + 99 s on 10/16, none on the Musers in three weeks. Whisper
  (VAD) transcribes nothing there, so the AI never saw it; the cut starts at the first spoken
  ad, so music right after the host's "next" stayed (and once sat between two kept promos).
  Fix: `process.py` also cuts any stretch of 30+ s with no transcribed speech
  (`NO_SPEECH_CUT`), listed as `no_speech` in the cut list. Clips the hosts play on air (songs,
  goal calls, music beds) ran 21 s at most over 10/1-10/16 (checked on all 24 episodes with
  Silero VAD). Checked 10/17 by re-running 10/16 Hardline with `reprocess.yml` (run
  39001980119, $0.62): 18 no-speech stretches (24.6 min) in the full recording, every one inside
  or touching a break the AI had marked (one was 250 s between two ads), so no show audio was
  cut; the new episode has nothing over 10 s without speech, and both joins where the music had
  been are clean. Same-name uploads make a second file, so the old 10/16 episode was trashed
  (file 1Md1wlZt..., in Drive trash until ~11/16); the feed drops it at the next rebuild
  (Monday's Musers). Thursday 10/15 can't be redone (hand-off expired). 10/19: the feed
  rebuild dropped the trashed file (so `buildFeed_` already skips trash), and the first Musers
  on the rule had 8 no-speech stretches (7.6 min), all inside or touching AI-marked breaks: the
  filler now shows up on the Musers too.
- 10/23 Musers: ad removal failed with `401 invalid x-api-key` (the 10/22 Hardline at 00:20 UTC
  had worked; no key was ever in the repo history). The key was disabled or deleted on
  Anthropic's side; only Sean can make a new one and paste it into the repo secret
  `ANTHROPIC_API_KEY` (asked 10/23 ~9:55 AM CT). A 401 costs nothing. Meanwhile: hand-off
  copies are now kept 4 days (was 1), and the new `hold.yml` saved the 10/23 Musers copy until
  10/30 (hold run 39973522826; give that id to `reprocess.yml`, not the original 39937871200).
  10/23 Hardline failed the same way (record run 40014076822, copy kept to 10/28 00:05 UTC).
  10/24 ~4:30 AM CT Sean made a new key; both 10/23 shows reprocessed fine (runs 40062730302,
  40062735286; Hardline $0.62).
- 10/24: the 30-day cleanup in `drive-upload.gs` trashed `feed.xml` itself (created ~9/24),
  so the next refresh made a NEW feed.xml (id 1sdrcWon..., in the subfolder) at a new address;
  the old address still answers but is frozen at the 10/22 Hardline, and that's what Sean's
  app follows. Fix (repo copy updated; Sean pastes everything from `function doGet` down,
  keeping his own KEY/GH_TOKEN lines, and deploys a new version): cleanup skips feed.xml, and
  when no feed.xml is live the script restores the oldest trashed one (`restoreFeed_`). After
  he deploys: trash the new feed.xml (1sdrcWon...), run `feed.yml` (new: rebuilds the feed on
  demand) and check the old address lists 10/23. The script now also takes an optional
  `type` for uploads (process.py doesn't send it yet). Asked Sean 10/24.
  Done 10/24 3:23 PM CT: Sean pasted it and deployed (script "Untitled project" in My Drive);
  the new feed.xml was trashed, `feed.yml` restored the original (created 9/23 16:41 UTC,
  which is why the first upload after 10/23 16:41 trashed it), and the original address
  lists the 10/23 shows again. It's the only live feed.xml.
  Once the key works: reprocess 10/23 Musers and 10/23 Hardline, check
  the feed. The same job's "Install tools" took 39 min (apt again, 29 min on 10/8); fixed 11/5
  by dropping apt from remove-ads (see "Slow apt" below).

## Check-ins (Claude Code Routines)

**GitHub access since 11/30:** the built-in GitHub MCP tools are retired; use `gh api` (REST
only). The check-in prompts still say `run_workflow`; do it as
`gh api -X POST repos/smcdonnough/ticket-recorder/actions/workflows/record.yml/dispatches -f ref=main -f 'inputs[show]=Musers'`
(same for `wait.yml` with no inputs). Runs: `.../actions/workflows/<file>/runs?per_page=3`;
steps: `.../actions/runs/<id>/jobs`; logs: `.../actions/jobs/<id>/logs`.

Moved 9/26 from the old session (`session_01UCgeijFb58WcZUSZfjEds2`) to the ticket-recorder
session (`session_01FPfwPSpAXKMqFaqoLuxdKy`): same prompt text and schedule, old ones deleted.
Starting a show from the new session was checked the same day (a Musers start on a Saturday,
which exited "past 09:05, nothing to record"). If the recorder moves again, re-create each one
bound to the new session with the prompt text from `get_trigger`, then delete these.

| Id | What | When (UTC) |
|---|---|---|
| trig_015eTt6C3HL7AV7vZfvoSBkM | Start Musers if no run is recording; check last Hardline's remove-ads | 15 10 * * 1-5 |
| trig_01CG3MMQftyZKXfhKzbHPH2K | Start Hardline if no run is recording; check this morning's Musers | 45 19 * * 1-5 |
| trig_01B46Ps9L3wcTaYFSeG6sJLb | Weekly cost report to Sean (Mondays 9 AM CT) | 0 14 * * 1 |
| trig_01Lsj6VzWEjnof63PRHFQsi2 | One-shot: propose break-window review from the cut lists | 2026-10-01T15:00Z |
| trig_015yeNSowRzSuPkiLuF7437r | Post-show: Musers in the feed? Fix and re-run if not (added 9/30) | 45 9 * * 1-5 Central |
| trig_01Lr9LyTCJBcoY4FN2DvHV2z | Post-show: Hardline in the feed? Fix and re-run if not (added 9/30) | 45 19 * * 1-5 Central |

The post-show pair were added after 9/29, when the Hardline failed at 7:06 PM and nothing
looked until the next start check at 5:15 AM (Sean noticed first). They use CRON_TZ so they
stay at 9:45 AM / 7:45 PM Central across DST.

The one-shot's prompt says the cut lists are in the main folder; they are in the subfolder.

Do not touch the pipeline-routine (job search) routines, e.g. "Morning Brief". They are
unrelated.

## Open items

- **12/8 Musers lost.** The record runner (48036860010) "lost communication with the server" at
  14:53 UTC (8:53 AM CT), 12 min before the end; no logs, no artifact, no Drive copy. No GitHub
  incident was posted for that time. Fix: backup recording (see "What runs" step 1), pushed
  0bcf1d4, then 93e936a (backup counts only artifacts created after its own run). Tests 12/8:
  48098390786 main Test failed (apt exit 100, see below) and its backup 48098395485 waited
  20 min and handed off its own copy ($0.03, in the feed); pair 48113594178/48113599321: the
  backup found the main's artifact 30 s after the end and stood down. Chain re-seeded 17:16 UTC
  (48116192597, new code) so Hardline 12/8 gets a backup. Check-in prompts updated for two
  runs per show. Three short "Test 2026-12-08" episodes are in the feed (the Drive connector
  can't trash Apps Script files; the 30-day cleanup will). First real pair, Hardline 12/8:
  main 48144740408 handed off and published; backup 48144746742 stood down as designed.
- **Record job ffmpeg from PyPI (39bd83c).** 12/8 apt failed outright (exit 100) on one runner
  and took ~25 min on another. The record job now pip-installs the pinned imageio-ffmpeg
  (2-min cap; installed in ~4 s in tests) and only falls back to background apt.
  Known gap: if the main run restarts mid-show (silent runner) it hands off a partial show and
  the full backup copy is dropped.

- **12/1: stale scheduled runs block the Hardline group.** Two of 11/30's Hardline cron
  triggers arrived ~12 h late: run 46615025401 started 09:17 UTC (3:17 AM CT) and is
  "recording Hardline" (old record.sh only skipped triggers after the end time); 46620388231
  (09:49) is pending behind it. Left alone, the first hits its 355-min limit ~15:13 UTC, the
  second then runs until ~21:08 UTC (3:08 PM CT), and the chain's 13:40 Hardline dispatch
  waits behind it, losing ~10 min of the show. Cancelling them was refused by the auto-mode
  classifier; asked Sean (12/1 ~4:20 AM CT) to cancel them or OK me doing it. Fix pushed:
  record.sh skips non-forced runs more than 5.5 h before the end time (Musers before 3:35,
  Hardline before 13:35 CT); tested with a fake clock (skips at 3:17/13:30/3:30, records at
  14:02/4:07, forced runs unaffected). Runs created before the push still use the old code.
  Status 19:45 UTC: 46615025401 hit its time limit 15:13; 46620388231 then started and runs
  to ~21:08 UTC; the chain's Hardline dispatch 46728895541 is pending behind it. Sean
  reminded 18:31, no answer yet. If nobody cancels, Hardline 12/1 starts ~3:08 PM CT (a later
  scheduled trigger may replace the pending dispatch; either way one run, new code).
  Outcome: nobody cancelled; the stale run hit its limit 21:08:29 UTC and the chain's
  dispatch 46728895541 started recording 21:08:34 (3:08 PM CT): episode 3:53 long, opening
  ~7-8 min lost, in the feed 01:15 UTC ($0.61). No scheduled Hardline runs were created on
  12/1 at all (cron dropped or delayed again); any late arrivals now skip.
  Verified in production 12/2: held-over Musers triggers arrived 1:45 and 2:47 AM CT (runs
  46835317623, 46844516335) and logged "too early for Musers ... Skipping." Without the fix
  they would have held the Musers group past 4:10 and cost most of the 12/2 Musers.

- **Done 11/23: API key renewed.** 11/23 Musers failed with `401 invalid x-api-key`: Console
  keys expire on the term picked at creation (3 h, 1 d, 7 d, 30 d, custom, or Never; fixed for
  the key's life; Anthropic emails 7 days ahead for 14+ day keys). Sean's key list showed both
  old keys were 30-day keys ("Ticket Key" 9/22-10/22, "Ticket Recorder" 10/23-11/22). Sean made
  a new key at ~11:55 AM CT, asked for Never and the Default workspace (a key with no
  workspace needs an anthropic-workspace-id header on every request). Reprocess run
  45232757357 worked: 8 + 15 removals, 1:03:45 cut of 3:04:00, $0.48, in the feed 18:03 UTC.
  If a 401 ever comes back, check the key list's Expires column first.
- **11/13 Hardline lost too.** wait.yml started it fine at 19:40 UTC, but the runner got
  4,529 empty segments in a row (curl -s hid why) until 19:05 CT: "Nothing recorded". Minutes
  later the stream worked from this container and from a GitHub runner (Test run 43542730079,
  4 MB in 10 min), so it was that runner or a passing outage. Fixes (33fdbd4, d2f6b71): curl
  errors are logged (sampled); after 10 min with no audio at all, record.sh sets
  `restart=true` and record.yml's "Restart on a fresh runner" dispatches the show again with
  `attempt` +1 (up to 3 restarts). Silent and normal paths tested locally (stubbed stream);
  Test run with `attempt=2` on Actions. Told Sean.
  Cause still unknown (no curl error text was kept). What the log shows: the first attempt at
  19:40:13 already failed, and every one of the 4,529 failed the same way, ~1.3 s each (4.28 s
  median cycle incl. the 3 s sleep, no slow timeouts), for 5.5 h. No GitHub Actions/network or
  Triton (StreamTheWorld) incident listed for that window (githubstatus.com history,
  status.tritondigital.com "Nov 13: No incidents"). Best guess: the stream servers refused that
  runner's address. Next time the log carries curl's error.
- **11/13 Musers missed.** The 10:15 UTC start check was queued on time but reached this
  session at 15:46 (5.5 h late; platform delivery, nothing in the repo), and none of GitHub's
  Musers cron backups fired by then either. Not recoverable. Added `wait.yml` (d71a75d): sleeps
  until a UTC time up to 5.5 h ahead, then dispatches record.yml. Used it as a backup for the
  11/13 Hardline (run 43456262803, starts 19:40 UTC, 5 min before the check-in). Verified: it
  dispatched record.yml at 19:40:02 (run 43494344871, actor github-actions[bot]), recording
  from 19:40:11; the 19:45 check-in saw it running and did not start another. Asked Sean
  whether to make it permanent: each record run would book the next show through chained
  wait.yml runs (overnight and weekend gaps need several 5.5 h hops), with the check-ins kept
  as the backup. His 9/23 note: offer the Google-started schedule again if manual starts fail;
  this needs no token from him, so offered this instead.
  **Done 11/14:** Sean said "whatever you think best". Chain seeded (run 43561226366; dry run
  43561194957 planned Mon 11/16 Musers 04:10 CST). Both start-check prompts updated to also
  re-seed the chain. First chain-started show: Mon 11/16 Musers, verify at its 10:15 check-in
  (record.yml run by github-actions[bot] at ~10:10 UTC).
  Verified 11/16: the chain hopped all weekend (links every 5.5 h; most show "cancelled",
  which is the next link replacing it), started the Musers at 04:10:02 CST (run 43846362372,
  recording from 10:10:09 UTC) and booked the next link (43846369393, for the Hardline).
- **11/11 Hardline lost.** Recorded fine (84 MB cropped), but every PUT of the full recording
  to Drive got a 502 (4 tries, ~2 min). record.sh exited 22; the encrypt/hand-off steps and
  remove-ads were gated on the step succeeding, so all were skipped and the audio went with the
  runner. Nothing for 11/11 in Drive. Fixed 11/12 (de78d33): the full-recording upload retries 3x
  with a fresh link and only warns on failure; the hand-off steps and remove-ads run on
  `!cancelled()` when `recorded == 'true'`. Upload logic tested locally with a stubbed 502
  (warns, exit 0) and a Test run on the happy path. Told Sean.
- 11/1 DST: the UTC check-in times become 4:15 AM / 1:45 PM CST. Recording still works: a
  Hardline started at 1:45 PM runs ~5 h 20 m, under the 350-min job limit. Confirmed 11/2: the
  Musers started 4:20 AM CST, cropped to 3:04:00, in the feed 9:13 AM; its post-show check
  fired at 9:45 AM CST as planned (CRON_TZ).
- The Anthropic credit is prepaid ($10 initially). Remind Sean about auto-reload or a top-up if
  runs start failing with auth/billing errors. Spend by the cut lists: 9/22–9/25 $3.70, week of
  9/28 $6.55 (incl. the failed ~$0.70; 10/2: Musers $0.45, Hardline $0.78), so ~$10.25 in all.
  The 10/2 Hardline and the 10/5 Musers still went through, so he topped up (or started with
  more); he was told 9/28, 10/1 and 10/2. He hasn't said whether auto-reload is on. A "credit
  balance is too low" failure needs his top-up, then a `reprocess.yml` run within a day.
- Weekly report 10/5: week of 9/28 $6.55; at that week's rate (Musers ~$0.52, Hardline ~$0.65)
  October is ~$26, over the ~$23 budget, until he picks a savings option.
- Weekly report 10/12: week of 10/5 $5.42 (Musers $0.46–0.54, Hardline $0.57–0.63; no failed
  runs that cost). October on track for ~$24. Drive ~4 GB live.
- Weekly report 10/19: week of 10/12 $6.05 by the job logs (Musers $0.45-0.51, Hardline
  $0.58-0.68, plus the $0.62 10/16 redo for the filler music; the 10/13 Hardline's first,
  failed attempt has no log, so it may have cost up to ~$0.60 more). October on track for ~$25
  (22 weekdays at ~$1.09 plus the redo), ~$2 over the ~$23 budget.
- Weekly report 10/26: week of 10/19 $5.64 by the job logs (Musers $0.47-0.50, Hardline
  $0.61-0.68; the 10/23 shows were redone 10/24 at normal cost, the failed 401 tries cost
  nothing). October on track for ~$25, ~$2 over budget.
- Weekly report 11/2: week of 10/26 $5.70 (Musers $0.47-0.50, Hardline $0.63-0.71). October
  came to ~$25 (~$2 over). November: 21 weekdays at ~$1.14 = ~$24. Drive: ~6.5 GB of live
  shows plus the cleanup's trash (counts against quota for 30 days), heading for ~13 GB.
  `gh api .../actions/jobs/<id>/logs` works again (11/2) for pulling cost lines.
- Weekly report 11/9: week of 11/2 $5.86 (Musers $0.48-0.60, Hardline $0.60-0.72, plus a
  $0.03 test on 11/5). November: 21 weekdays at ~$1.17 = ~$24.50. Drive: 6.34 GB live (44
  episodes 2.89 GB, 45 full recordings 3.45 GB; oldest 10/8), so not mentioned to Sean.
- Weekly report 11/16: week of 11/9 $4.40 (7 shows; 11/11 Hardline, 11/13 Musers and 11/13
  Hardline lost and cost nothing; $0.11 of tests). 11/11 Musers was $0.96: the first slice
  used 19,740 output tokens (thinking) vs the usual ~1-2k; one-off. November ~$23 (11 weekdays
  left at ~$1.17). Drive 5.87 GB live (41 episodes 2.68 GB, 41 full 3.19 GB; oldest 10/15).
- Weekly report 11/23: week of 11/16 $6.34, all 10 shows (all chain-started). 11/19 Hardline
  was $1.27: first slice 25,436 output tokens (thinking), same pattern as 11/11 Musers. Twice
  in two weeks; if it keeps happening, cap the thinking on the review. November ~$24 (6
  weekdays left). Drive 5.87 GB live (82 files; oldest 10/22).
- Weekly report 11/30: week of 11/23 $5.88, all 10 shows (Musers $0.48-0.56, Hardline
  $0.62-0.75; 11/23 Musers redone after the key renewal, the 401 try cost nothing). No
  thinking spikes. November ~$23.65 with today's shows; December has 23 weekdays, ~$27 at
  ~$1.18/day. Drive 5.90 GB live (41 episodes 2.70 GB, 41 full 3.19 GB; oldest 10/29).
- Weekly report 12/7: week of 11/30 $5.85, all 10 shows (Musers $0.47-0.51, Hardline
  $0.60-0.65 except 11/30 Hardline $0.94: first slice 13,818 output tokens of thinking, the
  third such spike after 11/11 and 11/19, ~$1/month). 12/1 Hardline lost its first ~8 min to
  the stale run (Sean told). November came to ~$23.90. December so far $4.42 (4 days); 23
  weekdays at ~$1.17 = ~$27. Drive not re-measured (5.90 GB on 11/30, steady at 30 days).
- Weekly report 12/14: week of 12/7 $5.31: 9 shows (12/8 Musers lost, cost nothing), Musers
  $0.46-0.49, Hardline $0.61-0.67 except 12/7 Hardline $0.80 (second slice 6,722 output tokens
  of thinking), plus $0.10 of 12/8 backup tests. December so far ~$9.73; 14 weekdays left at
  ~$1.17 = ~$26 for the month. Backup runs cost nothing extra (no AI unless used).
- Drive storage: ~2.5 GB live on 10/5 (~290 MB per weekday). The cleanup trashes files, and
  trash counts toward his quota until Drive empties it after 30 days, so from late October the
  total heads for ~13 GB (30 days live + 30 in trash). If his quota is the free 15 GB, make the
  cleanup delete permanently in the next Apps Script change.
- The Node 20 deprecation warning on actions/checkout@v4 is harmless for now.
- Runners pinned to `ubuntu-24.04` (all three jobs) on 10/14: GitHub moves `ubuntu-latest` to
  Ubuntu 26 from 10/19, which could change the apt ffmpeg and Python versions under the pinned
  packages. Move to the new image on purpose later (check with a Test run and `reprocess.yml`).
  First real show on the pin: 10/14 Musers, in the feed 9:15 AM.
- Slow apt: "Install ffmpeg" took 13 min on 10/1 and hung 8+ min on two runners in a row on
  10/7 (a normal cancel didn't stop it; `gh api -X POST .../runs/<id>/force-cancel` did). Since
  10/7 the record job installs ffmpeg in the background and starts recording right after
  checkout; record.sh waits for ffmpeg (or installs it) before cropping. Tested with a Test run
  the same day (remove-ads cancelled so no test episode reached the feed).
  10/8: the remove-ads job's own "Install tools" (same apt install) took 29 min, so the Musers
  reached the feed at 9:42 AM instead of ~9:15 (39 min on 10/23, 41 min on 11/5).
  **Fixed 11/5 (3da8441):** remove-ads and reprocess.yml no longer use apt. `imageio-ffmpeg==0.6.0`
  (static ffmpeg 7.0.2; 0.7/0.8 were days old) is in requirements.txt and the jobs export
  `$FFMPEG`, which process.py already read. Test run 11/5: "Install tools" 13 s, the cut worked
  (10:54 sample); its test episode, transcript and cut list were trashed and the feed rebuilt.
  The 11/5 Musers itself ran on the old step, reached the feed at 9:57 AM CST. First real show on
  the new step: 11/5 Hardline, "Install tools" 16 s, removed 1:34:35 of 4:03:59, in the feed 7:22 PM. The record job
  still apt-installs in the background (it has hours to spare); move it to the same package if
  that ever bites.
- Transcripts and cut lists land in Drive as `audio/mp4`: `drive-upload.gs` sends
  `X-Upload-Content-Type: audio/mp4` for every upload. Fold a fix (pass the type through) into
  the next Apps Script change rather than asking Sean to redeploy for this alone.
