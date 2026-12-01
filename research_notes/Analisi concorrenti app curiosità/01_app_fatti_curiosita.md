# Consumer "daily facts / fun facts / curiosity" apps: app-by-app dossier and what users say

Data collected on 2026-12-01. Sources:
- **Apple App Store (US) listings:** star rating and rating counts, in-app purchase price lists, supported languages, version history and descriptions, read from the HTML of `apps.apple.com/us/app/id…`.
- **Exact US rating counts and release/update dates:** taken from the public iTunes Search API (`itunes.apple.com/search?...&country=us`).
- **App Store review text:** taken from Apple's public customer-reviews RSS feed, sorted by most recent: `https://itunes.apple.com/us/rss/customerreviews/page=N/id=ID/sortby=mostrecent/json`. It gives at most 50 reviews per page and 500 per app. Dates in square brackets are review dates.
- **Google Play listings:** `play.google.com/store/apps/details?id=…&hl=en&gl=US`, giving install band, rating, review count, last update, the "Contains ads" flag, the IAP price range and the 3 reviews shown on the page.
- **Third-party estimates:** AppGoblin (`appgoblin.info/apps/…`) gives model-based install, MAU and revenue estimates. They are not audited, so treat them as order-of-magnitude only.
- **Other sources:** Product Hunt, MobileSyrup, Wikipedia, AlternativeTo and Starter Story / podcast pages for traction claims.

Limitations:
- Reddit could not be fetched: the web search tool blocks reddit.com and the Reddit JSON API returned HTTP 403. So **no Reddit quotes are included**.
- No public Sensor Tower or Appfigures figures were found for any of these apps.

**Important caveat on ratings.** Star averages (for example 4.77★ on 70k ratings) are heavily inflated by in-app rating prompts. Recent *written* reviews are much more negative. Of the last 500 written US reviews of the market leader (Monkey Taps "Facts"), 233 are 1–2★. Read the averages and the written-review themes as two different signals.

---

## Q1. App by app: who they are, how they work, and what users praise and complain about

### Takeaway
The category has three parts:
- **One large, monetized incumbent:** Monkey Taps' "Facts – Daily Random Trivia", with about 71k US ratings and an estimated 4.9M iOS installs.
- **A second tier with hundreds of thousands to about 1–3M installs:** Ultimate Facts / Daily Fun Facts, Daily Insights Studio's fact apps, Nerdish, Kinnu.
- **A long tail:** many 2025–2026 indie and AI-built apps, often named "Curio…" or "Curiosity…", with 0–20 ratings.

Across almost every app with enough reviews, users like the idea ("better than TikTok", widgets, conversation starters). The written complaints focus on false or AI-sloppy facts, repetition, aggressive trials and paywalls, and ads.

### Cited Findings

#### A. Established / large apps

**1. Facts – Daily Random Trivia (iOS) / "Daily Random Facts" (Android). Developer: Monkey Taps (also makes "Motivation" and "Vocabulary").**
- **Platforms:** iPhone, iPad, Apple Watch and iMessage; Android. English only. Rated 13+. The listing says it "Contains Advertising". Released 2014-10-15; latest version 7.10.0 (Nov 18, 2026), with weekly-ish updates whose notes all read "New themes and tons of new facts!". It ranks #97 in Reference (US). — [App Store](https://apps.apple.com/us/app/id924977069); [iTunes Search API](https://itunes.apple.com/search?term=daily+facts&entity=software&country=us&limit=25)
- **Ratings:** iOS US 4.77★ from 70,695 ratings ("4.8, 71K Ratings" on the page). Android 4.8★, 14.9K reviews, 500K+ downloads, updated Nov 25, 2026, contains ads, IAP $0.99–$99.99. — [App Store](https://apps.apple.com/us/app/id924977069); [Google Play](https://play.google.com/store/apps/details?id=com.hrd.facts&hl=en&gl=US)
- **Price list (US) shows many A/B price points:**

  | Plan | Price(s) |
  |---|---|
  | Annual | $14.99, $23.99, $35.99, $47.99 |
  | Monthly | $4.99, $9.99 |
  | Lifetime | $19.99, $99.99 |
  | "Facts Premium" | $8.99 |

  — [App Store](https://apps.apple.com/us/app/id924977069)
- **Format:** a swipeable feed of one-line facts by category (human body, history, animals, life hacks, trivia Q&A). The app also offers home and lock-screen widgets, themes and backgrounds, a personalisation questionnaire at onboarding, and an "info/source" link on each fact. Premium unlocks categories and customisation. — [App Store](https://apps.apple.com/us/app/id924977069); reviews below.
- **Traction estimate:** AppGoblin estimates about 4.9M iOS installs, 99K ratings (global), 534K MAU and "$50K+ monthly revenue est.", split 32% IAP and 68% ads. It adds about 18K installs per week. Android: about 906K installs, 27K MAU, "<$10K" per month. — [AppGoblin iOS](https://appgoblin.info/apps/924977069); [AppGoblin Android](https://appgoblin.info/apps/com.hrd.facts)
- **Theme counts in the last 500 written US reviews (2022-09 to 2026-11):** 233 are 1–2★ and 165 are 5★.

  | Theme | Mentions | Of which in 1–2★ reviews |
  |---|---|---|
  | False / inaccurate facts | 104 | 79 |
  | Paywall / subscription | 69 | — |
  | Repetition | 53 | — |
  | Trial / charge / refund issues | 46 | — |
  | Sources / links | 42 | — |
  | Widget | 33 | — |
  | Sexual / inappropriate content | 22 | — |
  | Ads | 14 | — |
  | Explicit "AI" | 9 | — |

  Own keyword count on the [reviews RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=924977069/sortby=mostrecent/json), pages 1–10.
- **PRAISE:**
  - "scrolling thru fun facts is far better than tiktok … obbsessed with the customization, widget colors, personalized funfacts" [5★, 2026-10-06]
  - "I love having the widget for this app on my screen" [3★, 2026-10-20]
  - "Worth the $15 a year" [5★, 2026-09-07]
  - "truly one of the best free versions of apps" [5★, 2026-11-17]
  - "works well in visual design, variability, and aesthetics" [3★, 2025-09-25]

  — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=924977069/sortby=mostrecent/json)
- **COMPLAINTS (wrong facts / no sources):**
  - "This app just straight up makes stuff up. Got a fact saying if I inhaled a pea it would sprout in my lungs" [1★, 2026-11-29]
  - "Some facts are from a source that doesn't provide credible sources and some facts don't have working links" [2★, 2026-11-20]
  - "I see you use Wikipedia as your source, and that's where you go wrong" [1★, 2026-10-07]
  - "most facts with links to back them up are expired or take you to brightside or some other slop clickbaity site" [2★, 2026-10-01]
  - "articles published of closer to 20 years ago" [3★, 2026-10-26]
  - "There is no way to report these to the developers" [1★, 2026-08-21]

  — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=924977069/sortby=mostrecent/json)
- **COMPLAINTS (AI / quality decline):**
  - "I've noticed lower quality, AI-generated facts without any oversight" [2★, 2026-08-11]
  - "Not sure if they made budget cuts and are utilizing AI instead now, but it doesn't feel as authentic" [3★, 2026-10-21]
  - "Most of these facts appear to be a bad AI summary of an article … a real article that actually disproves the fact" [2★, 2024-05-28]
  - "Great but needs an editor … a lot of grammatical errors!" [4★, 2026-11-20]
  - "Most of it is 'soft' facts … 'the smarter a person is the messier their handwriting is!'" [2★, 2026-10-14]

  — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=2/id=924977069/sortby=mostrecent/json)
- **COMPLAINTS (repetition):**
  - "it seems to cycle the same couple dozen facts on the widget" [3★, 2026-11-28]
  - "started giving the same facts over and over after about a month" [2★, 2026-09-24]
  - Android: "the same roughly 10 facts or so just cycle exhaustingly … the widget is a ridiculous, buggy mess" [3★, Sep 14, 2026]

  — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=924977069/sortby=mostrecent/json); [Google Play](https://play.google.com/store/apps/details?id=com.hrd.facts&hl=en&gl=US)
- **COMPLAINTS (trials / paywall / billing):**
  - "Answer 100 questions and customize the app just to find out you get 3 days free" [1★, 2026-11-01]
  - "I did the free trial, even cancelled before my trial ended but they are still charging" [1★, 2026-11-27]
  - "it said $0.00 billed today … they immediately took the whole $33" [1★, 2026-09-27]
  - "EVERYTHING custom = paid … doesn't even let me have a basic, plain background without paying" [1★, 2026-09-11]
  - "there is ZERO way to contact them" [1★, 2026-11-15]
  - "no … account that you can use to switch between devices" [1★, 2026-11-28]

  — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=924977069/sortby=mostrecent/json)
- **COMPLAINTS (native ads, content filtering, misleading marketing):**
  - "4 of the first 10 'facts' I saw were ads for products. They didn't say they were ads … after I paid" [3★, 2026-11-07]
  - "Just Ads Now" [1★, 2026-09-10]
  - "I intentionally did not select the category, so I should NEVER see sexual content" [2★, 2026-09-23]
  - A 14-year-old reported "sex, weed, orgasms" facts in the 13–17 setting [1★, 2026-08-16]
  - "The add make it look like you can have a dynamic lock screen … Nothing like their advertisement" [1★, 2026-11-10]

  — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=924977069/sortby=mostrecent/json)
- **Status:** very active, with releases every 1–2 weeks in Oct–Nov 2026. — [App Store](https://apps.apple.com/us/app/id924977069)

**2. Ultimate Facts. On iOS it is listed as "Daily Fun Facts: Did You Know?" by Zipo Apps Ltd.; on Android it is "Ultimate Facts – Did You Know?" by Prometheus Interactive LLC (earlier Viyatek).**
- **Ratings:** iOS US 4.77★ from 1,088 ratings. Released 2019-10-11; last update 2.0.9 on Sep 4, 2026. Android 4.8★, 46.6K reviews, 1M+ downloads, contains ads, IAP $0.99–$99.99, last update Apr 29, 2026. — [App Store](https://apps.apple.com/us/app/id1477824910); [Google Play](https://play.google.com/store/apps/details?id=com.viyatek.ultimatefacts&hl=en&gl=US)
- **Ownership:** the iOS listing's ownership history (Viyatek → Zipo) is not documented publicly. Only the shared app ID and brand suggest a transfer. — [search summary / Modyolo dev page](https://modyolo.com/developer/viyatek)
- **iOS IAPs:**

  | Plan | Price(s) |
  |---|---|
  | Yearly | $29.99, $39.99 |
  | Monthly | $4.99 |
  | Lifetime | $44.99 |
  | "Access to locked content" | $8.99, $6.99, $4.99 |
  | "Premium Membership" | $19.99 |

  Reviewers repeatedly cite **$8.99/week**. — [App Store](https://apps.apple.com/us/app/id1477824910); [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1477824910/sortby=mostrecent/json)
- **Format:** short fact cards plus an "Article" page with a longer explanation and a resource link. Facts can be shown "when you unlock your phone" (lock-screen style). "All facts have audio recordings." The developer claims "Our editors meticulously check all the facts … academic papers, Wikipedia, History, National Geographic, Guinness World Records". — [App Store](https://apps.apple.com/us/app/id1477824910)
- **Traction estimate:** AppGoblin estimates Android at about 3.3M installs, 179K MAU and "$10K+ monthly revenue est." (32% IAP / 68% ads); iOS at about 91K installs and 5.5K MAU. — [AppGoblin Android](https://appgoblin.info/apps/com.viyatek.ultimatefacts); [AppGoblin iOS](https://appgoblin.info/apps/1477824910)
- **PRAISE:**
  - "The sources for all this neat information has been listed on every article I've read!" [5★, 2025-01-15]
  - "learn random things that have actual sources linked for credibility" [5★, 2024-02-14]
  - "great conversation starters" [5★, 2023-12-13]
  - "Most fact apps give you facts you already know, this one has the most varied and obscure facts and detailed explanations" [5★, 2025-09-16]
  - "as a teacher, I love using this app to share … as a Fact of the Day!" [5★, 2025-04-22]
  - "Make it a widget trust me" [5★, 2024-12-15]

  — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1477824910/sortby=mostrecent/json)
- **COMPLAINTS:**
  - "Poorly written AI articles … With a price tag of 8.99/week I find that unacceptable" [2★, 2026-11-27]
  - "Subscriptions getting out of hand: 8.99 a week" [1★, 2025-02-06]
  - Lifetime buyers betrayed by a rebrand: "paid a fair amount for a Lifetime subscription. Since their rebranding they now want $8 99 per week and their Purchase Restore … does not work" [1★, 2024-06-02]; "the app updated and now it's kicked me back to the free level" [5★, 2024-04-04]
  - Ads: "the free version advertisements are very long, invasive" [2★, 2024-12-27]; "an add everytime you read a fact" [2026-08-09]
  - Speculation presented as fact: "Half the time it's just speculation … 'According to urban myth,'" [1★, 2025-09-16]
  - Missing images: "All images have disappeared!" [3★, 2026-05-23]
  - "wish you could hide what you already seen" [4★, 2023-11-28]

  — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1477824910/sortby=mostrecent/json)
- **COMPLAINTS (Android):** "there is no way to search within the app" [3★, Nov 13, 2026]; "no ads for a week or two and then the ads show up" (Play Pass) [4★, Oct 9, 2026]. — [Google Play](https://play.google.com/store/apps/details?id=com.viyatek.ultimatefacts&hl=en&gl=US)

**3. Daily Facts: Random Fun Facts and Daily Psychology Facts (Daily Insights Studio, Android).**
- **Ratings and pricing:** Daily Facts has 4.6★, 1.92K reviews and 100K+ downloads, contains ads, IAP $20.99–$124.99, last update Oct 29, 2026. Daily Psychology Facts has 4.7★, 24.7K reviews and 1M+ downloads, contains ads, last update Nov 17, 2026. — [Google Play facts](https://play.google.com/store/apps/details?id=com.gvapps.facts&hl=en&gl=US); [Google Play psychology](https://play.google.com/store/apps/details?id=com.gvapps.psychologyfacts&hl=en&gl=US)
- **Traction estimate:** AppGoblin puts Daily Facts at about 300K installs, 1.1K MAU and 100% ad revenue; Daily Psychology Facts at about 4.4M installs and 28K MAU, both "<$10K" per month. — [AppGoblin](https://appgoblin.info/apps/com.gvapps.facts); [AppGoblin](https://appgoblin.info/apps/com.gvapps.psychologyfacts)
- **Reviews:** generic praise. Complaints: "some facts are already known"; "I can't use this app to read offline" [Nov 2026]. — [Google Play](https://play.google.com/store/apps/details?id=com.gvapps.psychologyfacts&hl=en&gl=US)

**4. Nerdish: Learn Something New (NERDISH OU). Adjacent format: roughly 10-minute micro-articles rather than one-liners.**
- **Ratings:** iOS US 4.77★ from 2,750 ratings, #34 in Magazines & Newspapers. Released 2021-06-26; last update 2026-11-07. Android 4.4★, 675 reviews, 50K+, contains ads. — [App Store](https://apps.apple.com/us/app/id1552613187); [Google Play](https://play.google.com/store/apps/details?id=io.nerdish.app&hl=en&gl=US)
- **Pricing:** annual $39.99 (sale $19.99–$29.99), monthly $4.99, quarterly $11.99. Free users unlock articles by watching rewarded ads. — [App Store](https://apps.apple.com/us/app/id1552613187)
- **Positioning:** "Articles we write ourselves … researched properly before it's written", "Audio for everything", "Historical photographs, archive material". — [App Store](https://apps.apple.com/us/app/id1552613187)
- **Traction estimate:** AppGoblin estimates iOS at about 228K installs and 6K MAU (100% IAP, declining), and Android at about 55K installs and 5.8K MAU ("exceptional growth"); "<$10K" per month. — [AppGoblin iOS](https://appgoblin.info/apps/1552613187); [AppGoblin Android](https://appgoblin.info/apps/io.nerdish.app)
- **PRAISE:**
  - "I was trying to swap TikTok with something easy and accessible and this it it!" [5★, 2026-11-24]
  - "I like that you can watch ads to continue reading the paid articals instead of getting a subscription!! Thank you for making this app work for broke people" [5★, 2022-06-11]
  - Android: "has a streak which I love" [3★, Nov 28, 2026]

  — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1552613187/sortby=mostrecent/json); [Google Play](https://play.google.com/store/apps/details?id=io.nerdish.app&hl=en&gl=US)
- **COMPLAINTS (AI and accuracy):**
  - "I realized that they use AI and some of the facts are wrong" [2★, 2026-08-15]
  - "it might even be marketed to you that they are AI free" [1★, 2026-08-11]
  - "Articles are obviously written by AI. Not a fan." [2★, 2024-11-09]
  - "quite a few typos and mistakes … hard for me to be confident with the material" [3★, 2025-09-15]
  - "no way to say 'this contains an error'" [3★, 2025-01-06]
  - "Great Topics Mediocre Writing" [3★, 2026-01-15]

  — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1552613187/sortby=mostrecent/json)
- **COMPLAINTS (thin catalog):** "I count less than 150 articles spread across 8 different categories" [3★, 2026-01-15]; "I have gone through a lot of the content in way less than a year" [1★, 2025-04-25]. — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1552613187/sortby=mostrecent/json)
- **COMPLAINTS (monetization and features):**
  - "i wish the listening option was free" [3★, 2026-11-22]
  - "My subscription is good until July 2026 … nerdish decided not to make it valid" [1★, 2025-10-15]
  - "I can't search for anything" [4★, 2025-08-23]
  - Android: "dark mode was free for everyone and not only premium users" [5★, Nov 13, 2026]
  - Political-bias complaints from both sides, e.g. "Liberal leaning" [2★, 2023]

  — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1552613187/sortby=mostrecent/json); [Google Play](https://play.google.com/store/apps/details?id=io.nerdish.app&hl=en&gl=US)

**5. Humane Space: Daily Curiosity (The Humane Space, Inc.). A premium-design, "anti-doomscroll" curiosity and well-being app.**
- **Ratings:** iOS US 4.7★ from 353 ratings. iPhone only, English. Released 2023-02-26; update 2026-10-29. Android 4.2★, 77 reviews, 10K+, no ads, IAP $5.49–$49.99. — [App Store](https://apps.apple.com/us/app/id6443709613); [Google Play](https://play.google.com/store/apps/details?id=com.thehumanespace.app&hl=en&gl=US)
- **IAPs:** annual $29.99–$49.99 (several price points), quarterly $15.99 / $19.99, monthly $8.99. — [App Store](https://apps.apple.com/us/app/id6443709613)
- **Format:** "2,000+ human-made discoveries", "600+ topics", Stories-like "Spaces", Lingo (word origins), Mind Journeys, Awe Walks and Soundscapes. — [App Store](https://apps.apple.com/us/app/id6443709613)
- **Traction estimate:** AppGoblin estimates about 20K iOS and 16K Android installs, about 1.3K MAU combined, "<$10K" per month. It detects RevenueCat and Superwall paywall SDKs. — [AppGoblin iOS](https://appgoblin.info/apps/6443709613); [AppGoblin Android](https://appgoblin.info/apps/com.thehumanespace.app)
- **PRAISE (design, anti-doomscroll, "museum" feel):**
  - "Like a visit to a museum … beautifully designed" [5★, 2025-02-28]
  - "stunning visuals" [5★, 2025-04-29]
  - "like getting sucked into a Wikipedia hole, if Wikipedia were designed to be engaging, beautiful" [5★, 2023-03-30]
  - "Love that there's no AI" [5★, 2026-06-30]
  - Android: the founder personally emailed an unhappy user, who upgraded the review to 5★ [Jul 2, 2026]

  — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6443709613/sortby=mostrecent/json); [Google Play](https://play.google.com/store/apps/details?id=com.thehumanespace.app&hl=en&gl=US)
- **COMPLAINTS:**
  - "AI Garbage … The app markets itself as 100% human made, yet the very first thing I attempt to read is completely AI generated" [1★, 2026-04-12]
  - "Would be more humane if they were up front about the price. $20 quarterly or $40 yearly" [1★, 2026-05-08]
  - "signed up for the 7 day free trial and now they're trying to charge for a year … wasn't given the option to choose anything else" [3★, 2026-09-23]
  - "I want to love this app as an Instagram replacement … I want generally light content" [3★, "Quality, Heavy", 2025-02-02]
  - "No Tutorial" [2★, 2025-11-03]
  - "Terrible UI … gestures don't work half the time" [1★, 2023-10-27]
  - Login and crash bugs [2025–2026]

  — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6443709613/sortby=mostrecent/json)

**6. Kinnu – General Knowledge (Kinnu). Adjacent: structured general-knowledge learning paths.**
- **Ratings and traction:** Android 4.3★, 7.31K reviews, 500K+, no ads, IAP $2.29–$20.99. AppGoblin estimates about 863K installs and 19K MAU. — [Google Play](https://play.google.com/store/apps/details?id=xyz.kinnu&hl=en&gl=US); [AppGoblin](https://appgoblin.info/apps/xyz.kinnu)
- **Praise:** "great for ADHD because it scratches the novelty itch" [5★, Nov 23, 2026].
- **Complaint:** "you can actually just finish all of the content" [5★, Dec 25, 2024].

  — [Google Play](https://play.google.com/store/apps/details?id=xyz.kinnu&hl=en&gl=US)

#### B. Apps named in the brief, and other small or new entrants

**7. Curiosity: Knowledge is Power, now marketed as "Curiosity: Microlearning Books" (developer Rishabh Maini).**
- **Ratings and languages:** iOS US 4.77★ from 172 ratings. 18 languages, including **Italian and Spanish**. Released 2024-01-17; v10.0.1 on Oct 10, 2026. — [App Store](https://apps.apple.com/us/app/id6462845357)
- **Pricing:** weekly $7.99–$9.99, monthly $7.99–$8.99, yearly $49.99–$69.99, plus an "Exit Offer" yearly at $34.99. — [App Store](https://apps.apple.com/us/app/id6462845357)
- **Format:** "book-level knowledge" in 2-minute snippets, with audio narration and a "TikTok"-style format. AppGoblin estimates about 18K installs and 434 MAU. — [App Store](https://apps.apple.com/us/app/id6462845357); [AppGoblin](https://appgoblin.info/apps/6462845357)
- **Praise:** "After the OG curiosity app got canned by Discovery.com, I was in mourning … This app finally is the solution" [5★, 2025-06-16]; "I like the narrator" [4★, 2025-01-24].
- **Complaints:** "every time/day I open the app, it still has the same 12 or so stories" [1★, 2024-09-24]; "barebones app with no support" [1★, 2026-07-15]; a request for playback speed control [4★, 2025-12-17].

  — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6462845357/sortby=mostrecent/json)

**8. Curiosity (the original "Daily Curiosity" app from Curiosity.com, spun out of Discovery). Discontinued.** Details are in Q5.
- **Format:** 5 facts a day at a delivery time the user picked (morning, afternoon or evening). Each fact was tappable to expand into related articles and videos. After each set, the app showed which facts other users found most interesting, and a "Subjects" tab let users browse by topic. MobileSyrup (Nov 2016) called it "free daily brain food" with a "thoughtful and aesthetically-appealing design". — [MobileSyrup](https://mobilesyrup.com/2016/11/13/learn-five-new-things-every-day-with-curiosity-app-of-the-week/)

**9. Curio – Facts Worth Knowing, also listed as "Curio: Interesting Facts" (Armando Jimenez; on Android "Believe PR").**
- **Ratings and languages:** iOS US 5.0★ from 2 ratings. 11 languages, including IT and ES. Released 2026-04-06; update 2026-11-15. Android 4.9★, 100+ downloads. — [App Store](https://apps.apple.com/us/app/id6760915812); [Google Play](https://play.google.com/store/apps/details?id=dev.armandojimenez.curio&hl=en&gl=US)
- **Pricing:** Curio Pro at $2.99 or $19.99. — [App Store](https://apps.apple.com/us/app/id6760915812)
- **Format (AI on demand):** "Choose any topic. Get exactly three concise facts in seconds, told in one of five styles." — [App Store](https://apps.apple.com/us/app/id6760915812)
- **Reviews:** too few to quote.

**10. Curio – Unrot Your Brain (Colby Crowne).**
- **Listing:** iOS 5.0★ from 2 ratings. Released 2026-01-24; last update 2026-05-20. "Curio Unlimited" costs $3.99 or $19.99. — [App Store](https://apps.apple.com/us/app/id6757250584)
- **Format:** "turns Wikipedia into a fast, scrollable feed". — [App Store](https://apps.apple.com/us/app/id6757250584)
- **Reviews:** "Love using this app to go down Wikipedia rabbit holes" [5★, 2026-01-25]. — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6757250584/sortby=mostrecent/json)

**11. Curio AI: Daily Knowledge (Du Dai).**
- **Listing:** iOS 5.0★ from 2 ratings. 16 languages, including IT and ES. Released 2025-01-27; update 2026-09-25. — [App Store](https://apps.apple.com/us/app/id6739725206)
- **Pricing:** $14.99 per month (discount $7.49), $49.99 per year. — [App Store](https://apps.apple.com/us/app/id6739725206)
- **Format:** AI-personalized short lessons that are saved to a "knowledge collection". — [App Store](https://apps.apple.com/us/app/id6739725206)
- **Reviews:** no review text available.

**12. Other "Curio" clones of 2025–2026 (a sign of an AI-built app flood):**
- **Curio: Feed Your Curiosity** (Leon Kelvin Li; on Android "Noctilucente"):
  - 5.0★ from 14 ratings; about 100+ Android downloads.
  - "Curio AI builds you a feed", with "Today's News" (3 free stories a day) and "Bible Curiosities".
  - Pro costs $5.99 per week, $12.99 per month or $79.99 per year. It also sells consumables: "More on This Topic" for $1.99–$19.99 and "Custom Feeds" for $2.99–$24.99.
  - Review: "My daily ritual now … The interface is clean" [5★, 2026-09-20].

  — [App Store](https://apps.apple.com/us/app/id6781121127); [Google Play](https://play.google.com/store/apps/details?id=app.curio.app&hl=en&gl=US); [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6781121127/sortby=mostrecent/json)
- **Curio: Daily Micro Learning** (Hasret Ozkan):
  - 4.35★ from 17 ratings; 6 languages, including IT and ES.
  - Art, science and history stories, with audio, quizzes and flashcards.
  - Weekly $4.99, annual $34.99–$59.99, lifetime $99.99.
  - Review: "Awful useless app and they wont issue a refund" [1★, 2025-12-25].

  — [App Store](https://apps.apple.com/us/app/id6742377944); [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6742377944/sortby=mostrecent/json)
- **Even smaller "Curio" apps:** Curio: Curated Facts, Curio: Daily Facts, Curio – Learn by Discovering, and Curio: Trivia Alarm Clock, all launched in 2026 with 0–13 ratings. — [iTunes Search API](https://itunes.apple.com/search?term=curio+facts&entity=software&country=us&limit=25)

**13. Curiosity Hub (Beracah USA LLC).**
- **Listing:** iOS, no ratings. Released 2019-04-30; **last update 2024-08-16** (stale). — [App Store](https://apps.apple.com/us/app/id1460997984)
- **Pricing:** free with ads; "Remove ads" costs $2.99 per section or $9.99 for the whole app. — [App Store](https://apps.apple.com/us/app/id1460997984)
- **Format:** sections for Today in History, Why / How / What Question of the Day, and Sci-Tech updates. — [App Store](https://apps.apple.com/us/app/id1460997984)

**14. Curiosity – Space & Science (Javier Cabo Roca).**
- **Listing:** iOS, no ratings, **no IAPs listed** (free). Languages: EN, CA, ES. Released 2026-03-09; update 2026-05-11. — [App Store](https://apps.apple.com/us/app/id6756880503)
- **Format:** one-tap random fact, 11 astronomy-themed visual "atmospheres", planet app icons, interactive widgets, and a category filter (Science, History, Animals, Space, Technology, Sports). — [App Store](https://apps.apple.com/us/app/id6756880503)

**15. Factverse: Daily Fun Facts (TRENDING MOBAPPS SRL).**
- **Ratings:** iOS US 3.99★ from 92 ratings. Released 2020-05-22; update 2026-01-06. — [App Store](https://apps.apple.com/us/app/id1512653136)
- **Pricing:** weekly $3.99, monthly $5.99 or $11.99, yearly $29.99, special lifetime $26.99. — [App Store](https://apps.apple.com/us/app/id1512653136)
- **Positioning:** "10,000+ … facts", "Get daily dopamine hits", "smoother dopamine experience", with premium categories (Science, Love, Psychology). — [App Store](https://apps.apple.com/us/app/id1512653136)
- **Complaints:**
  - "All 600 reviews are posted on June 11th, and every one gives it a bogus 5 stars. There is NO WAY to use this app without paying" [1★, 2020-06-19]
  - "impossible to cancel!" [1★, 2020-10-02]
  - "I paid for premium features, shortly after, many features … were removed" [1★, 2021-12-08]
  - "Already paid button is ignored" [1★, 2024-03-05]

  — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1512653136/sortby=mostrecent/json)
- **Name clash:** the Android "FactVerse" (AGNova) is an unrelated app with 10+ downloads. — [Google Play](https://play.google.com/store/apps/details?id=com.anonymous.FactVerse&hl=en&gl=US)

**16. Daily Facts & Trivia (WalkMe Mobile Solutions).** Android 4.8★, 1K+, contains ads, IAP $3.49–$89.99, update Aug 4, 2026. An iOS listing exists (id6497229382); its rating was not retrieved. — [Google Play](https://play.google.com/store/apps/details?id=pt.wm.dailyfacts&hl=en&gl=US); [App Store](https://apps.apple.com/us/app/id6497229382)

**17. DailyFacts – Discover New Info (Beijing VGO Co., Ltd).**
- **Listing:** iOS 5.0★ from 2 ratings; languages EN, JA, ZH. Monthly $1.99, yearly $9.99. Last update 2025-07-17 (likely dormant). — [App Store](https://apps.apple.com/us/app/id6746777421)
- **AI disclosure:** the listing says outright "Daily updated curated facts, generated by AI." — [App Store](https://apps.apple.com/us/app/id6746777421)

**18. Faktly – Daily Facts & Trivia (Jeremie Mondino).**
- **Listing:** iOS, no ratings; listed language French. Annual $9.99, monthly $0.99. Released 2026-06-16, no updates since. — [App Store](https://apps.apple.com/us/app/id6760583824)
- **Format:** "one fascinating and verified fact" per day (a "Spark"), readable in 30 seconds. Users react with "I knew that" or "I learned something", and get a daily bonus of 5 "on this day" events across 20 categories. — [App Store](https://apps.apple.com/us/app/id6760583824)

**19. Factasive – Interesting Facts (Tomasz Korolko).**
- **Listing:** iOS, no ratings. Languages EN, FR, DE, PL, ES. Monthly $1.99, yearly $14.99. Update 2026-10-23. — [App Store](https://apps.apple.com/us/app/id6760104653)
- **Format:** personalized facts in 12 categories, visual Daily Facts, "Interesting Places" with photos, and quizzes and duels. The release notes mention "Improved graphics generation", which suggests generated visuals. — [App Store](https://apps.apple.com/us/app/id6760104653)

**20. Denwee: Daily Trivia & Facts (Daniel Shtepu / DenweeLabs).**
- **Listing:** iOS, no ratings. Released 2025-12-23; update 2026-07-30. Android: 500+ downloads, contains ads, IAP $2.49–$14.99. — [App Store](https://apps.apple.com/us/app/id6756196669); [Google Play](https://play.google.com/store/apps/details?id=app.denwee.factlyapp&hl=en&gl=US)
- **Pricing (iOS):** weekly $3.99, monthly $2.99, yearly $17.99. — [App Store](https://apps.apple.com/us/app/id6756196669)
- **Format (an explicit anti-feed stance):** "one fresh fact from each [of 14 chosen subjects], every day … plus a clear explanation of why it's true … There is no feed to scroll, no quiz to lose, no streak shouting at you." — [App Store](https://apps.apple.com/us/app/id6756196669)

**21. Amazing Facts – Did You Know?** Several apps share this name:
- **Hiren Raiyani's iOS app:** 0 ratings. It claims "Each fact is carefully chosen by a team of experienced editors". Update 2026-02-17. — [App Store](https://apps.apple.com/us/app/id6475622571)
- **Android "Amazing Facts: Daily Knowledge" (Krikasoft):** 3.8★, 550 reviews, 100K+, ads, IAP $1.99–$99.99. Reviews: "most of the facts are not that vital to know, and most of them are common and known" [4★, 2022]; "It does have ads but they are not intrusive. However I wish there was an option to purchase ad-free" [5★, 2023]. — [Google Play](https://play.google.com/store/apps/details?id=amazing.facts.trivia.psychology.knowledge.interesting.amazingfacts.animal.human.kids.fun.science.ultimate.philosophy&hl=en&gl=US)
- **Did You Know? – Amazing Facts (XIAOLEI LI, iOS):**
  - 4.7★ from 424 ratings; free with ads. Update 2026-04-07 ("UI improvements for iOS 26"); the previous update was in 2022.
  - Praise: "I've fact checked a ton of these facts and they are all true" [5★, 2023-08-25].
  - Complaints: "Too many ads" [2★, 2024-12-19]; "I would pay a nominal fee to get rid of them!!!" [4★, 2023-03-12]; "1000 + facts about Sex but only 35 about nature" [1★, 2025-02-21].

  — [App Store](https://apps.apple.com/us/app/id1485995227); [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1485995227/sortby=mostrecent/json)

**22. Little Known Facts (Mike Wood).**
- **Listing:** iOS 5.0★ from 3 ratings. $0.99 ad-free upgrade. — [App Store](https://apps.apple.com/us/app/id6760329034)
- **Format:** a trivia quiz of "500 hand-picked questions" in 5 categories, each with an explanation. — [App Store](https://apps.apple.com/us/app/id6760329034)
- **Reviews:** "I hope more questions get added eventually to keep things fresh" [5★, 2026-03-14]. — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6760329034/sortby=mostrecent/json)

**23. DuoFacts: Fun Facts & Trivia (Trung Pham Quang; on Android "The Chillest Cat").**
- **Ratings and languages:** iOS 3.0★ from 2 ratings. 14 languages, including **IT and ES**. Android 4.6★, 5K+, update Nov 29, 2026. — [App Store](https://apps.apple.com/us/app/id6752511858); [Google Play](https://play.google.com/store/apps/details?id=app.phamcham.funfacts&hl=en&gl=US)
- **Pricing:** yearly $14.99, monthly $7.99, lifetime $29.99. — [App Store](https://apps.apple.com/us/app/id6752511858)
- **Format:** **bilingual** fact flashcards ("Read the same fact in two languages") plus a home-screen widget. — [App Store](https://apps.apple.com/us/app/id6752511858)
- **Reviews:** no text found.

**24. CrazyFacts: Daily Fun Facts (Rui Santos).** iOS, no ratings. $3.99 "Remove Ads". Facts plus quiz, save and share. Update 2026-10-07. — [App Store](https://apps.apple.com/us/app/id6755912542)

**25. Oddly Enough: Weird & Bizarre (Aaron Strickland).**
- **Listing:** iOS, 1 rating (1★). Category: News. — [App Store](https://apps.apple.com/us/app/id6758560461)
- **Format:** unusual real-world news stories with full articles and "source links". The free tier allows 7 full-article reads a week. — [App Store](https://apps.apple.com/us/app/id6758560461)
- **Pricing:** Plus adds narration, at $1.99 per month or $14.99 per year. — [App Store](https://apps.apple.com/us/app/id6758560461)

**26. Knowy.** Two apps go by this name:
- **iOS Knowy (Max Portner):**
  - German-language UI, no ratings.
  - Format: "Wissens-Feed" (knowledge feed) of vertical cards covering history, finance, psychology, maths, languages and general knowledge, plus quiz cards.
  - AI deep-dive "Mehr erfahren … per KI" ("learn more … via AI"), a daily streak, and user-submitted snippets.
  - Pricing: day pass $0.99, Pro $7.99 per month or $59.99 per year.

  — [App Store](https://apps.apple.com/us/app/id6792025715)
- **Android "Knowy" (developer "Sci"):** 500+, contains ads, last update Jun 8, 2025. — [Google Play](https://play.google.com/store/apps/details?id=com.tedroma.knowy&hl=en&gl=US)
- **Not found:** an app literally named "Knowy Info" did not turn up.

**27. Snapfact.** Android "SnapFact" (Rivia apps): 1K+ downloads, no rating shown, no ads, last update Jul 28, 2025. No iOS app with this name was found, and the description and reviews were not captured. — [Google Play](https://play.google.com/store/apps/details?id=com.snapfact&hl=en&gl=US)

**28. Facts a Day: Live Trivia Duels (Yusuf Seyrek).**
- **Ratings and languages:** iOS 4.5★ from 4 ratings; Android 4.6★, 60 reviews, 10K+. 8 languages, including ES (not IT). — [App Store](https://apps.apple.com/us/app/id6755321394); [Google Play](https://play.google.com/store/apps/details?id=dev.seyrek.factsaday&hl=en&gl=US)
- **Pricing:** weekly $0.69, monthly $2.49, annual $14.99, plus hint packs. — [App Store](https://apps.apple.com/us/app/id6755321394)
- **Format:** facts "each one written from a real article with its source one tap away", followed by live 1v1 trivia duels with Bronze-to-Master ranks. — [App Store](https://apps.apple.com/us/app/id6755321394)
- **Traction estimate:** AppGoblin estimates about 12K installs and 499 MAU, declining. — [AppGoblin](https://appgoblin.info/apps/dev.seyrek.factsaday)
- **Reviews:**
  - "the ads are minimal and the subscription is fair. you can genuinely enjoy the app for free too" [5★, Jul 17, 2026]
  - "I don't mind AI pics if you can't find anything fitting.. but I think you're a bit overdoing it" [4★, Nov 24, 2026]
  - "The quizzes are well made and force retaining well" [5★, Oct 6, 2026]

  — [Google Play](https://play.google.com/store/apps/details?id=dev.seyrek.factsaday&hl=en&gl=US)

**29. "Fact A Day" / "Facts a Day".** No app literally titled "Fact A Day" was found on US iOS. The closest matches:
- "Fact of the Day" (Zaffles LLC):
  - iOS US 4.8★ from 334 ratings; latest version 2.16.1, late Nov 2026.
  - Only IAP: a **$1.99 "Lifetime Supporter"**.
  - Features: works offline, a daily image fact, a widget, and a set notification time. The new copy says "nothing repeats until you have seen every one".
  - Praise: "I love sharing the fact of the day at breakfast with my family" [5★, 2023-04-30].
  - Complaints: "kept repeating the same facts over and over" plus ads [2★, 2026-10-30]; "Only so many times you need to get the fact that a crocodile cannot stick out its tongue" [2025-05-30].

  — [App Store](https://apps.apple.com/us/app/id1593916144); [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1593916144/sortby=mostrecent/json)
- "Facts a Day" (see #28).

**30. Factly.** Several apps use this name:
- **Factly – Learn something new (Positive Mindset sp. z o.o.):**
  - iOS US 4.65★ from 201 ratings; one-off **"Factly Premium" at $9.99**; EN and RU.
  - Claims "All facts are verified, and you can use our quick Google feature to verify them yourself", plus 180+ fonts and backgrounds and widgets.
  - Praise: "I love that each fact has a linked article" [5★, 2022].
  - Complaints: the free version "send[s] you this fact several times throughout the day" [1★, 2022].

  — [App Store](https://apps.apple.com/us/app/id1614132181); [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1614132181/sortby=mostrecent/json)
- **Factly – Daily random facts (Joey Tawadrous):** about 4 ratings; daily True/False guess with a streak; Android 5+ downloads. — [App Store](https://apps.apple.com/us/app/id1200288775); [Google Play](https://play.google.com/store/apps/details?id=com.joeyt.factly&hl=en&gl=US)

**31. Knowledge: Untold History App (SocialShift Corporation). The closest analogue to "explained news".**
- **Listing:** iOS, no ratings. **$14.99 per month and $99.99 per year**. Last update 2026-01-29 ("Email login fix and OTD Feature"). — [App Store](https://apps.apple.com/us/app/id6744873533)
- **Format:** "Each day, you get one short, story driven explanation that gives you the historical and cultural context behind today's conversations. No outrage. No comment chaos", with timelines and quizzes. — [App Store](https://apps.apple.com/us/app/id6744873533)

**32. Daily Random Facts Widget 17 (Amit Verma). A fact-widget app.**
- **Listing:** iOS US 4.38★ from 180 ratings; works on Apple Watch and iMessage; update 2026-11-30. — [App Store](https://apps.apple.com/us/app/id1426722415)
- **Pricing:** IAPs "Facts Pro" at $4.99, $19.99 and $29.99. This contradicts the description's "$0.99 per month … $1.99 per year". — [App Store](https://apps.apple.com/us/app/id1426722415)
- **Praise:** "Price is better than any of the other fact apps" [5★, 2024-11-04]; "easy to use widgets on my Lock Screen. And it's free and has no repeat facts" [5★, 2023-02-17].
- **Complaints:** "they repeat the facts A LOT" [4★, 2024-11-23]; "claims that china has more English speakers than the US … I deleted it immediately" [1★, 2026-02-20]; "Asks for a review every 10seconds" [1★, 2023-05-21].

  — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1426722415/sortby=mostrecent/json)

**33. Other fact-widget apps (tiny):**
- Facts Widget (Kawaii Inc): Android 10+, iOS 1 rating. — [Google Play](https://play.google.com/store/apps/details?id=com.kawaii.factwidget&hl=en&gl=US)
- Smart Facts Widget (robcish): Android 3.9★, 100+, IAP $3.99–$69.99. — [Google Play](https://play.google.com/store/apps/details?id=com.robcish.smartfactswidget&hl=en&gl=US)
- Almanac · Daily Facts & Widget, and Factology: Widget, both 2026 with 0–1 ratings. — [iTunes Search API](https://itunes.apple.com/search?term=facts+widget&entity=software&country=us&limit=25)

**34. "Today I Learned"-style apps.**
- "TIL – Today I learned – Interesting and unusual facts" (Netsells Ltd): 3.0★ from 3 ratings; released 2015-03-25 and never updated (abandoned). — [iTunes Search API](https://itunes.apple.com/search?term=today+i+learned&entity=software&country=us&limit=15); [App Store](https://apps.apple.com/app/id976260661)
- A search-result summary describes it as an unofficial browser of r/todayilearned with "easy to reach sources". — [App Store](https://apps.apple.com/app/id976260661)
- New 2026 entrants with 0 ratings: "TIL — Curious Facts" and "TIL Today I Learned". — [iTunes Search API](https://itunes.apple.com/search?term=today+i+learned&entity=software&country=us&limit=15)

**35. Newer apps whose positioning is relevant:**
- **Sourced: Fun Facts & Trivia** (James McKinney):
  - Launched 2026-10-23, no ratings. Pro costs $5.99 per month, $29.99 per year or $59.99 lifetime.
  - Pitch: "One true fact a day, each with the source to prove it … checked against a real source … NASA, NOAA, the Library of Congress … Each fact shows when it was last checked."
  - This app was built around the main complaint in the category.

  — [App Store](https://apps.apple.com/us/app/id6824324641)
- **FactTok: Daily Trivia Feed** (Oleksii Lypskyi):
  - 4.69★ from 32 ratings. Premium tiers run from $3.99 to $79.99 per year.
  - Format: a feed with an AI "Ask 'why' and it digs deeper" option and a quiz "10 seconds later".
  - Reviews: "I scroll it before bed instead of TikTok" [5★, 2025-11-21]; "I'd love to see more new facts" [4★, 2026-10-18].

  — [App Store](https://apps.apple.com/us/app/id6752566923); [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6752566923/sortby=mostrecent/json)
- **Of The Day: Words, Facts, Quiz** (Taiwo Omisore):
  - 4.79★ from 278 ratings. 40 daily items (word, on this day, quiz, photo, bird, recipe), daily games with global leaderboards, and widgets on 35 topics.
  - Pro costs $14.99–$24.99 per year, $3.99 per month or $59.99 lifetime; there is a Black Friday half-price offer.
  - Praise: "Way better than scrolling through social media" [5★, 2025-08-18]; "the ability to customize the subjects … well-designed user interface" [5★, 2025-08-14]; "excited to keep daily streaks!" [5★, 2025-03-19].
  - Complaints: "The quiz of the day … is incorrect it's Avatar" [1★, 2026-08-30]; "it says loading your daily content & doesn't go further" [5★, 2025-10-18].

  — [App Store](https://apps.apple.com/us/app/id6741198633); [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6741198633/sortby=mostrecent/json)
- **Curiosity Quench: scroll less** (jack friks). Adjacent: AI-generated "curiosity plans" instead of facts.
  - iOS US 4.4★ from 210 ratings; Android 4.2★, 1.13K reviews, 50K+.
  - Complaints: "DO NOT BUY LIFETIME PREMIUM THE APP WILL NOT HONOR IT" [1★, 2025-03-13]; "paywalls everywhere … perplexity or any AI hooked up to internet can do much better" [1★, 2024-09-22]; "as if you asked chat-gpt for a hobby idea" [2★, 2024-08-14]; "worth 20 bucks a month?" [4★, 2024-04-26].

  — [App Store](https://apps.apple.com/us/app/id6477122088); [Google Play](https://play.google.com/store/apps/details?id=com.curiosityquench&hl=en&gl=US); [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6477122088/sortby=mostrecent/json)
- **Fun Facts: Brain Bites** (SocialLoop LLC, launched 2026-09):
  - 3.25★ from 8 ratings.
  - Reviews: "you have to watch more than one ad to open a new category but getting an ad after reading a few facts is absolutely ridiculous" [2★, 2026-11-21; the reviewer was using it "to get money through eureka"]; "mostly it's just trying to make money by forcing you to watch a ton of ads" [2★, 2026-10-18].

  — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6810857588/sortby=mostrecent/json)
- **Fun Facts: Daily Trivia** (Barron Tech):
  - 4.67★ from 93 ratings.
  - Reviews: "more and more of the 'facts' are incorrect. Sometimes as simple as referring to tomatoes as vegetables" [3★, 2025-06-10]; "To many ads!" [1★, 2025-04-19].

  — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1567735316/sortby=mostrecent/json)
- **Daily Random Facts – Factofy** (justapps, Android):
  - 4.4★, 582 reviews, 10K+.
  - Complaint: "I wish most of the facts I see though weren't based around cryptocurrency" [5★, Oct 27, 2025].

  — [Google Play](https://play.google.com/store/apps/details?id=com.daily.random.facts.interesting&hl=en&gl=US)
- **Essential Facts: Did you know?** (hamoontech, Android):
  - 4.7★, 968 reviews, 50K+, IAP $14.99–$69.99, last update Apr 2, 2024.
  - Complaint: "I found the same fact two or three times in more than 1 category" [3★, 2021].
  - Praise: "free of adds" [5★, 2020].

  — [Google Play](https://play.google.com/store/apps/details?id=com.hamoontech.didyouknow&hl=en&gl=US)

### Inferences
- The incumbent's high star average (4.77★) hides a trust problem. In its recent written reviews, "false facts" is the single biggest theme, larger than billing. A new entrant whose main promise is *verified, sourced, editor-approved* facts would be answering the most common written complaint directly. Sourced and Faktly already claim this, but neither has any traction yet.
- Users can tell when content is AI-written and they penalise it. Nerdish and Humane Space both marketed human-made content and were accused of AI use. Users read "AI + no human oversight" as a breach of trust. A "human editor approves every item" workflow, and an honest disclosure of it, is a real differentiator, but it has to be true and visible.
- Multilingual IT/EN/ES coverage is rare among serious players. Monkey Taps, Ultimate Facts, Nerdish and Humane Space list English only on the US store. Italian appears mainly in small AI-built apps: Curiosity Microlearning, Curio AI, Curio Facts Worth Knowing, DuoFacts and Curio Micro Learning.
- "Explained news" is almost unoccupied in this category. Only "Knowledge: Untold History" (no ratings, $99.99/yr), Oddly Enough (weird news) and Curio Feed's "Today's News" touch it.

### Gaps
- No Reddit or Product Hunt user comments on the modern apps could be retrieved: reddit.com was blocked, and Product Hunt searches returned no relevant launches. The Product Hunt data covers only the original Curiosity app (2015).
- Google Play star ratings and review counts are shown only for apps with enough reviews. For many small apps only the install band was available.
- Several requested names could not be matched exactly: "Knowy Info", "Fact A Day" and "Curio – Unrot" on Android, and a Snapfact description. Some apps may have been renamed. For example, id6760915812 shows as "Curio – Facts Worth Knowing" in one index and "Curio: Interesting Facts" in another.
- AppGoblin figures are modelled estimates with wide brackets ("<$10K"), and no audited revenue exists for any of these apps.

---

## Q2. Which complaints recur across many apps (patterns)?

### Takeaway
Seven complaint patterns show up in almost every app with enough reviews:
1. False, unsourced or "soft" facts (now often blamed on AI).
2. Repetition, especially in widgets.
3. Free-trial-to-annual billing traps and refusals to refund.
4. Too many or too invasive ads, including ads disguised as facts.
5. Thin catalogs that run out.
6. Poor writing and proofreading.
7. Inappropriate or off-preference content.

Missing search, history, error reporting and cross-device sync are frequent secondary complaints.

### Cited Findings
- **False or unverified facts appear in nearly all mid-to-large apps:**
  - Monkey Taps: 104 of 500 recent reviews; "Insane how much of the information I received on here was inaccurate. A lot of widespread myths" [1★, 2026-10-29]. — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=924977069/sortby=mostrecent/json)
  - Ultimate Facts: "Half the time it's just speculation" [2025-09-16]. — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1477824910/sortby=mostrecent/json)
  - Nerdish: "too many incorrect 'facts'" [2026-02-28]. — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1552613187/sortby=mostrecent/json)
  - Widget 17: the China English-speakers fact [2026-02-20]. — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1426722415/sortby=mostrecent/json)
  - Barron Tech: tomatoes as vegetables [2025-06-10]. — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1567735316/sortby=mostrecent/json)
  - 10,500+ Cool Facts: "A lot of the facts are completely wrong" [2025-10-24]. — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=315194952/sortby=mostrecent/json)
  - Of The Day: wrong quiz answer [2026-08-30]. — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6741198633/sortby=mostrecent/json)
- **The flip side:** a 2023 reviewer of Did You Know? (XIAOLEI LI) wrote "In every fun fact app I've found, someone complains the facts are not true, but not this one!" Users clearly expect inaccuracy as the norm. — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1485995227/sortby=mostrecent/json)
- **AI slop and suspected AI** appear in Monkey Taps (2024–2026), Ultimate Facts ("Poorly written AI articles", 2026-11-27), Nerdish (2024, 2026), Humane Space ("AI Garbage", 2026-04-12) and Facts a Day ("overdoing" AI pictures, 2026-11-24). — [Monkey Taps RSS p2](https://itunes.apple.com/us/rss/customerreviews/page=2/id=924977069/sortby=mostrecent/json); [Ultimate Facts RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1477824910/sortby=mostrecent/json); [Nerdish RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1552613187/sortby=mostrecent/json); [Humane Space RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6443709613/sortby=mostrecent/json); [Facts a Day Play](https://play.google.com/store/apps/details?id=dev.seyrek.factsaday&hl=en&gl=US)
- **Sources that don't support the fact, or broken links:** "I tapped on the 'source' and the page said NOTHING of the sort" [1★, 2025-09-04]; "the source button still doesn't work after emailing support almost a year ago" [3★, 2025-09-18]. Both are Monkey Taps reviews. — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=924977069/sortby=mostrecent/json)
- **Repetition** appears in Monkey Taps (53 mentions; worst on the widget), Fact of the Day (2025, 2026), Widget 17 (2023, 2024), Essential Facts (duplicates across categories), Factly (the free version repeats one fact) and the Curiosity microlearning app ("same 12 or so stories"). — [Monkey Taps RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=924977069/sortby=mostrecent/json); [Fact of the Day RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1593916144/sortby=mostrecent/json); [Widget 17 RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1426722415/sortby=mostrecent/json); [Essential Facts Play](https://play.google.com/store/apps/details?id=com.hamoontech.didyouknow&hl=en&gl=US); [Factly RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1614132181/sortby=mostrecent/json); [Curiosity RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6462845357/sortby=mostrecent/json)
- **Trial and billing traps** appear in Monkey Taps (46 mentions), Humane Space ("now they're trying to charge for a year"), Factverse ("impossible to cancel"), Ultimate Facts ("They will not respond to any email requests to stop the charges", 2023-11-22), Nerdish ("Got charged anyways", 2026-08-21) and Curio Micro Learning ("wont issue a refund"). — [Monkey Taps RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=924977069/sortby=mostrecent/json); [Humane Space RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6443709613/sortby=mostrecent/json); [Factverse RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1512653136/sortby=mostrecent/json); [Ultimate Facts RSS](https://itunes.apple.com/us/rss/customerreviews/page=2/id=1477824910/sortby=mostrecent/json); [Nerdish RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1552613187/sortby=mostrecent/json); [Curio Micro Learning RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6742377944/sortby=mostrecent/json)
- **Paid lifetime or subscription not honoured** in Ultimate Facts (2024 rebrand), Curiosity Quench (2025) and Nerdish (2025). — [Ultimate Facts RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1477824910/sortby=mostrecent/json); [Curiosity Quench RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6477122088/sortby=mostrecent/json); [Nerdish RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1552613187/sortby=mostrecent/json)
- **Ads** are a complaint in Ultimate Facts, Did You Know?, Barron Tech, Nerdish, Brain Bites, 10,500+ Cool Facts ("Full of ads and spam") and Fact of the Day. **Native "fact-ads"** appear in Monkey Taps: "4 of the first 10 'facts' I saw were ads for products". — [Ultimate Facts RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1477824910/sortby=mostrecent/json); [Did You Know? RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1485995227/sortby=mostrecent/json); [Brain Bites RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6810857588/sortby=mostrecent/json); [Monkey Taps RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=924977069/sortby=mostrecent/json)
- **Thin or finite catalog:** Nerdish (<150 articles), Kinnu ("you can … finish all of the content"), Little Known Facts (500 questions), FactTok ("more new facts"). — [Nerdish RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1552613187/sortby=mostrecent/json); [Kinnu Play](https://play.google.com/store/apps/details?id=xyz.kinnu&hl=en&gl=US); [Little Known Facts RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6760329034/sortby=mostrecent/json); [FactTok RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6752566923/sortby=mostrecent/json)
- **Writing quality and proofreading:** Monkey Taps ("needs an editor"), Nerdish ("Where's the Proofing?", "hire an editor"). — [Monkey Taps RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=924977069/sortby=mostrecent/json); [Nerdish RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1552613187/sortby=mostrecent/json)
- **Off-preference content:**
  - Sexual content even with the category deselected (Monkey Taps, 22 mentions). — [Monkey Taps RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=924977069/sortby=mostrecent/json)
  - Topic skew: sex facts (XIAOLEI LI) and crypto facts (Factofy). — [Did You Know? RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1485995227/sortby=mostrecent/json); [Factofy Play](https://play.google.com/store/apps/details?id=com.daily.random.facts.interesting&hl=en&gl=US)
  - Political or religious content read as bias: "the very first 'fact' is something from the bible regarding creationism" (Monkey Taps); "Right-Wing" (Humane Space, 2026-11-10); "Liberal leaning" (Nerdish). — [Monkey Taps RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=924977069/sortby=mostrecent/json); [Humane Space RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6443709613/sortby=mostrecent/json); [Nerdish RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1552613187/sortby=mostrecent/json)
  - Disturbing facts at bedtime: "20% of children hear voices" (Monkey Taps). — [Monkey Taps RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=924977069/sortby=mostrecent/json)
- **Missing utility features:**
  - No search or history: Ultimate Facts Android; Nerdish; Monkey Taps ("hard to pull up past facts", "find a fact that I saw about a year ago").
  - No error reporting: Monkey Taps; Nerdish.
  - No sync: Monkey Taps.
  - No tutorial: Humane Space.

  — [Ultimate Facts Play](https://play.google.com/store/apps/details?id=com.viyatek.ultimatefacts&hl=en&gl=US); [Nerdish RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1552613187/sortby=mostrecent/json); [Monkey Taps RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=924977069/sortby=mostrecent/json); [Humane Space RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6443709613/sortby=mostrecent/json)
- **Misleading ads and store marketing:** Monkey Taps ads promise a "dynamic lock screen" that the app doesn't deliver. Humane Space has "No description of price". Factverse showed suspected fake 5★ review bursts in 2020. — [Monkey Taps RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=924977069/sortby=mostrecent/json); [Humane Space RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6443709613/sortby=mostrecent/json); [Factverse RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1512653136/sortby=mostrecent/json)

### Inferences
- "Trust" is the category's central unmet need. Accuracy, real sources, human editing, error reporting and no disguised ads are all aspects of trust, and most of the top complaints are some form of broken trust.
- Repetition is mostly a catalog-size and dedupe-logic problem, made worse by widgets that refresh many times a day. A fresh daily editorial feed, with an explicit "you've seen everything" state, avoids it.
- Billing anger is concentrated in apps that combine a hard paywall at onboarding, a 3-day trial and an annual default. It drives a large share of 1★ reviews regardless of content quality.

### Gaps
- No quantitative cross-app tagging beyond the Monkey Taps 500-review sample. Other apps had 1–100 reviews in the feed, so their patterns are qualitative.
- Reddit sentiment on these patterns could not be checked.

---

## Q3. Which features are most loved across apps?

### Takeaway
The most praised elements are:
- **"Learn instead of doomscroll"** (a TikTok or Instagram replacement).
- **Home and lock-screen widgets.**
- **Linked sources / "read more" articles.**
- **Personalisation by interest category.**
- **Beautiful, calm design.**
- **Shareable "conversation starter" facts.**
- **Audio narration.**
- Light gamification (streaks, a quick quiz).

### Cited Findings
- **Doomscroll replacement:**
  - "far better than tiktok" (Monkey Taps). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=924977069/sortby=mostrecent/json)
  - "swap TikTok with something easy" (Nerdish). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1552613187/sortby=mostrecent/json)
  - "The Humane Space is a perfect alternative to doom scrolling". — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6443709613/sortby=mostrecent/json)
  - "I scroll it before bed instead of TikTok" (FactTok). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6752566923/sortby=mostrecent/json)
  - "Way better than scrolling through social media" (Of The Day). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6741198633/sortby=mostrecent/json)
  - "instead of doom scrolling social media apps" (Curio – Unrot). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6757250584/sortby=mostrecent/json)
- **Widgets:**
  - "I love having the widget" (Monkey Taps). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=924977069/sortby=mostrecent/json)
  - "Make it a widget trust me" (Ultimate Facts). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1477824910/sortby=mostrecent/json)
  - "You can make it a widget too" (Fact of the Day). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1593916144/sortby=mostrecent/json)
  - "easy to use widgets on my Lock Screen" (Widget 17). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1426722415/sortby=mostrecent/json)
  - Many 2026 entrants (Of The Day, Curiosity Space & Science, DuoFacts, Curio Feed) market widgets prominently. — [Of The Day](https://apps.apple.com/us/app/id6741198633); [Curiosity Space & Science](https://apps.apple.com/us/app/id6756880503)
- **Sources and "read more":**
  - "sources for all this neat information has been listed on every article" and "actual sources linked for credibility" (Ultimate Facts). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1477824910/sortby=mostrecent/json)
  - "each fact has a linked article" (Factly). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1614132181/sortby=mostrecent/json)
  - "I'm happy there is an option to quickly look up the topic on the internet" (Monkey Taps, 2022). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=10/id=924977069/sortby=mostrecent/json)
  - The original Curiosity let users tap each fact for related articles and videos. — [MobileSyrup](https://mobilesyrup.com/2016/11/13/learn-five-new-things-every-day-with-curiosity-app-of-the-week/)
- **Personalisation by interest:**
  - "catered to my interests" (Ultimate Facts). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1477824910/sortby=mostrecent/json)
  - "the ability to customize the subjects" (Of The Day). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6741198633/sortby=mostrecent/json)
  - The original Curiosity's makers were asked for personalisation at launch: "can't wait for when it becomes personalized to me". — [Product Hunt](https://www.producthunt.com/p/curiosity/daily-curiosity-for-ios)
- **Design:** "stunning visuals" and "beautifully designed" (Humane Space); "well-designed user interface" (Of The Day); "aesthetically-appealing design" (original Curiosity). — [Humane Space RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6443709613/sortby=mostrecent/json); [Of The Day RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6741198633/sortby=mostrecent/json); [MobileSyrup](https://mobilesyrup.com/2016/11/13/learn-five-new-things-every-day-with-curiosity-app-of-the-week/)
- **Social and conversation value:**
  - "great conversation starters" and "helps with my small talk skills" (Ultimate Facts). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1477824910/sortby=mostrecent/json)
  - "sharing the fact of the day at breakfast with my family" (Fact of the Day). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1593916144/sortby=mostrecent/json)
  - Teachers using a daily fact in class (Ultimate Facts). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1477824910/sortby=mostrecent/json)
  - One complaint: shared texts carry too much promo text ("does not have to come with links and a litany of verbiage"). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1477824910/sortby=mostrecent/json)
- **Audio:** requests and praise for narration in Nerdish ("wish the listening option was free"), the Curiosity microlearning app ("I like the narrator", speed control) and Oddly Enough Plus (narration as the paid feature). — [Nerdish RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1552613187/sortby=mostrecent/json); [Curiosity RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6462845357/sortby=mostrecent/json); [Oddly Enough](https://apps.apple.com/us/app/id6758560461)
- **Streaks and quizzes:**
  - Of The Day: "excited to keep daily streaks". — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6741198633/sortby=mostrecent/json)
  - Nerdish Android: "has a streak which I love". — [Google Play](https://play.google.com/store/apps/details?id=io.nerdish.app&hl=en&gl=US)
  - Facts a Day: "quizzes are well made and force retaining". — [Google Play](https://play.google.com/store/apps/details?id=dev.seyrek.factsaday&hl=en&gl=US)
  - A Nerdish user requested "comprehension questions after you are finished reading". — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1552613187/sortby=mostrecent/json)
  - Some users dislike forced quiz formats: "facts are now being presented like Jeopardy questions … Just state the fact" (Monkey Taps). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=2/id=924977069/sortby=mostrecent/json)
- **Offline mode:** Fact of the Day advertises it. A Daily Psychology Facts user complained "I can't use this app to read offline". — [Fact of the Day](https://apps.apple.com/us/app/id1593916144); [Google Play](https://play.google.com/store/apps/details?id=com.gvapps.psychologyfacts&hl=en&gl=US)
- **Format preference:** Humane Space users split on Stories-like and heavy content ("less like instagram stories"; "Quality, Heavy … I want generally light content"). Ultimate Facts users split on short versus long ("wish they were a little longer"). — [Humane Space RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6443709613/sortby=mostrecent/json); [Ultimate Facts RSS](https://itunes.apple.com/us/rss/customerreviews/page=2/id=1477824910/sortby=mostrecent/json)

### Inferences
- A winning formula would combine:
  - a short card first, with an optional "read more" explanation and a working source;
  - an interest-based feed;
  - widgets;
  - calm, premium visuals;
  - sharing that produces clean, branded cards;
  - optional audio;
  - an optional light quiz, never a forced one.
- The "Instagram-style feed" framing fits user language well ("instead of TikTok/Instagram"). But Humane Space feedback shows that a feed which is too heavy, or too Stories-like, can feel like work.

### Gaps
- No usage or retention data on which features drive retention. Praise is anecdotal from reviews.

---

## Q4. How do these apps monetize, what do users think of it, and what are typical prices?

### Takeaway
There are three models:
1. **Hard-paywall or freemium subscriptions with a free trial.** This is dominant among the larger apps. Annual plans run about $15–$50 (outliers $80–$100), monthly about $3–$15, and **weekly $3.99–$9.99** is common, alongside lifetime $20–$100.
2. **Ad-supported**, usually with a cheap one-time "remove ads" ($0.99–$9.99).
3. **Small one-time unlocks or tip-jar models.**

Users accept fair, transparent pricing ("Worth the $15 a year", "the subscription is fair"). They react angrily to weekly pricing, trials that auto-convert to annual, paywalls on basics such as backgrounds, dark mode and audio, and lifetime purchases that are later revoked.

### Cited Findings
- **Price points (US App Store, IAP lists):**

  | App | Annual | Monthly | Weekly | Lifetime / other |
  |---|---|---|---|---|
  | Monkey Taps Facts | $14.99–$47.99 | $4.99–$9.99 | — | $19.99 / $99.99 |
  | Ultimate Facts | $29.99 / $39.99 | $4.99 | ($8.99 "weekly" per reviews) | $44.99 |
  | Nerdish | $19.99–$39.99 | $4.99 | — | quarterly $11.99 |
  | Humane Space | $29.99–$49.99 | $8.99 | — | quarterly $15.99–$19.99 |
  | Factverse | $29.99 | $5.99 / $11.99 | $3.99 | $26.99 |
  | Curiosity (microlearning) | $49.99–$69.99 | $7.99–$8.99 | $7.99–$9.99 | exit offer $34.99 |
  | Curio AI | $49.99 | $14.99 | — | — |
  | Curio Feed | $79.99 | $12.99 | $5.99 | — |
  | Knowledge: Untold History | $99.99 | $14.99 | — | — |
  | Of The Day | $14.99–$24.99 | $3.99 | — | $59.99 |
  | DuoFacts | $14.99 | $7.99 | — | $29.99 |
  | Factasive | $14.99 | $1.99 | — | — |
  | Oddly Enough | $14.99 | $1.99 | — | — |
  | Denwee | $17.99 | $2.99 | $3.99 | — |
  | Faktly | $9.99 | $0.99 | — | — |
  | DailyFacts (VGO) | $9.99 | $1.99 | — | — |
  | Sourced | $29.99 | $5.99 | — | $59.99 |
  | Facts a Day | $14.99 | $2.49 | $0.69 | — |
  | Fact of the Day | — | — | — | $1.99 lifetime supporter only |
  | Factly (Positive Mindset) | — | — | — | $9.99 one-off |
  | Little Known Facts | — | — | — | $0.99 ad-free |
  | CrazyFacts | — | — | — | $3.99 remove ads |
  | Curiosity Hub | — | — | — | $2.99 per section / $9.99 remove ads |

  — App Store listings: [Monkey Taps](https://apps.apple.com/us/app/id924977069), [Ultimate Facts](https://apps.apple.com/us/app/id1477824910), [Nerdish](https://apps.apple.com/us/app/id1552613187), [Humane Space](https://apps.apple.com/us/app/id6443709613), [Factverse](https://apps.apple.com/us/app/id1512653136), [Curiosity](https://apps.apple.com/us/app/id6462845357), [Curio AI](https://apps.apple.com/us/app/id6739725206), [Curio Feed](https://apps.apple.com/us/app/id6781121127), [Knowledge](https://apps.apple.com/us/app/id6744873533), [Of The Day](https://apps.apple.com/us/app/id6741198633), [DuoFacts](https://apps.apple.com/us/app/id6752511858), [Factasive](https://apps.apple.com/us/app/id6760104653), [Oddly Enough](https://apps.apple.com/us/app/id6758560461), [Denwee](https://apps.apple.com/us/app/id6756196669), [Faktly](https://apps.apple.com/us/app/id6760583824), [DailyFacts](https://apps.apple.com/us/app/id6746777421), [Sourced](https://apps.apple.com/us/app/id6824324641), [Facts a Day](https://apps.apple.com/us/app/id6755321394), [Fact of the Day](https://apps.apple.com/us/app/id1593916144), [Factly](https://apps.apple.com/us/app/id1614132181), [Little Known Facts](https://apps.apple.com/us/app/id6760329034), [CrazyFacts](https://apps.apple.com/us/app/id6755912542), [Curiosity Hub](https://apps.apple.com/us/app/id1460997984)
- **Revenue mix of the leaders is ad-heavy:** AppGoblin estimates Monkey Taps Facts (iOS) at 32% IAP / 68% ads and Ultimate Facts (Android) at 32% / 68%. Nerdish iOS and Humane Space are 100% IAP. Daily Insights Studio's Daily Facts is 100% ads. — [AppGoblin Monkey Taps](https://appgoblin.info/apps/924977069); [AppGoblin Ultimate Facts](https://appgoblin.info/apps/com.viyatek.ultimatefacts); [AppGoblin Nerdish](https://appgoblin.info/apps/1552613187); [AppGoblin Humane Space](https://appgoblin.info/apps/6443709613); [AppGoblin Daily Facts](https://appgoblin.info/apps/com.gvapps.facts)
- **Paywall placement:** Monkey Taps puts a long onboarding questionnaire before a 3-day trial ("Answer 100 questions and customize the app just to find out you get 3 days free"). It also locks rotating categories daily ("the specific categories locked every day"). Humane Space offers a 7-day trial that defaults to annual. Curiosity (microlearning) runs a "Yearly Sub (7 Day Free)" plus an "Exit Offer". — [Monkey Taps RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=924977069/sortby=mostrecent/json); [Humane Space RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6443709613/sortby=mostrecent/json); [Curiosity](https://apps.apple.com/us/app/id6462845357)
- **User reactions, positive:**
  - "Worth the $15 a year" (Monkey Taps). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=2/id=924977069/sortby=mostrecent/json)
  - "worth the small subscription fee!" (Ultimate Facts, 2023). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=2/id=1477824910/sortby=mostrecent/json)
  - "the ads are minimal and the subscription is fair. you can genuinely enjoy the app for free too" (Facts a Day). — [Google Play](https://play.google.com/store/apps/details?id=dev.seyrek.factsaday&hl=en&gl=US)
  - Rewarded-ad unlocks were praised: "Thank you for making this app work for broke people" (Nerdish). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=2/id=1552613187/sortby=mostrecent/json)
  - "Price is better than any of the other fact apps" (Widget 17). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1426722415/sortby=mostrecent/json)
- **User reactions, negative:**
  - "8.99 a week, kinda steep no?" and "$9 a week is absurd. I'd love to do a one time purchase" (Ultimate Facts). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1477824910/sortby=mostrecent/json)
  - "you literally HAVE TO PAY FOR THIS APP" (Monkey Taps). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=924977069/sortby=mostrecent/json)
  - "Gives you 3 facts then tries to charge you $8" and "$7.99/month No thanks" (10,500+ Cool Facts, 2019–2020). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=315194952/sortby=mostrecent/json)
  - "Needs Subscription … requires a subscription to do anything" (Humane Space). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6443709613/sortby=mostrecent/json)
  - "Cool, but worth 20 bucks a month?" (Curiosity Quench). — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6477122088/sortby=mostrecent/json)
  - Paywalls on basics: dark mode (Nerdish Android), plain background (Monkey Taps), audio (Nerdish). — [Google Play](https://play.google.com/store/apps/details?id=io.nerdish.app&hl=en&gl=US); [Monkey Taps RSS](https://itunes.apple.com/us/rss/customerreviews/page=2/id=924977069/sortby=mostrecent/json)
- **Ads paired with paid tiers:** a Monkey Taps reviewer found ad-like facts "after I paid for a subscription". Ultimate Facts reviewers say ads are "long, invasive" with a delayed close button. — [Monkey Taps RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=924977069/sortby=mostrecent/json); [Ultimate Facts RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=1477824910/sortby=mostrecent/json)
- **Paywall tooling:** AppGoblin detects RevenueCat on Monkey Taps (Android), Ultimate Facts (iOS) and Nerdish, and RevenueCat plus Superwall on Humane Space. This points to heavy paywall A/B testing, consistent with the many parallel price points in the IAP lists. — [AppGoblin](https://appgoblin.info/apps/com.hrd.facts); [AppGoblin](https://appgoblin.info/apps/6443709613)

### Inferences
- The modal "serious" price is about $30–$40 a year with a monthly option around $5–$9. Under $20 a year is perceived as fair. Weekly plans of $4–$9 are perceived as exploitative in this low-stakes category.
- Transparent trials (clear reminders, an easy cancel, a choice of plan) and a usable free tier are themselves review-saving features. Lifetime plans create long-term liability: revoking them generated some of the most bitter reviews.
- Mixing paid subscriptions with sponsored "facts" destroys trust. If sponsorship is ever used, it must be labelled.

### Gaps
- Conversion rates, trial-start rates and ARPU for these apps are not public.
- Paywall placement was inferred from reviews, not by installing the apps.

---

## Q5. Did any of these apps achieve meaningful scale, and which failed or were abandoned and why?

### Takeaway
Only Monkey Taps' "Facts" has clear mass scale, with roughly 70k US iOS ratings and an estimated ~4.9M iOS installs, ~534K MAU and "$50K+/month". Ultimate Facts (an estimated ~3.3M Android installs, 1M+ on Play) and Daily Psychology Facts (1M+) are a second tier. Nerdish and Kinnu are in the hundreds of thousands.

Most of the 30+ apps launched in 2025–2026 (especially "Curio"/"Curiosity" names) have 0–20 ratings and <1K–5K downloads. The best-known failure is Discovery's original Curiosity app, shut down around 2020 for reasons that were never stated. Many 2009–2015-era fact apps are simply abandoned.

### Cited Findings
- **Scale leaders:**
  - Monkey Taps Facts: iOS US 70,695 ratings; Android 500K+ (14.9K reviews). AppGoblin estimates iOS at about 4.9M installs, 534K MAU and $50K+/mo, adding about 18K installs per week. — [iTunes Search API](https://itunes.apple.com/search?term=daily+facts&entity=software&country=us&limit=25); [Google Play](https://play.google.com/store/apps/details?id=com.hrd.facts&hl=en&gl=US); [AppGoblin](https://appgoblin.info/apps/924977069)
  - Company-level claim: "over 50 million total downloads across its apps" for Monkey Taps. This is self-reported and comes from a secondary aggregator. — [unanswered.io](https://unanswered.io/guide/monkey-taps-ownership-revenue-founder)
  - Ultimate Facts: 1M+ on Play (46.6K reviews); AppGoblin estimates about 3.3M installs, 179K MAU and $10K+/mo. — [Google Play](https://play.google.com/store/apps/details?id=com.viyatek.ultimatefacts&hl=en&gl=US); [AppGoblin](https://appgoblin.info/apps/com.viyatek.ultimatefacts)
  - Daily Psychology Facts: 1M+ on Play (24.7K reviews); AppGoblin estimates about 4.4M installs. — [Google Play](https://play.google.com/store/apps/details?id=com.gvapps.psychologyfacts&hl=en&gl=US); [AppGoblin](https://appgoblin.info/apps/com.gvapps.psychologyfacts)
  - Kinnu: 500K+ on Play (an estimated ~863K installs). Nerdish: an estimated ~228K iOS installs plus 50K+ on Android. — [Kinnu Play](https://play.google.com/store/apps/details?id=xyz.kinnu&hl=en&gl=US); [AppGoblin Nerdish](https://appgoblin.info/apps/1552613187)
- **Mid and small apps:**
  - Humane Space: an estimated ~36K installs combined and ~1.3K MAU, despite a premium positioning and heavy Instagram advertising ("Humane Space had been in my radar for a while due to their top notch advertising"). — [AppGoblin](https://appgoblin.info/apps/6443709613); [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6443709613/sortby=mostrecent/json)
  - Curiosity Quench: self-reported between "$3,000/month MRR" and "$15k/mo" (inconsistent founder claims). Third-party estimates are "<$10K/month" with about 73K Android installs. — [Starter Story](https://www.starterstory.com/stories/i-built-a-10k-month-app-from-my-mom-s-basement); [Superwall podcast](https://www.buzzsprout.com/2522779/episodes/18406414-jack-friks-he-went-from-struggling-to-make-1-from-his-app-to-turning-down-1m); [AppGoblin](https://appgoblin.info/apps/com.curiosityquench)
  - Facts a Day: about 12K installs, declining. Curiosity (microlearning): about 18K installs. — [AppGoblin](https://appgoblin.info/apps/dev.seyrek.factsaday); [AppGoblin](https://appgoblin.info/apps/6462845357)
- **The 2025–2026 long tail:** iTunes Search API results show dozens of 2026 launches with 0–14 US ratings, including:
  - Curio: Curated Facts, Curio: Daily Facts, Curio: Interesting Facts, Curio: Feed Your Curiosity, Curiosa;
  - Faktly, Factasive, Denwee, Knowy, Sourced, Nib, Tidbit, Fact Snack, Factive, Scroll to Learn, IpsoFacto, Almanac.

  Play installs for the ones checked are 100+ to 5K+. — [iTunes Search API](https://itunes.apple.com/search?term=curio+facts&entity=software&country=us&limit=25); [iTunes Search API](https://itunes.apple.com/search?term=daily+facts&entity=software&country=us&limit=25); [Curio Feed Play](https://play.google.com/store/apps/details?id=app.curio.app&hl=en&gl=US); [Denwee Play](https://play.google.com/store/apps/details?id=app.denwee.factlyapp&hl=en&gl=US)
- **Original Curiosity (Curiosity.com / Discovery):**
  - The company was founded by Discovery's digital strategy chief Gabe Vehovsky. It launched in Jan 2014, was spun out of Discovery in Nov 2014 with a **$6M Series A** (Pritzker Group VC, Origin Ventures, Chicago Ventures, Corazon Capital), and Discovery remained a content partner. — [Wikipedia](https://en.wikipedia.org/wiki/Curiosity_(website))
  - The "Daily Curiosity for iOS" app ("The top 5 things to learn on Curiosity.com, delivered daily") launched on Product Hunt on Jun 23, 2015. — [Product Hunt](https://www.producthunt.com/posts/curiosity)
  - Wikipedia's uncited discontinuation section says the site was discontinued in 2020 and "In September 2020, the redirects stopped working." — [Wikipedia](https://en.wikipedia.org/wiki/Curiosity_(website))
  - AlternativeTo lists the apps as discontinued. — [AlternativeTo](https://alternativeto.net/software/curiosity/about)
  - Maker Andy O'Dower on Product Hunt, about 6 years ago: "Curiosity was acquired by Discovery. Not 100% sure why the decided to shut down the app however." — [Product Hunt](https://www.producthunt.com/p/curiosity/daily-curiosity-for-ios)
  - A commenter speculated: "learning is against human nature and users are more centered towards entertainment then to learn." — [Product Hunt](https://www.producthunt.com/p/curiosity/daily-curiosity-for-ios)
  - The app still has nostalgic users: "After the OG curiosity app got canned by Discovery.com, I was in mourning" [2025]; "Since the old curiosity app stop being available … I have been craving for an app like this" [2024]. — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=6462845357/sortby=mostrecent/json)
  - Discovery still runs a "Curiosity Daily" podcast. — [Apple Podcasts](https://podcasts.apple.com/in/podcast/curiosity-daily/id1262100467)
  - Note: Wikipedia and AlternativeTo give no reasons, and the shutdown date rests on an uncited Wikipedia section.
- **Abandoned or dormant apps (last update):**
  - Random Fact of the Day – DailyBrain: 564 ratings, last update 2015-02-18.
  - TIL – Today I learned: 2015.
  - Weird Facts 1000!: 368 ratings, 2018.
  - Random Facts 3500+: 316 ratings, 2019.
  - Calendarium: 2,263 ratings, 2020.
  - 10,500+ Cool Facts: 8,276 ratings, 2021-11-14.
  - Erudite: 2021, single version.

  — [iTunes Search API](https://itunes.apple.com/search?term=fun+facts&entity=software&country=us&limit=25); [iTunes Search API](https://itunes.apple.com/search?term=facts+a+day&entity=software&country=us&limit=15)
  - On Android: FactDaily (Happy App Lab, 10K+; last update Mar 17, 2023), Essential Facts (50K+; Apr 2, 2024), Fun Facts: Did you Know (Appalex; May 4, 2024). — [FactDaily Play](https://play.google.com/store/apps/details?id=com.happyapplab.factdaily&hl=en&gl=US); [Essential Facts Play](https://play.google.com/store/apps/details?id=com.hamoontech.didyouknow&hl=en&gl=US); [Appalex Play](https://play.google.com/store/apps/details?id=com.berryapps.facts&hl=en&gl=US)
  - Newer dormant apps: Curiosity Hub (Aug 2024), DailyFacts VGO (Jul 2025), Snapfact (Jul 2025), Faktly (no update since its Jun 2026 launch). — [Curiosity Hub](https://apps.apple.com/us/app/id1460997984); [DailyFacts](https://apps.apple.com/us/app/id6746777421); [Snapfact Play](https://play.google.com/store/apps/details?id=com.snapfact&hl=en&gl=US); [Faktly](https://apps.apple.com/us/app/id6760583824)
- **Why the old app lost users (direct evidence):** 10,500+ Cool Facts reviewers in 2020 attributed churn to aggressive monetisation and feature bloat: "Why did you mess with the original app? I don't want fireworks, bundles, or snapping sounds. Just the facts please." and "Had it for YEARS … the new updates are terrible with all the ways they are trying to take money from you". — [RSS](https://itunes.apple.com/us/rss/customerreviews/page=1/id=315194952/sortby=mostrecent/json)

### Inferences
- Scale in this category has come from a long-running, widget-centric, ad-plus-subscription "random facts" utility (Monkey Taps, active since 2014). It did not come from premium editorial products. The premium and design-led app (Humane Space) has small estimated usage despite heavy advertising.
- So a premium, editorially curated product would compete on trust and quality in a market where the leader is perceived as unreliable. Paid acquisition alone has not produced scale for premium entrants.
- Barriers to building these apps have collapsed in 2025–2026 (the AI-generated "Curio" clones), which makes undifferentiated AI fact apps a commodity. Visible human editing, real sources and multilingual quality are the plausible moats.
- The original Curiosity's fate suggests a corporate-strategy shutdown rather than user rejection: an acquisition/integration into Discovery followed by the site going offline. It is not proven that the daily-learning format itself failed.

### Gaps
- No Sensor Tower, Appfigures or AppMagic public figures were found for any app in this category. AppGoblin's numbers are modelled and use wide revenue brackets.
- No confirmed cause or exact date for the original Curiosity app shutdown beyond a Product Hunt comment and an uncited Wikipedia section.
- No public post-mortems from makers of failed fact apps were found, and Reddit (r/SideProject) was inaccessible.
