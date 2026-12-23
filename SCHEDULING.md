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
