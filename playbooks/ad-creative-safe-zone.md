# Ad creative safe zone ("green zone")

[Back to overview](../README.md)

Every ad image keeps its text where the platform's own layers can't reach it: Meta's automatic creative edits, CTA bars, captions, the page name and the Reels icons.

| Format | Size | Keep text out of |
|---|---|---|
| Stories and Reels, 9:16 | 1080 x 1920 | top 14%, bottom 35%, 6% on each side |
| Feed, 4:5 | 1080 x 1350 | a 4% margin on every edge |
| Feed and carousel, 1:1 | 1080 x 1080 | a 5% margin on every edge |

On Reels the caption, page name and button cover the bottom third, and the like and share icons run down the right side. So on 9:16 the headline, villa line, date and web address all sit in the middle band.

## How I build and check

1. Each placement gets its own image: 4:5 for feed, 9:16 for stories and Reels. Never let the platform crop one into the other.
2. Shade only the band behind the text, so the rest of the photo stays bright. On a busy photo, such as a neon-lit pool, I keep the band narrow and let the pool show.
3. Before anything goes live, I render a check sheet with red lines at the safe-zone edges on every 9:16 and fix anything that touches a line.
4. All of Meta's automatic creative features stay off (text overlays, templates, image touch-ups, enhanced CTA, music and the rest), and I confirm that through the API after upload.
5. After swapping a creative through the API, I check Ads Manager for leftover drafts. If someone publishes an old draft, the old images come back.

## Never

- Text in the bottom third of a 9:16.
- Turning on automatic creative enhancements to "improve" an ad.
- Shipping a story or Reels image without the red-line check.
