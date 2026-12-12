# OnlyFlakes ❄️

**Exclusive content from the coldest creators on the internet.**

👉 **[See the vision on one page](https://claude.ai/artifact/SXPcJR4mNBE5fzFMvUo6e9)**

## The pitch

Snowmen and snowwomen are seasonal creators. Each one has about three weeks to build a fanbase before they melt. You subscribe to your favourites, unlock their "spicy" content and tip in snowballs to keep them going.

The joke is that the "spicy" content is just accessories. For a snowman, the scarf comes off and the carrot gets repositioned. For a snowwoman, the earmuffs come off, she gets new pinecone earrings, or her beret is tilted at a daring angle. Everything stays PG.

## The killer feature: the Melt-o-Meter

Every creator lives in a real city, such as Geneva, Oslo, Zürich, Reykjavik, Tromsø, Dubai (for chaos) or Sydney, where December is summer and they melt instantly. The app pulls the live temperature for each city from Open-Meteo, which needs no API key.

- **Below 0°C:** confident, flirty posts ("just got a fresh layer of powder 😏")
- **Around 0°C:** posting gets desperate ("subscribe before it's too late")
- **Above 0°C:** the profile slowly turns into a puddle with a carrot in it. The account says **"Melted. Gone but not forgotten."**

Tipping snowballs adds mass, and more mass buys the creator more time.

## Snowmen and snowwomen

Every creator is a snowperson, either a snowman or a snowwoman. Melting, tipping and posting work the same for both. What changes is how they look and how they talk.

| | Snowman | Snowwoman |
|---|---|---|
| Body | Three stacked snowballs | Three snowballs, with a wider base flared like a skirt |
| Headwear | Top hat, beanie, bobble hat | Beret, earmuffs, bow, tiara |
| Face | Coal eyes, carrot nose | Coal eyes with lashes, carrot nose, red berry smile |
| Extras | Scarf, pipe, coal buttons | Scarf, coal necklace, pinecone earrings |
| Spicy unlock | Scarf off, carrot repositioned | Earmuffs off, new earrings, beret tilted |

Ideas that come with having both:

- **Feed tabs:** All, Snowmen, Snowwomen.
- **Collab posts:** two creators from the same city post together ("Geneva power couple 🥶") and melt at the same rate.
- **Leaderboard:** "Top Creators This Winter" with a ranking for each kind, based on how long they survive.
- **Personality:** each creator has their own persona, and the AI writes in their voice.

## How it works

- One web page, deployed on Vercel.
- Snowpeople are drawn from parameters (kind, headwear, scarf colour, number of buttons, how melted), so no image generation is needed.
- An AI writes each creator's bio and posts, using their persona and the live temperature in their city.
- Subscriptions and your snowball balance are saved in your browser.
- Pre-written posts for every mood are the backup, so the demo still works if the AI doesn't respond.

## How we split the work

There are four roles, and each person owns one part.

| Role | Owns |
|---|---|
| **Art** | Drawing snowmen and snowwomen, and the melt animation |
| **Brains** | Live weather, the melt formula, the Melt-o-Meter, tipping and saving data in the browser |
| **Copy** | AI-written bios and posts, plus the backup posts for every mood |
| **Deck** | App layout, feed, profile pages, blurred premium posts, the "Melted" state, leaderboard and deploy |

With three people, Copy also takes the leaderboard and Deck also takes the backup posts.

**Ground rules:** in the first 10 minutes, everyone agrees on what a creator, a post and a "look" contain. After that, each person works on their own branch and in their own part of the project. There are two merge points.

## 2-hour plan

| Time | What happens |
|---|---|
| 0:00–0:10 | Everyone together: agree on the shared definitions and set up the project |
| 0:10–0:40 | Snowman drawing, weather, AI prompts and the feed layout, all in parallel |
| 0:40–1:10 | Snowwoman drawing and melt animation, tipping, backup posts, profile pages and the paywall |
| 1:10–1:30 | **First merge**: put it all together and fix the seams |
| 1:30–1:50 | Spicy variants, collab posts, the "Melted" state and the leaderboard |
| 1:50–2:00 | Polish, deploy, and rehearse the demo (open Dubai or Sydney first) |

## Stretch goals

- **DM your creator:** a chat persona whose replies get shorter as it melts.
- **Creator mode:** upload a photo of your real snowman or snowwoman and the AI gives it a persona and a look.
- **Snowball fight:** two creators' fans compete with tips, and the loser melts first.

---

This would also make a good live-build demo for a December SAIC meetup.
