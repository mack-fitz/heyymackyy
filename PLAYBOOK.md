# @heyymackyy playbook (AI photo account)

Scheduled runs read this whole file first. This account is separate from the golf clip pages:
different Zernio profile, different repo, different voice. Never cross-post or mention the golf accounts.

## Accounts (Zernio)
- **Instagram only — the X account is now @allthingsmacky_, never post there.** (Mack, Dec 10 2026: X account
  6acc660deb5aada570f94a4e, formerly @heyymackyy, was repurposed for her allthingsmacky cluster. Never post, schedule or
  add anything to it from this account's runs. If a heyymackyyy post has an X/twitter entry, remove the X entry and keep
  the Instagram one. Every X/twitter mention below is HISTORY.)
- Instagram @heyymackyyy: account ID 6ae3a47ccb3d8f16f0ac324e (connected Oct 29). Same Zernio profile
  6acc65bd97b2d869b209c7c9. Never use or mention @moremackygolfs, @mackygolfs, @mackthegolfer or mackyyaps.

## What the content is
- AI images of Mack (made with FoxyAI), mostly bikini and gym wear, mostly 4:5 portrait.
- Mack drops them into Dropbox `/abmclip`. Files named `..._1.jpeg`, `..._2.jpeg` with the same
  prefix are one photo set (same shoot); use sets for carousels on Instagram and for X threads or
  multi-image posts. Skip exact duplicates (same name with " (1)", or identical size + prefix).
- Ignore subfolders and anything that isn't an image.

## Voice (captions)
- Silly and flirty. Punny, playful, a little unserious. Lowercase is fine.
- Not cheesy, not "AI-sounding": no inspirational quotes, no "living my best life", no emoji walls,
  no hashtag piles, no "link in bio". Max 1 emoji, often none.
- Short: usually under 12 words. Examples of the feel: "gym said leg day. i said beach day",
  "sun's out, buns... also out", "rating my form 10/10 for no reason", "do these shorts make me look
  like i skipped cardio", "lifeguard on duty (not certified)".
- Never mention OnlyFans, subscriptions, prices or "spicy" content in posts. The X bio
  ("angelbabymack on 0f") handles the funnel. No links in posts (X charges $0.20 per link post).
- Never explicit. If an image looks explicit (nudity, sexual pose), do not post it; list it in the
  message for Mack.

## WEEKLY FOLDERS + CADENCE (Mack, Sun Nov 29 — OUTRANKS everything below that conflicts)
- **Weekly folders** replace "Claude writes captions / picks the next video". Each week's posts are in Dropbox
  `/abmclip/week N <m-d>` (first: `/abmclip/week 1 11-30` = Mon Nov 30 – Sun Dec 6). Files are `<n> - <caption>.mp4`:
  n = posting order (1 = Monday … 7 = Sunday); caption = text after `<n> - ` with the extension removed, EXACTLY as she
  wrote it (spelling, punctuation, caps, emoji). NEVER write or change captions any more (the Voice section is retired).
  Post day n's video on that weekday. Always use the NEWEST week folder; a new folder's day 1 is the Monday in its name.
  `/abmclip/stockpile` and the loose FoxyAI_* files are NOT the queue: never post them unless Mack says so. If a week has
  no folder by Sunday, tell her (don't fill from stockpile). Track each folder's days in state/videos.json `weeks`.
- **Cadence:** ONE post a day on Instagram only (X retired Dec 10, see top), MORNING ~7:00–8:00am MT (vary the minute).
  **Mack approved Dec 8, 2026: IG @heyymackyyy's followers are mostly online 4–9am MT, so the slot moves from the Nov 29
  11:00am–2:00pm midday window to ~7–8am MT; X @heyymackyy posts the same item at the same time.** Keep the next 3 days
  scheduled. Anything else scheduled on a day that has a weekly video gets deleted (weekly video wins); a weekly post
  outside 7–8am gets moved into it. Never the same video twice on the same account. If today's window has passed when
  scheduling today's post, post it ASAP today. (Dec 8: nothing was scheduled — no week 2 folder yet — so nothing moved.)
- **Video handling:** her file as the IG Reel (shareToFeed true) and the X video; vertical, highest quality, no added
  text; look at frames + AI check (obviously broken = don't post, tell Mack which file, don't swap). Trim only dead
  time in the first ~1–2 s if there's no motion. X needs H.264 SDR (re-encode once if needed). AI label ON (see "AI label" below).
- **Upload:** clips relay links mode (inbox/relay_links.tsv, `#branch scratch/heyymackyy-<mmdd>`, Dropbox download_link
  URLs) → presigned URL per file → clips inbox/zupload.tsv → wait for "zupload done" + 200 → publicUrl in the post →
  posts_get to verify → delete the scratch branch (push clips inbox/relay.txt `#delete scratch/heyymackyy-<mmdd>`).
- **AI label ON every post (Dec 7, 2026 — replaces the Nov 3 "no AI label" rule):** these are AI-generated (FoxyAI) videos of
  Mack, so every post carries the platform's AI disclosure. Instagram entry: platformSpecificData `isAiGenerated: true`
  (Zernio's IG key; it ignores `madeWithAi`). X entry: platformSpecificData `madeWithAi: true`. Facebook (if ever added):
  `isAiGenerated: true`. Never strip AI metadata from these files. Set it on any scheduled post you create or touch.
- **Not a conflict: "12 Days of Macky Christmas" STORIES Dec 13–24** (Mack approved Dec 4, run from the clips repo, RULES.md
  section on it): one 6–9am story/day on 7 accounts incl. IG heyymackyyy (externalId xmas-day01..12). They are stories,
  not feed posts: do NOT delete or edit them, and don't count them as "something else scheduled" against the weekly reel.
  With the reel now at ~7–8am, keep the reel at least ~10 minutes away from that day's story time.

## Pace and timing (Mountain time) — Mack, Oct 29 (HISTORY where it conflicts with the section above)
- ONE post a day, in the evening between 6:00pm and 8:00pm MT. Vary the minute. No morning posts.
  If more than one post per day per account is ever scheduled, keep the evening one and delete the
  extras so those images go back in the pool.
- The daily post is the SAME post on X and Instagram: one Zernio post with both platforms, same
  caption and media.
- **Carousels:** images from the same set (same outfit / look / shoot, whether or not the file names
  share a prefix) post together as ONE carousel post. Instagram up to 10 images, X up to 4 (if a set
  has more than 4, give X the best 4 via customMedia). Prefer one carousel per matching set over
  spreading a set across many posts. Every image in a carousel must pass the AI check; drop any that
  fail (and drop one that breaks set consistency, e.g. different earrings).
- **AI label:** HISTORY — the Nov 3 "no AI label" rule is replaced by "AI label ON every post" above (Dec 7, 2026).
- **Instagram = slideshow Reels, X = images (Mack, Nov 4; starts with the Nov 4 post).** Each daily
  post stays ONE Zernio post with both platforms: X uses the post's images (mediaItems, carousel up
  to 4); the Instagram entry gets `customMedia` = one video built from that post's images, which
  Instagram publishes as a Reel (no contentType needed; platformSpecificData {shareToFeed: true}).
  Build it with `python3 tools/reel.py out.mp4 img1 [img2 ...]`: 1080x1920 H.264 30fps, each image
  fit to 9:16 over a blurred copy (no cropping of her face/body), gentle slow push-in, ~2.5-3 s per
  image with 0.4 s crossfades (a single image runs 6 s), total ~5.5-10 s, no burned-in text.
  Audio: if Dropbox `/abmclip/music` exists and has royalty-free tracks Mack added, relay one and pass
  `--music track` (rotate; never the same track two days running; record the track in the
  schedule.json entry as `music`; the script fades out the last 1.5 s). Otherwise silent (the
  script adds a silent AAC track so Instagram accepts it). Never add music from anywhere else.
  Upload: the workspace can't reach media.zernio.com, so use the mack-fitz/clips "zupload" workflow
  (clips RULES.md / .github/workflows/zupload.yml): push the mp4(s) to a scratch branch
  `scratch/heyymackyy-reels-<mmdd>` (never main; clean tree via hash-object + mktree + commit-tree),
  get `media_get_media_presigned_url` (video/mp4, size) per file, push clips inbox/zupload.tsv lines
  `<branch>\t<file>\t<uploadUrl>\tvideo/mp4`, wait for "zupload done" and HTTP 200 in
  clips state/zupload_log.tsv, then set the IG customMedia to the publicUrl (Zernio copies it to
  permanent storage when the post is saved). Verify with posts_get. If the upload fails, retry once
  with a fresh presigned URL; if it still fails, post the images to IG as before and say so.
- **AI VIDEO FIRST (Mack, Nov 12; outranks the slideshow rule above).** Mack now makes AI video clips
  (e.g. FoxyAI_Video, the hallway reel) and puts them in Dropbox /abmclip. Real-motion video reels did
  4-9x better than photo slideshows (hallway video 486 views / 37% skip vs slideshows 18-121 views /
  64-93% skip). Every NEW unposted video in /abmclip takes the NEXT open daily slot, ahead of any
  slideshow. Post the video itself as the IG Reel (shareToFeed true) and as the video on X. Trim dead
  time at the start so there's motion from the first frame (hallway clip: cut the opening ~2 s), keep it
  vertical, highest quality, no burned-in text; look at frames and run the AI-artifact check (drop it if
  obviously broken). Videos keep their own audio unless it's broken (then a /abmclip/music track or
  silence). Already-scheduled slideshow posts 2+ days out may be swapped for a new video (their images
  go back in the pool). Only on days with no unused video, fall back to a slideshow reel.
- **ALL VIDEOS THIS WEEK (Mack, Nov 14; outranks the fallback line above while it applies).** Mack is
  making only AI videos this week. Every day uses an unposted video, one a day, same post on X + IG.
  If there is no unused video for a day, post NOTHING that day (no slideshow fallback) and tell Mack
  how many more videos are needed. Replace any already-scheduled slideshow with a video (images back in
  the pool) or delete it if there aren't enough videos. The video pool and its planned order live in
  state/videos.json; relayed videos are NOT kept in images/ (git rm inbox/media after copying them out;
  the "Fetch inbox media" commit in state/videos.json still holds them). Dashboard thumbnails for video
  posts go in thumbs/video_<id8>.jpg with `kind: "video"` on the schedule entry.
- Don't reuse an image on the same platform within 30 days. Prefer images never posted. Because each
  slot posts to both, an image posted on X in the last 30 days can't be used even if it's new to IG.
- Keep at least 3 days of posts scheduled ahead when there's enough content.

## X settings
- Posts are not explicit, so don't mark them sensitive. If X ever flags or limits the account,
  tell Mack.

## Fix it yourself (Mack's standing rule)
Mack should never have to tell you to circle back. Every run, before messaging her:
- **Failed posts:** find them (posts_list_failed, and any post in this account's schedule whose
  status is failed/error). Fix the cause (re-encode or shrink media, swap a broken media URL for a
  pinned-commit raw URL, re-crop, shorten a caption) and reschedule into the next open slot, or the
  same slot if it hasn't passed. Retry transient errors once; if it fails again, change approach.
- **Empty slots:** every evening for the next 3 days must have a post. Fill any gap.
- **Bad content:** anything that breaks the rules here (AI tells, wrong crop, cut mid-word, hook
  under the audio bar) gets replaced or re-edited before it goes out.
- **Disconnected account / expired token:** this is the one thing you can't fix — tell Mack
  exactly what to reconnect.
- In the message, report fixes as done ("Thursday 8pm was empty — filled it with X"), not as
  questions. Only ask Mack for things you truly can't do.

## Mack's review
Everything scheduled shows on the dashboard's "Up next" queue. Mack may look and ask for changes
in chat; if he says nothing, proceed as planned. Never wait on his approval to post.

## Daily pipeline
1. Clone this repo (add_repo mack-fitz/heyymackyy with push access; git clone --depth 1).
2. **Relay new images:** list Dropbox `/abmclip` (non-recursive). For files not in
   state/processed.json, write their NAMES (one per line, names only, never URLs) to
   inbox/want.txt, commit, push. The fetch-inbox workflow downloads the shared folder using the
   DROPBOX_FOLDER_URL repo secret, puts those files in inbox/media/ and pushes ("Fetch inbox
   media"). Never commit Dropbox links (GitHub blocks the push). Poll `git fetch` until that commit
   lands, pull, check inbox/failed.txt, then `git mv` each file into images/ (keep names), record
   its Dropbox ID in state/processed.json, `git rm` inbox/failed.txt if present, commit, push.
   Images in images/ are served to Zernio from
   https://raw.githubusercontent.com/mack-fitz/heyymackyy/main/images/<name> (URL-encode spaces).
   If the relay step fails, say exactly which step failed and the error text in the message, and
   keep scheduling from images already in images/.
3. **Look at the images** you're about to post (Read them) before writing captions, so the caption
   fits the photo. Crop to 4:5 only if an image is not already 4:5 (center crop, keep the face).
   **AI check is mandatory, every image, every time** (Mack: "don't let things look too AI").
   View the full image AND zoomed crops of each hand, arm, the legs/feet and any mirror. Reject if
   ANY of these: extra or missing arms, legs, hands or fingers (count them: 2 arms, 2 hands,
   5 fingers each where visible); fused, bent-wrong or melting fingers; a hand not connected to an
   arm; a phone grip that makes no sense; a mirror reflection that doesn't match the pose; warped
   straight lines (door frames, racks, tiles) near the body; garbled text or logos; duplicated
   straps or jewelry; waxy, over-smoothed skin; mismatched eyes or earrings. When in doubt, skip.
   Add rejects to `rejected` in state/posted.json with the reason, never post anything listed
   there, and mention rejects in the daily message.
4. **Schedule** with Zernio posts_create_post (scheduled_for in UTC; MT = UTC-6 now, UTC-7 after
   Nov 1). X: platform twitter, accountId above, media_items with type image. Record each post
   in state/schedule.json and state/posted.json, commit, push.
   **Dashboard** (https://claude.ai/artifact/RED3oyrsVPiYhsTJZyTpDK): after any scheduling change run
   `python3 tools/upnext.py /tmp/upnext.json`, upload it as an asset to the dashboard (Artifact
   publish with asset: true), and update `datasets/upnext` source.url + updated (read it first for
   if_version). Refresh `datasets/queue` the same way. Use a `note` on a schedule entry for
   anything Mack should see on the card (e.g. "swapped in: original had a weird hand").
5. **Message Mack** (SendUserMessage), short: what's scheduled today (times MT, caption each),
   yesterday's X numbers (impressions/views, likes, follows if available), how many unposted
   images are left and how many days that covers (warn under 5 days), anything skipped or failing.

## Macky To Do page
**Macky To Do** (https://claude.ai/artifact/NkJnRhgLLfSWz1XXfHbQ79): every run, ArtifactData `update` this account's doc in collection `queues` with `days_left` (number), `detail` (one plain line: what is left and the pace) and `updated` ("Mon D"). Sundays: add 2-3 new docs to `ideas` (fields order, title, where, effort, what, why) that fit Mack's masc/dry/silly vibe. Doc id(s) for this repo: heyymackyy.

Base Camp schedule (same page): every run, ArtifactData `set` collection `schedule`, doc id(s) heyymackyy, to `{items: [{date: "YYYY-MM-DD" (Mountain), time: "HH:MM" 24h Mountain, caption, where?}]}` covering today and tomorrow for that account. The page is now named "Base Camp".
