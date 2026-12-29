# Reels auto-scheduling rules (Metricool brand 9169529, Instagram)

- Slots: every day at 09:00, 12:00, 15:00, 18:00, 21:00, timezone Asia/Riyadh (5 reels a day, every 3 hours).
- Slot number n: n = (days since 2026-12-23) * 5 + slot position (0 = 09:00 ... 4 = 21:00).
- Reel for slot n: `reels.json` → order[n % len(order)]. Cycle = n // len(order) (cycle 0 = first pass).
- Video URL: https://raw.githubusercontent.com/TamerAlgoo/helhasah-reels/main/<file>
- Post: Instagram REEL, showReelOnFeed true, autoPublish true, isAiGenerated true (false only for sahabi-hudhafa),
  text = caption. From cycle 1 on, rewrite only the FIRST line of the caption as a new hook with the same meaning
  (keep the rest and the hashtags), so repeated reels don't carry identical captions.
- Keep the next 72 hours filled: list scheduled posts in Metricool, schedule only slots that have no post yet,
  never a slot in the past, never two posts in one slot. Already scheduled by hand: 2026-12-23 09:00 → 2026-12-25 21:00 (n = 0..14).
- Product reels (id starting with `raff-`, `"product": true`): also send `firstCommentText` = the entry's `first_comment`
  (the link to the free tools).
- 2026-12-23 the order was rebuilt (n = 0..14 unchanged): from 2026-12-26 one story episode a day in 3 parts
  (`episode_part`: 09:00 part 1, 12:00 part 2, 18:00 part 3), the product reels at 15:00, a regular Short at 21:00.
  Order now has 124 reels (82 Shorts + 8 products + 30 episode parts + 2 year-end recaps at n=39 (2026-12-30 21:00) and n=44 (2026-12-31 21:00) + reels-go-viral n=19, claude-montage n=24).
  To put a new reel on a chosen day: swap it into a regular-Short slot that is not scheduled yet and append the old one to the end.
  New reels later: append at the end only (never insert before a slot already scheduled).
- No background music, ever (do not set audioConfiguration).

# YouTube (same Metricool brand 9169529, YouTube channel connected; asked 2026-12-26)
- Shorts: 3 a day at 13:00, 17:00, 21:00 Asia/Riyadh from 2026-12-27. Slot m = (days since 2026-12-27) * 3 + slot position
  (0 = 13:00, 1 = 17:00, 2 = 21:00); seq = reels.json order without the ids in youtube.json shorts.posted_first
  (posted early, on 2026-12-26 at 16:00/18:00/21:00); video = seq[m]. NO repeat on YouTube (the user asked to post
  everything once "until it ends"): when m >= len(seq) leave the slot empty, until new entries are appended to reels.json.
  Post: providers youtube, youtubeData {"type":"short","privacy":"public","madeForKids":false,"isAiGeneratedContent":true,
  "category":"HOWTO_STYLE","title": <first caption line, max 92 chars> + " #Shorts","tags":[hashtags without #]},
  text = the caption without "#reels", plus "#Shorts". Product reels: put their `first_comment` line in the text (YouTube has no first comment here).
  From cycle 1 on, rewrite the title's hook like on Instagram. autoPublish true, draft false, media = the raw URL of the file.
- Long videos: `youtube.json` → long.order, one every Monday and Thursday at 19:00 Asia/Riyadh from 2026-12-28
  (k = number of Mondays+Thursdays from 2026-12-28 up to that day, 0-based; video = long.order[k]; no repeat: stop after the last).
  youtubeData {"type":"video","privacy":"public","madeForKids":false,"isAiGeneratedContent":true,"category":"EDUCATION",
  "title": title,"tags": tags}, text = description, media = raw URL of file, videoThumbnailUrl = raw URL of thumb
  (if Metricool rejects the thumbnail, send the post again once without it).
- Already scheduled by hand: Shorts m = 0..8 (2026-12-27 → 2026-12-29), the 3 posted_first on 2026-12-26, and long k = 0, 1 (2026-12-28, 2026-12-31).
- Same safety rules: never a past slot, never two posts in one slot (check existing YouTube posts first), never music.

# Planner promos (Gumroad «مخطط ٢٠٢٧», added 2026-12-27)
- promo-sara-goals, promo-khalid-salary, promo-faisal-ramadan: appended to reels.json (Instagram cycles them like the rest; they carry
  first_comment with the Gumroad link). Posted early by hand off the slot grid: Instagram 19:30 and YouTube 10:00 on 2026-12-28/29/30.
  They are in youtube.json shorts.posted_first, so the YouTube sequence skips them. On YouTube put `yt_link` in the description text.

# Planner promo REPEATS (asked 2026-12-27: reach as many buyers as possible)
- Off the grid, so no slot clashes: Instagram 19:30 and YouTube 11:00 (the user's own posts sit at 10:00). Each repeat has a new first
  caption line. Faisal's video has a "days left to Ramadan" counter, so each date uses its own file reels/promo-faisal-ramadan-d<N>.mp4
  (N = days from the posting date to 2027-02-08, 1 Ramadan 1448 Umm al-Qura). The scheduled task must NOT add more of these.
- Metricool limit: 200 scheduled posts per calendar month. January 2027 is full (bulk fill 2026-12-27). Repeats that did not fit moved
  to 2027-02-01..06. Plan new posts with this cap in mind (leave room in each month).

# From 2027-02-01: 4 regular reels a day + a daily planner ad (user's choice 2026-12-28, Metricool cap 200 posts/month)
- Instagram regular slots become 09:00, 12:00, 15:00, 18:00 (21:00 dropped). Slot index n keeps counting: up to 2027-01-31 there are
  5 slots a day from 2026-12-23 (n = 0..199), from 2027-02-01 4 a day (n = 200 + 4*(days since 2027-02-01) + slot position).
  reel = order[n % len(order)] as before.
- Daily ad: promo_daily.json lists every post (Instagram 19:30, YouTube 11:00) to 2027-03-31, with the user's own voice (files *-v3.mp4).
  After Ramadan starts (2027-02-08) only Sara/Khalid rotate (Faisal's video counts down to Ramadan).
- 2026-12-29 Claude content kit ads (Gumroad https://malycraft6.gumroad.com/l/axpkzh): reels/kit-*-v2.mp4 (user's voice + SFX).
  In promo_daily.json from 2027-02-06 every other non-Faisal date uses a kit ad (noura → aziz → reem) in the same IG 19:30 / YT 11:00 slots,
  so the number of posts does not change (Metricool 200/month cap). Dec 31 posts switched to kit-noura by hand.
