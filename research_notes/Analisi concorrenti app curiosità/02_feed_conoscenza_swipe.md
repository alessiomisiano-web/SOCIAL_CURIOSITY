# Knowledge-feed / swipe-to-learn apps ("doomscroll but learn something"): app-by-app dossier and cross-app lessons

Research date: 1 December 2026. Sources: App Store listings (US storefront unless noted), Product Hunt, Indie Hackers, tech press, app-intelligence estimates. App Store version histories show dates without a year for the current year; where a date has no year on the listing, I note "(year not shown; probably 2026)". Third-party revenue/download estimates (ScreensDesign, AppGoblin, Latka) are models, not company figures, and are flagged as such.

---

## 1. App-by-app dossier: who they are, how they work, what users praise and criticize

### Takeaway
The category splits into two very different groups. A handful of **scaled, subscription-funded "bite-sized learning" apps** (Headway, Blinkist, Imprint, Nibble, plus Revyze for students) have tens of thousands of ratings, professionally produced content and hard paywalls. A long tail of **2025–2026 indie "TikTok for Wikipedia / swipe to learn" apps** (DeepSwipe, Curio, Wiki Rabbit, Studii, Upscroll, LearnFeed, Sift/Scope, Knowville, CogniScroll, Krum, MindBits, etc.) have between 0 and 16 App Store ratings and 1–19 Product Hunt upvotes. In the scaled group, users mostly praise visual design, short format and audio. They mostly complain about billing/trial traps, missing depth and, recently, AI-generated filler. The indie group has almost no public feedback, which is itself the main finding: very little traction.

### Cited Findings

#### A. Indie / small "TikTok-for-knowledge" feeds (2024–2026)

**1. WikiTok (web project by Isaac Gemal, 2025)**
- What: a web app/PWA showing random Wikipedia articles in a vertical infinite feed (full-screen image, short excerpt, "Read More" link to Wikipedia). It has no ads and no algorithm, supports 14 languages and has sharing. The code is open on GitHub. — [Tubefilter, 11 Feb 2025](https://www.tubefilter.com/2025/02/11/wikitok-tiktok-wikipedia-scrolling-learning-project-isaac-gemal/)
- Origin: on 3 Feb 2025, Tyler Angert (Patina Systems) tweeted "Insane project idea: all of wikipedia on a single, scrollable page". Gemal had the site live about two hours later. — [Tubefilter](https://www.tubefilter.com/2025/02/11/wikitok-tiktok-wikipedia-scrolling-learning-project-isaac-gemal/)
- Build: about 1.5 hours of tinkering. Gemal estimated AI tools did about 90% of the work. "The code is very simple, there's no backend at all" (it calls the Wikipedia API from the frontend). — [Popular Science, 10 Feb 2025](https://www.popsci.com/technology/wikitok-wikipedia-tiktok/)
- Algorithm stance: many users asked by message and GitHub issue for a recommendation algorithm, and Gemal refused: "we're already ruled by ruthless, opaque algorithms..." (to Ars Technica, via [Tubefilter](https://www.tubefilter.com/2025/02/11/wikitok-tiktok-wikipedia-scrolling-learning-project-isaac-gemal/)). Also: "I put my foot down several days ago and people have mostly been respectful", and "I think we may be entering a cycle where people want a more primitive form of the internet". He compared it to StumbleUpon. — [Popular Science](https://www.popsci.com/technology/wikitok-wikipedia-tiktok/)
- Monetization: none. Quote reported from Ars Technica: "I have no grand plans for some sort of insane monetized hyper-calculating TikTok algorithm. It is anti-algorithmic, if anything." — reported via [PC Gamer](https://www.pcgamer.com/hardware/give-your-wikipedia-rabbit-hole-deep-dives-a-dollop-of-dopamine-by-reading-them-in-an-anti-algorithm-tiktok-style-feed) (seen in a search snippet; the article was not fetched)
- Press criticism: WikiTok "may not be the cure-all" for doomscrolling. The randomized "grab bag" lacks the tailoring that drives engagement. — [Popular Science](https://www.popsci.com/technology/wikitok-wikipedia-tiktok/)
- User comment (Reddit r/technews, Feb 2025, via a mirror): WikiTok is "addictive in its own way, but without an invasive algorithm tracking you" (seen in a search snippet). — [r/technews mirror](https://redlib.hbubli.cc/r/technews/comments/1iklkan/developer_creates_endless_wikipedia_feed_to_fight)
- Press reach: covered by Tubefilter, PopSci, PC Gamer, Business Insider (first-person essay "An infinite Wikipedia scroll I created in mere hours went viral. I think people may be tired of curated algorithms"), and in Spanish, Portuguese, Italian and Ukrainian outlets ([Business Insider NL URL](https://www.businessinsider.nl/an-infinite-wikipedia-scroll-i-created-in-mere-hours-went-viral-i-think-people-may-be-tired-of-curated-algorithms/), [TuttoAndroid](https://www.tuttoandroid.net/news/2025/02/11/wikitok-sito-wikipedia-scrolling-verticale-1078979/), [Xataka MX](https://www.xataka.com.mx/aplicaciones/crees-que-tiktok-no-tiene-contenido-valor-este-desarrollador-creo-su-version-wikipedia)).
- Traffic/user numbers: not available (the Business Insider essay could not be fetched).
- Status: no reliable information after early 2025.

**1b. "WikiTok - Scroll, Read & Learn" (App Store app using the same name, not Gemal's)**
- Developer: Ahmadi Tech (seller WebLink Inc, © 2025). Rating 4.0 from 7 ratings (Canadian storefront). Subscriptions: Pro $9.99/$12.99, Yearly $39.99, Pro Yearly $49.99. Version 1.7 shipped 10 Feb 2025, a week after the viral web project, and the app was still updated in 2026 (v2.7 on 1 May). It adds comments, trending topics, follows and notifications. Category: Entertainment. — [App Store CA](https://apps.apple.com/ca/app/wikitok-scroll-read-learn/id6584225756)
- Complaint: "Not free", "Good idea, but no free version atm (only trial or paid)" (Jul 2025). Another review asks for a "view more" option that doesn't open a webpage, and reports that scrolling up doesn't return to the previous article. — [App Store CA](https://apps.apple.com/ca/app/wikitok-scroll-read-learn/id6584225756)

**2. Curio - Unrot Your Brain**
- Developer: Colby Crowne. iOS (iPhone/iPad/Mac/Vision), English. Version 1.0 released 24 Jan (year not shown; probably 2026). Updates on 29 Jan and 20 May (image-loading fixes). — [App Store](https://apps.apple.com/us/app/id6757250584)
- Content: public Wikipedia articles (not affiliated with Wikimedia). Swipe, tap to read more, save. No AI is mentioned, and no courses or progress tracking. — [App Store](https://apps.apple.com/us/app/id6757250584)
- Feeds: "For You" (interest-matched), "On This Day" and Random. Pitched as "TikTok for Wikipedia". — [Product Hunt](https://www.producthunt.com/products/curio-unrot-your-brain)
- Pricing: free with subscriptions at $3.99/month and $19.99/year. — [App Store](https://apps.apple.com/us/app/id6757250584)
- Rating: 5.0 from 2 ratings. Praise: "instead of doom scrolling social media apps"; "Love using this app to go down Wikipedia rabbit holes". — [App Store](https://apps.apple.com/us/app/id6757250584)
- Status: active but minimal (the last update fixed images).

**3. DeepSwipe: Knowledge Feed**
- Developer: Peter Denniss (App Store). The Product Hunt maker handle is "Paludis". v1.0 on 8 Apr (probably 2026; Product Hunt shows the post as "7mo ago"). Languages EN and JA (JA added in v2.0). Latest v3.3.0 (late Nov 2026) adds "Story Chat". — [App Store](https://apps.apple.com/app/id6761348532), [Product Hunt](https://www.producthunt.com/p/deepswipe/deepswipe-tiktok-for-learning)
- Content: short fact-based stories (history, science, psychology, tech, space, philosophy) from "trusted sources", with sources shown on each story. Audio narration. "No AI-generated visuals": images come from NASA, The Met and Wikimedia Commons. Product Hunt describes "30–60 second narrated, animated stories" built from Wikipedia. — [App Store](https://apps.apple.com/app/id6761348532), [Product Hunt](https://www.producthunt.com/p/deepswipe/deepswipe-tiktok-for-learning)
- Personalization: "the feed adapts as you swipe and introduces new topics outside your usual interests". — [App Store via search](https://apps.apple.com/app/id6761348532)
- Gamification, added progressively: quizzes (Aug), XP, levels per domain (Science, History, Society & Culture), weekly/monthly/all-time leaderboards, "Deep Dives" (guided story series ending in a quiz, Oct) and Saved Terms. — [App Store](https://apps.apple.com/app/id6761348532)
- Monetization changed over time: AlternativeTo said "100% free, no ads, no subscriptions" ([AlternativeTo](https://alternativeto.net/software/deepswipe/about/)). DeepSwipe Pro ($3.99 / $24.99) arrived in v3.1.0 (21 Oct). — [App Store](https://apps.apple.com/app/id6761348532)
- Maker learning: "automating the retrieval of images that are highly relevant, engaging, and properly licensed is tough". The maker also asked whether a web "Wikipedia Summarizer" (used for SEO) had standalone demand. — [Product Hunt](https://www.producthunt.com/p/deepswipe/deepswipe-tiktok-for-learning)
- Traction: 4.9 from 8 ratings. Product Hunt shows 1 upvote and about 9 followers. Review: "Real knowledge… A better use of idle time. Learn something interesting, instead of watching junk." — [App Store](https://apps.apple.com/app/id6761348532), [Product Hunt](https://www.producthunt.com/p/deepswipe/deepswipe-tiktok-for-learning)
- Status: active and iterating quickly (it is the most feature-rich of the indie group).

**4. Wiki Rabbit**
- Developer: Berkem Peker. iPhone only, English, 1.2 MB, free with ads. v1.0 on 8 Mar, v1.1 on 31 May (year not shown; probably 2026). — [App Store](https://apps.apple.com/us/app/wiki-rabbit/id6758901002)
- Content: only Wikipedia "Good Articles" ("reviewed for accuracy and quality"), CC BY-SA 4.0. — [App Store](https://apps.apple.com/us/app/wiki-rabbit/id6758901002)
- Algorithm: Random mode, or a "Session For You" mode that adapts to opens, skips and dwell time and then resets at the end of the session. It shows a "Why this?" explanation for each suggestion. Other features: no account, a shareable "rabbit-hole trail", bookmarks and a dark mode. — [App Store](https://apps.apple.com/us/app/wiki-rabbit/id6758901002)
- Ratings: not enough ratings to display.

**5. Rabbit Hole (findrabbithole.com)**
- Maker: Manan Bhalodia. Product Hunt launch 13 Dec 2024. iOS, free. Tagline: "Dive into endless learning". The user starts from a topic and moves to adjacent topics, with daily recommendations. 19 upvotes, 13 followers, no reviews. Maker comment: "My first app on product hunt! I created this to help people learn new things every day". — [Product Hunt](https://www.producthunt.com/products/rabbit-hole), [Product Hunt launches](https://www.producthunt.com/products/rabbit-hole/launches)
- Whether content is AI-generated is not stated. Current status not verified.

**6. Studii - doomscroll & learn**
- Developer: Chengkai Xue. iOS, English, free (no IAP listed). v1.0 on 14 Nov 2025, frequent updates until v1.4.2 on 11 Jan (probably 2026) and nothing visible after that. — [App Store](https://apps.apple.com/us/app/studii-doomscroll-learn/id6755154363)
- Content: **AI-generated** 2-minute micro-lessons ("New content added constantly by our AI pipeline"). Two modes: "Brainrot Mode" (fast) and "Study Mode" (calmer). Topics are AI, tech, finance, entrepreneurship, certifications and career skills. It has streaks, progress tracking and a quiz section (v1.2.0). — [App Store](https://apps.apple.com/us/app/studii-doomscroll-learn/id6755154363)
- Ratings: not enough to display in the US. The Canadian storefront showed one 5.0 rating ([App Store CA](https://apps.apple.com/ca/app/studii-doomscroll-learn/id6755154363), via search snippet).

**7. Upscroll (now "Micro Learning: Upscroll", formerly "Daily Facts & Shorts: Upscroll")**
- Developer: Uprise Labs Bilgi Teknolojileri A.Ş. (Turkey). v1.0.0 on 9 Aug 2025. Languages: **EN, FR, DE, IT, PT, ES, TR**. — [App Store](https://apps.apple.com/us/app/-/id6747803520)
- Content: "micro facts", mini-articles and short videos. Facts are "checked against" universities, museums and scientific and historical archives, with sources available in the app. AI use is not disclosed. — [App Store](https://apps.apple.com/us/app/-/id6747803520)
- Features: personalized feed, "Today's Story", "Today in History", a Learning Map, and a **Screen Time integration that shows a fact before the user's chosen distracting apps open** (v1.0.1, Sept 2025). — [App Store](https://apps.apple.com/us/app/-/id6747803520)
- Monetization: contains advertising and also sells subscriptions (weekly $4.99, monthly $9.99, yearly $39.99, lifetime $49.99). — [App Store](https://apps.apple.com/us/app/-/id6747803520)
- Rating: 4.7 from 16 ratings. No written reviews visible.

**8. LearnFeed**
- Developer: Michael Hebeisen. iOS, English, free, no IAP, "no ads, no tracking". v1.0 on 7 Apr (© 2026), latest v1.40 on 12 Aug. — [App Store](https://apps.apple.com/us/app/learnfeed/id6759826284)
- Content: more than 5,000 "bites" across 13 categories, "drawn from books, research, and trusted sources… Always cited". It offers a short (one-screen) or long version of each bite. — [App Store](https://apps.apple.com/us/app/learnfeed/id6759826284)
- Gamification: daily goal (3–20 bites), streaks with cross-device sync, a quiz that **unlocks only after reading 25 bites** (Easy/Hard), monthly stats. Also a Library exportable to PDF, share-as-image and daily reminders. — [App Store](https://apps.apple.com/us/app/learnfeed/id6759826284)
- Rating: 5.0 from 1 rating ("Very good").

**9. Sift: Knowledge Feed, renamed "Scope: The Informative Feed"**
- Developer: Luca Vithani. Same App Store ID (6760633857). v1.0 on 28 Apr, latest v1.0.15 on 16 Sep (probably 2026). Free, "No Subscription Required". — [App Store](https://apps.apple.com/us/app/-/id6760633857)
- Content: a **curated aggregator** with no original content: a vertical feed of videos and articles from Veritasium, TED-Ed, Nature, The Guardian, AP News and The Scientist (earlier listing text named Vsauce and Veritasium). It covers science, economics, finance, history, **geopolitics** and tech, so it is the only one in the set that mixes in news-type sources. Release notes mention an "Updated Algorithm" (May) and a "new engaging feed" (Aug). — [App Store](https://apps.apple.com/us/app/-/id6760633857), [search snippet of earlier listing](https://appgoblin.info/apps/6760633857)
- Privacy label: usage data may be used for tracking and advertising.
- Ratings: none.

**10. Knowville - Learn Daily**
- Maker: Timofey Khmelev. Product Hunt launch in 2026 ("10mo ago"). Built with Flutter and Gemini. Free. — [Product Hunt](https://www.producthunt.com/products/knowville-learn-daily)
- Content: **AI-summarized** mini-articles under 60 seconds (science, history, tech, arts). The feed adapts to topic preferences, likes, categories and **quiz results**. — [Product Hunt](https://www.producthunt.com/products/knowville-learn-daily)
- Maker's origin story: he used ChatGPT as a reference tool, "ran out of questions to ask", and wanted an Instagram-like feed of short educational posts. — [Product Hunt](https://www.producthunt.com/products/knowville-learn-daily)
- Traction: 1 upvote, 1 follower, no reviews.

**11. Krum (and Krumbit, a different app)**
- Krum: free iPhone app with no account. One fact per swipe, 20–30 words, 31 topics ("space anomalies" to "true crime"), designed for "about a minute a day". No ratings. — [App Store (ID storefront), via search snippet](https://apps.apple.com/id/app/krum/id6761249270). The listing returned HTTP 404 when I fetched it on 1 Dec 2026, so the app may have been removed (unverified).
- Krumbit: Learn While Scrolling. Short-video learning (science, health, history) with quizzes, daily streaks, leaderboards, in-game currency and progress tracking. Listed as beta. — [App Store](https://apps.apple.com/us/app/id6747910126)

**12. Diven**
- An Indie Hackers product described as a "curiosity app: pick a topic, get facts & discoveries". It offers short explainers and then "suggests related directions if they want to dive deeper". It does not appear to be an infinite feed. — [Indie Hackers product](https://www.indiehackers.com/product/diven)
- Founder post title: "I kept choosing between doomscrolling and ChatGPT homework when I just wanted to learn something, so I built an app that does neither". — [Indie Hackers post](https://www.indiehackers.com/post/i-kept-choosing-between-doomscrolling-and-chatgpt-homework-when-i-just-wanted-to-learn-something-so-i-built-an-app-that-does-neither-yrSDgiYlq3cwUOYyh2Lu). The post body returned 403, so there are no numbers.

**13. CogniScroll**
- Solo developer Yonus Ehsan. Tagline: "TikTok for smart people — Scroll and Learn!" A PWA (React/Vite/Supabase) that installs to the home screen and works offline. "100% free — No ads, no paywalls, no premium tiers". Guests can browse, and an account is needed to save. Built with Claude Haiku 4.5, Gemini 2.5 and bolt.new. Product Hunt launch in 2026 ("9mo ago"). — [Product Hunt](https://www.producthunt.com/products/cogniscroll)
- Features: **rarity-tiered cards (Common/Rare/Epic/Legendary)**, 3 reading levels (Easy/Normal/Advanced), 30+ niche categories (espionage, money psychology, body language, survival), a personalized feed based on category weights and diversity filters, and short videos in the feed. — [Product Hunt](https://www.producthunt.com/products/cogniscroll); XP and streaks per [AlternativeTo](https://alternativeto.net/software/cogniscroll/about)
- Maker quotes: he opened TikTok "for 5 minutes" and was there "2 hours later having learned absolutely nothing", then spent months tuning category weights, diversity filters and rarity assignments. — [Product Hunt](https://www.producthunt.com/products/cogniscroll)
- Traction: 2 upvotes, 2 followers, no reviews.

**14. Reelly: Scroll & learn**
- Developer: Reelly AB (Stockholm). Free iPhone app: "captivating micro-articles that combine stunning visuals with surprising insights, curated just for you". Interactive quizzes, personalized feed, a link to the app's subreddit. Subscriptions $6.99 and $69.99. Not enough ratings. — [App Store listings via search](https://apps.apple.com/us/app/reelly-scroll-learn/id6737239036?uo=4)
- Status: both the US and MZ App Store URLs returned **HTTP 404** on 1 Dec 2026, so the app has probably been removed or delisted (unverified).

**15. I Learned This Today**
- Developer: Steven Askew. Free iOS app with IAP that wraps a website: "1,500+ short, friendly articles that answer questions you never knew you had". The content is apparently human-written for the website. — [App Store via search snippet](https://apps.apple.com/us/app/-/id6755923446), [AppGoblin](https://appgoblin.info/apps/6755923446)
- Status: the App Store URL returned 404 on 1 Dec 2026, so it may have been removed (unverified).

**16. MindBits – 2 min learning**
- Microlearning app: bite-sized topics followed by quizzes, with XP, levels, streaks and a weekly recap. Its stated goal is to "break the habit of doomscrolling". Google Play shows 100+ downloads (search snippet). — [Google Play](https://play.google.com/store/apps/details?id=com.app.mindbits), [Product Hunt](https://www.producthunt.com/p/mindbits-2-min-learning), [Peerlist](https://peerlist.io/dgx98/project/mindbits--2-min-learning)

**17. ScrollEd (pre-launch / demo stage)**
- A Palo Alto startup founded by Utsav Gupta (Stanford) and Rebecca Neff (UPenn). AI turns textbooks and PDFs into a swipeable feed of short videos, audio, text explanations and quizzes, with "source grounding". "**Depth scrolling**": swipe up for a new topic, swipe sideways to go deeper into the current one. Patent-pending. Free, Pro and institutional tiers (schools upload material and get engagement data). Was set to pitch at TechCrunch Disrupt. — [TechRepublic, 22 Sep 2026](https://www.techrepublic.com/article/news-scrolled-ai-infinite-scroll-learning-tool/)
- The article's caveat: easier consumption does not guarantee retention, and a feed could encourage skimming. — [TechRepublic](https://www.techrepublic.com/article/news-scrolled-ai-infinite-scroll-learning-tool/)

**18. Wondering - Learn Anything (AI course generator, adjacent)**
- Wondering Labs, Inc. (Y Combinator). Founders Cheng-Wei Hu (formerly NotebookLM) and Angelica Kosasih. YC page: more than 12k people completed over 42k lessons (may be dated). — [YC](https://www.ycombinator.com/companies/wondering)
- Rating 4.7 from 102 ratings. EN and Traditional Chinese. Users enter a topic, link or PDF and the AI builds a roadmap of 3-minute visual lessons, plus podcasts, practice questions, "Global Review" (spaced review), a Live Tutor mode and **Friend Streaks** (up to 3 friends). Pro $14.99/mo or $107.99/yr; Max $29.99 or $199.99. — [App Store](https://apps.apple.com/us/app/-/id6754904253)
- Praise: "it can generate a personalized learning path in seconds"; "lessons are super easy but at the same time really valuable"; "breaks down complex concepts into bit-sized learning experience". Complaint: "The flowcharts in the lessons seem a bit confusing and unintuitive." — [App Store](https://apps.apple.com/us/app/-/id6754904253)

**19. Saturation: dozens of near-identical clones (existence evidence only)**
- App Store: WikiScroll ([id6742419984](https://apps.apple.com/us/app/-/id6742419984)), WikiUp ([id6748560689](https://apps.apple.com/cr/app/wikiup-explore-swipe-learn/id6748560689?l=en-GB)), WikiTok - Swipe & Learn ([id6742821727](https://apps.apple.com/us/app/-/id6742821727)), WikiTock ([id6747215810](https://apps.apple.com/us/app/wikitock/id6747215810)), Swipe Learn ([id6747906174](https://apps.apple.com/app/id6747906174)), Scroll IQ ([id6753589197](https://apps.apple.com/us/app/id6753589197)), DoomStudy ([id6755923722](https://apps.apple.com/us/app/doomstudy/id6755923722)), Doomlearning ([id6757226003](https://apps.apple.com/us/app/doomlearning/id6757226003)), Curious - Scroll & Learn ([id6747272352](https://apps.apple.com/us/app/-/id6747272352)), Scrolls - Learn Something New ([id6737126828](https://apps.apple.com/us/app/-/id6737126828)), BrainScroller ([id6754678719](https://apps.apple.com/app/id6754678719)), ScholarSwipe ([id6758861118](https://apps.apple.com/us/app/id6758861118)), Shift: Turn Scroll into Growth ([id6753281174](https://apps.apple.com/us/app/-/id6753281174)), three different apps all named "Curio" ([id6760915812](https://apps.apple.com/app/id6760915812), [id6739725206](https://apps.apple.com/app/id6739725206), [id6742377944](https://apps.apple.com/app/id6742377944)), and screen-time "unrot" apps (Unrot: Earn your Screen Time [id6746537171](https://apps.apple.com/us/app/-/id6746537171), Goodflow: Fix Brain Rot [id6757256094](https://apps.apple.com/app/id6757256094), Rot Rehab [id6797212790](https://apps.apple.com/app/id6797212790), Quit Brainrot: Smart Scroll [id6740744254](https://apps.apple.com/app/smart-scroll-replace-brainrot/id6740744254)).
- Product Hunt and dev blogs: WikiReel ([PH](https://www.producthunt.com/posts/866535)), WikiTok 3 ([PH](https://www.producthunt.com/products/wikitok-3)), Scrollopedia ([PH](https://www.producthunt.com/products/scrollopedia)), Tiny Reads ([PH](https://www.producthunt.com/p/tiny-reads/tiny-reads)), Mimir ([PH](https://www.producthunt.com/p/mimir-well-of-knowledge)), nerdsip ([PH](https://www.producthunt.com/p/nerdsip-com/nerdsip-microlearning-app)), WikiSnap ([dev.to](https://dev.to/nish2005karsh/wikisnap-i-reimagined-wikipedia-as-tiktok-heres-how-and-why-19g5)), Wiktok ([dev.to](https://dev.to/jianping_liu/wiktok-tiktok-style-endless-wikipedia-discovery-1omf)). The Mimir developer reportedly only learned after building that the idea already existed (search snippet).

#### B. Scaled / adjacent reference apps

**20. Revyze (France; "TikTok of education" for teens)**
- Founders: Guillaume Perrot (CEO) and Florent Sciberras (HEC). Launched August 2022 on iOS and Android. — [Maddyness](https://www.maddyness.com/2024/10/08/le-tiktok-de-leducation-leve-6-millions-de-dollars/), [HEC](https://www.hec.edu/en/innovation-entrepreneurship-institute/news/meet-florent-sciberras-co-founder-revyze-edtech-startup-raised-6m)
- Funding: €2M pre-seed (2022) and a €5.5M (~$6M) seed (Oct 2024) led by Speedinvest and Moonfire, for about €7.5M in total. Angels include co-founders of King and Supercell. — [TechCrunch, 7 Oct 2024](https://techcrunch.com/2024/10/07/revyze-a-tiktok-for-education-startup-draws-on-duolingo-to-add-a-bite-sized-learning-tool/), [FrenchWeb](https://www.frenchweb.fr/de-tiktok-a-la-salle-de-classe-revyze-leve-55-millions-deuros-pour-engager-generation-z-a-utiliser-son-app/449433), [Tubefilter](https://www.tubefilter.com/2024/10/08/revyze-education-test-prep-tiktok-app-seed-round/)
- Traction (company figures, Oct 2024): 1M users in two years. No. 1 free app on the App Store in June (France). **One-third of all French ninth graders used it before the national brevet exam**. About 2,000 creators, 40,000 videos and quizzes, 150M views. MAU, retention and time-in-app were not disclosed. — [TechCrunch](https://techcrunch.com/2024/10/07/revyze-a-tiktok-for-education-startup-draws-on-duolingo-to-add-a-bite-sized-learning-tool/)
- Content (2022–2024): short videos by peers (students and teachers), i.e. **human UGC from vetted creators**, plus quizzes and summary sheets grouped into "capsules" with a start, middle and end. A coin system rewards daily return and daily quizzes. The top 5% of creators per "universe" earn a share of the coins spent. Everything was free in 2024. — [TechCrunch](https://techcrunch.com/2024/10/07/revyze-a-tiktok-for-education-startup-draws-on-duolingo-to-add-a-bite-sized-learning-tool/)
- **Founder retention lesson:** the US launch (2023, SAT) did not grow steadily because US users did not open the app outside exam periods. "What we actually learned was that we had to rework the product before we could try and expand to the U.S." The goal was to "get people to use the app every week for their tests". — [TechCrunch](https://techcrunch.com/2024/10/07/revyze-a-tiktok-for-education-startup-draws-on-duolingo-to-add-a-bite-sized-learning-tool/). Earlier founder philosophy: "Our goal is that you should spend as little time as possible in the app to learn as much as possible." — [TechCrunch 2022 (via search snippet)](https://techcrunch.com/2022/10/17/revyze/)
- **2026 state (pivot toward AI and subscriptions):** "Revyze: Scroll to Learn", rated 4.5 from 279 US ratings. Revyze Plus costs $9.99, $12.99 or $44.99, plus consumable "charge" packs ($1.99 for 5, $4.99 for 20). **AI turns uploaded notes into capsules** (videos, summaries, quizzes): "AI capsule generation for US students" shipped 23 Apr, "Revyze V3" on 15 Jun, and an AI coach in July. Streaks, leagues, daily quests. 9 languages including IT and ES. — [App Store](https://apps.apple.com/us/app/revyze-scroll-to-learn/id1614818005). There is also a GCSE variant. — [AppGoblin](https://appgoblin.info/apps/1614818005)
- Third-party estimates: about 1.3M installs and about 42.3K MAU (AppGoblin estimates). — [AppGoblin](https://appgoblin.info/apps/1614818005)
- Reviews: "The app is really engaging and fun!"; an AP Bio quiz score rose "from 62 to 81 in about two weeks" (Apr 2026). Request: "I wish you could take a quiz every now and then for everything you've watched in the past hour or day." — [App Store](https://apps.apple.com/us/app/revyze-scroll-to-learn/id1614818005)

**21. Imprint: Visual Micro Learning (Polywise, Inc.)**
- Founder Daniel Terry (also founded Pocket Gems and Episode Interactive) is now Executive Chairman. Jeff Feldman has been CEO since 2024. The team includes a Director of Animation, a VP of Learning, content producers and editors. — [Imprint About](https://imprintapp.com/about), [YesPress](https://yespress.io/imprint)
- Released 26 Oct 2019 per [ScreensDesign](https://screensdesign.com/discover/apps/imprint-learn-visually/).
- App Store US: **4.8 from 62K ratings, #7 in Education (Top Free), Editors' Choice**. English only. Subscriptions $15.99/month and $74.99–$99.99/year. — [App Store](https://apps.apple.com/us/app/imprint-learn-visually/id1482780647)
- Content: human-produced **animated infographics and click-through visual cards** ("chapters" of about 2 minutes) covering bestselling books (Sapiens, Atomic Habits), courses on psychology, finance, philosophy and science, plus daily quizzes and knowledge checks. — [App Store](https://apps.apple.com/us/app/imprint-learn-visually/id1482780647)
- Recognition and funding: "Google Play Best App of 2023" ([Similarweb](https://www.similarweb.com/pt/app/google/com.polywise.lucid/bahrain/), [YesPress](https://yespress.io/imprint)). Series A of $14.9M per [YesPress](https://yespress.io/imprint) (secondary, unverified). Crunchbase lists only "pre-seed" with placeholder data ([Crunchbase](https://www.crunchbase.com/organization/imprint-24c2)).
- Third-party estimates: about $250K/month revenue and about 350K installs/month (an earlier snapshot showed $150K). — [ScreensDesign](https://screensdesign.com/discover/apps/imprint-learn-visually/)
- Praise: a user with ADHD calls it "engaging" and likes the infographics plus quizzes that reinforce key points. "The format they use keeps it simple and straight to the point." Apple editorial: "Beautifully animated visuals accompany click-through summaries". — [App Store](https://apps.apple.com/us/app/imprint-learn-visually/id1482780647)
- Requests: add audio and video, and more subjects (CS, AI, math). — [App Store](https://apps.apple.com/us/app/imprint-learn-visually/id1482780647)
- Complaints, mainly **billing**: "Did a free trial and forgot to cancel… it charged me $100+ for the year" ([App Store via search](https://apps.apple.com/app/id1482780647)). Trustpilot users report charges after cancelling, a renewal that reset the annual plan, and no reply from support ([Trustpilot](https://au.trustpilot.com/review/imprintapp.com)). Users feel "pressured by upselling tactics and promotional emails" ([Headway blog review, a competitor](https://makeheadway.com/blog/imprint-app-review)). No account management or cross-device use, per one user ([JustUseApp](https://justuseapp.com/en/app/1482780647/lucid-visual-book-insights/reviews)).

**22. Headway - Daily Micro Learning (Headway Inc / GTHW App Limited, Ukraine-origin)**
- App Store US: **4.6 from 117K ratings, Editors' Choice**. 11 languages including **IT and ES**. Book summaries take under 15 minutes to **read or listen** to, alongside daily microlearning, self-growth challenges, spaced-repetition flashcards and widgets. Premium ranges from $12.99 to $89.99. — [App Store](https://apps.apple.com/us/app/headway-daily-micro-learning/id1457185832)
- Scale: the company claims over 150M users worldwide. The US generates over half of global revenue, and the company projects $1B annual revenue by 2029. — [Headway/Web Summit press PDF (via search snippet)](https://websummit.com/wp-media/2025/11/Headway_Inc_Emerges_as_One_of_the_Worlds_Fastest-Growing_EdTech_Companies.pdf.pdf). Estimated 2025 revenue is about $160M (Latka, third-party). — [Latka](https://getlatka.com/companies/headway.co)
- Valuation conflict: $1B according to [Latka](https://getlatka.com/companies/headway.co) and $2.3B according to [Sacra](https://sacra.com/c/headway/). Funding conflict: a Substack calls Headway "bootstrapped" with more than 4x Blinkist's revenue ([Behind the Feature](https://behindthefeature.substack.com/p/a-ukrainian-engineer-wrote-a-note)), while Headway announced backing from Bullhound Capital in July 2025 ([Business Wire](https://businesswire.com/news/home/20250711954301/en/Headway-Inc-Launches-New-Era-of-Lifelong-Learning-Backed-by-Bullhound-Capital)).
- Praise: "We especially love the audio-only feature" (Apple). "The cliff note versions of the books are very well done in most cases." A user with ADHD says audio summaries help absorb information "in a timely manner". — [App Store](https://apps.apple.com/us/app/headway-daily-micro-learning/id1457185832)
- Complaints: "The app is a still little clunky." After a book ends, the next one is "often times" unrelated. "a subscription that costs $15 per month" is "unfair", and the user wants a free tier. — [App Store](https://apps.apple.com/us/app/headway-daily-micro-learning/id1457185832)

**23. Blinkist (Blinks Labs GmbH; acquired by Go1 in 2023)**
- App Store US: **4.8 from 159K ratings, #89 Education**. EN, DE, PT and ES (no IT). More than 9,000 titles, about 15 minutes each in audio or text. Basic gives one free editor-picked summary a day. Premium costs about $12.99–$15.99/month or $79.99–$119.99/year. Pro ($139.99) adds "Blinkist AI" (summarizes articles, PDFs and videos). Claims over 42M users. — [App Store](https://apps.apple.com/us/app/blinkist-book-summaries-daily/id568839295)
- Raised $35M before the Go1 acquisition in 2023 (secondary source). — [Behind the Feature](https://behindthefeature.substack.com/p/a-ukrainian-engineer-wrote-a-note)
- Complaints: "Half of everything in the blink is empty text" (attributed to AI). A misleading countdown timer on the offer page. — [App Store](https://apps.apple.com/us/app/blinkist-book-summaries-daily/id568839295). Trustpilot reviewers say AI summaries feel "bot-like", repetitive and worse than the earlier human-written ones, report factual errors, and report being charged a full year after a trial. — [Trustpilot](https://www.trustpilot.com/review/blinkist.com?page=3). An app-review analysis is titled "Concept Appreciated, Depth Disappointing". — [Kimola](https://kimola.com/reports/unlock-insights-blinkist-app-feedback-analysis-report-app-store-us-148163). Blinkist itself acknowledges that some users wish summaries had "the same complexity and detail as the original texts". — [Blinkist magazine](https://www.blinkist.com/magazine/posts/blinkist-reviews)
- Praise: summaries of "around 20min, great before going to bed or when driving the car" (Trustpilot, via search snippet). — [Trustpilot](https://uk.trustpilot.com/review/www.blinkist.com)

**24. Nibble: Your Bite of Knowledge / "Daily Learning & Quiz" (Kremital Limited)**
- App Store US: **4.3 from 47K ratings**. 7 languages including **IT and ES**. "Expert-crafted" interactive lessons of about 10 minutes, with quizzes, covering art, math, logic, history, statistics, finance and philosophy. Positioned explicitly as a replacement for mindless scrolling. Subscriptions are $19.99/month and $12.99–$89.99/year, with a 7-day trial. — [App Store](https://apps.apple.com/us/app/-/id6444046612)
- Praise: "The UI is intuitive, clean, simple, and modern looking." "I have yet to find myself becoming bored and going back to Tiktok or Instagram." — [App Store](https://apps.apple.com/us/app/-/id6444046612)
- Complaints: a **hard paywall** ("There's no option to simply close it and proceed to use the app freely"; "you are not even able to try out the app without signing up for a subscription"). **Misleading ads** ("there are no lessons on biology, there are none on any field of science"). Thin catalog ("it desperately needs more content!"). Auto-advance annoys users. — [App Store](https://apps.apple.com/us/app/-/id6444046612)
- Deal-site distribution: a lifetime plan at $69 (reg. $599.99). 4.4 on the App Store and 4.3 on Google Play (Apr 2026). — [Entrepreneur](https://www.entrepreneur.com/living/for-busy-professionals-this-69-app-makes-learning-more/503928)

**25. Brilliant (adjacent reference for premium interactive design)**
- About 10M registered users (2025) and $90M+ in venture funding. Freemium. Premium about $24.99/month (2025 pricing per secondary sources). — [Wikipedia](https://en.wikipedia.org/wiki/Brilliant_(website)), [YesPress](https://yespress.io/brilliant-org)
- Revenue estimates conflict: about $14.3M ([YesPress](https://yespress.io/brilliant-org)) versus $5–10M ([Similarweb](https://www.similarweb.com/zh-tw/company/brilliant.org)). Neither is company-reported.

**26. Duolingo (habit reference only)**
- Ended 2025 with 52.7M DAU and 12.2M paying subscribers. — [Nasdaq](https://www.nasdaq.com/articles/3-key-takeaways-duolingos-2025)
- More than 10M users have a 365-day streak. — [PocketGamer.biz](https://www.pocketgamer.biz/more-than-10-million-duolingo-users-have-a-365-day-streak)
- Current User Retention Rate (share of current daily users who return the next day) reached a record 84% (2026). — [Pulse 2.0](https://pulse2.com/duolingo-daily-active-users-reach-58-7-million-as-retention-hits-record-84-and-social-accounts-top-1-billion-organic-impressions/)
- A June 2026 "Streak Revival" campaign let 15.4M learners revive their streaks. — [Duolingo Q2 2026 call](https://www.fool.com/earnings/call-transcripts/2026/08/12/duolingo-duol-q2-2026-earnings-call-transcript/)

**27. TikTok STEM feed (platform-level reference for "learning in a feed")**
- Launched in March 2023 for US users under 18. After 3 months, views on STEM hashtags were up more than 30% and 96% of viewers reported satisfaction (TikTok figures). — [Tubefilter, Jun 2023](https://www.tubefilter.com/2023/06/30/tiktok-stem-feed-science-kat-voltage-chem-teacher-phil/)
- Expanded to all ages in the US, UK and Ireland in Oct 2024. It had 200M views in 19 months, and one-third of teen users in those markets visit it weekly. — [Tubefilter, Oct 2024](https://www.tubefilter.com/2024/10/24/tiktok-stem-feed-adults-science-technology-engineering-math/)
- Nov 2025: more than 10M STEM videos published, and 1 in 3 US teens visit the STEM feed weekly. — [TikTok Newsroom](https://newsroom.tiktok.com/bringing-stemtok-to-life-on-national-stem-day?lang=en)

### Inferences
- The 2025 WikiTok moment (built in 2 hours, about 90% by AI, no backend) showed that **a raw Wikipedia feed has zero moat**. Within months the App Store filled with near-identical "TikTok for Wikipedia" apps, none of which shows meaningful traction (0–16 ratings). Raw content plus vertical scroll is a feature, not a product.
- The indie apps that iterate most (DeepSwipe, LearnFeed, Upscroll) all move in the same direction after launch: they add **sources and citations, quizzes, "go deeper" paths, XP/streaks and then a Pro tier**. This suggests the founders found that a pure passive feed does not retain or monetize.
- **Revyze** is the clearest case of a video knowledge feed reaching scale. Its founders' own lesson was that usage was **event-driven** (exams), not habitual. They responded with structured "capsules", coins and streaks, and later with AI generation and subscriptions. For a curiosity/news product, the equivalent risk is that it gets used only when the user is bored, with no reason to return daily.
- **Wiki Rabbit's "Why this?" and session-only personalization** are a useful middle ground between WikiTok's anti-algorithm stance and opaque TikTok-style recommendation.
- Only Scope (formerly Sift) mixes **news-type sources** (Guardian, AP, geopolitics) into a knowledge feed, and it is an aggregator, not an editor. I found no app in this set that combines curiosities with editor-approved explained news. This looks like an open position (inference, not proven absence).
- Multilingual coverage is thin in the indie tier. Of the apps checked, only Upscroll, Nibble, Headway and Revyze support Italian and Spanish. Blinkist has no Italian, Imprint is English-only, and DeepSwipe is EN/JA.

### Gaps
- No traffic or user figures for the WikiTok web app (the Business Insider essay and Ars Technica could not be fetched).
- Google Play download counts for Imprint, Headway and Nibble could not be retrieved (Play pages were truncated).
- Status of Reelly, Krum and I Learned This Today: 404 on the App Store on 1 Dec 2026 suggests removal, but this is not confirmed.
- Diven, MindBits and Rabbit Hole: no ratings, reviews or retention numbers found.
- No company-reported revenue for Imprint, Nibble or Brilliant. The Imprint Series A ($14.9M) comes from a secondary profile only.
- Ownership of Nibble (Kremital Limited) and any link to larger studios was not verified.

---

## 2. Cross-app patterns: what makes users stay, and what makes them churn?

### Takeaway
Users stay for **beautiful, low-effort, short formats** (animated visuals, audio, clean UI) that feel like a "better use of idle time", **reinforced by quizzes and streaks**. They complain most about **monetization friction** (hard paywalls, trials that silently convert, misleading ads), then **lack of depth or catalog**, then **AI filler and factual errors**, then **algorithm/navigation issues** (unrelated next item, can't go back). The "guilt vs. real learning" framing ("unrot your brain") drives downloads but not retention on its own.

### Cited Findings
**What users praise (stay drivers)**
- Visual design and animation are cited as the reason to stay: Imprint ("Beautifully animated visuals", Editors' Choice) ([App Store](https://apps.apple.com/us/app/imprint-learn-visually/id1482780647)); Nibble ("intuitive, clean, simple, and modern looking") ([App Store](https://apps.apple.com/us/app/-/id6444046612)); Wondering ("cute design") ([App Store](https://apps.apple.com/us/app/-/id6754904253)).
- Substitution for social media is felt as a benefit: "I have yet to find myself becoming bored and going back to Tiktok or Instagram" (Nibble) ([App Store](https://apps.apple.com/us/app/-/id6444046612)); "A better use of idle time… instead of watching junk" (DeepSwipe) ([App Store](https://apps.apple.com/app/id6761348532)); "instead of doom scrolling social media apps" (Curio) ([App Store](https://apps.apple.com/us/app/id6757250584)).
- Users with ADHD repeatedly praise the short visual and audio formats (Imprint, Headway). — [Imprint App Store](https://apps.apple.com/us/app/imprint-learn-visually/id1482780647), [Headway App Store](https://apps.apple.com/us/app/headway-daily-micro-learning/id1457185832)
- Quizzes are valued as reinforcement ("quizzes… help reinforce key points", Imprint), and users ask for periodic recap quizzes of what they watched (Revyze). — [Imprint](https://apps.apple.com/us/app/imprint-learn-visually/id1482780647), [Revyze](https://apps.apple.com/us/app/revyze-scroll-to-learn/id1614818005)
- Audio is praised ("We especially love the audio-only feature" for Headway), and Imprint users request it. — [Headway](https://apps.apple.com/us/app/headway-daily-micro-learning/id1457185832), [Imprint](https://apps.apple.com/us/app/imprint-learn-visually/id1482780647)
- Social and habit mechanics: Wondering added Friend Streaks ([App Store](https://apps.apple.com/us/app/-/id6754904253)). Duolingo shows the ceiling of streak mechanics: more than 10M users with a 365-day streak ([PocketGamer.biz](https://www.pocketgamer.biz/more-than-10-million-duolingo-users-have-a-365-day-streak)) and 84% next-day retention among current users ([Pulse 2.0](https://pulse2.com/duolingo-daily-active-users-reach-58-7-million-as-retention-hits-record-84-and-social-accounts-top-1-billion-organic-impressions/)).
- Trust signals are emphasized in newer apps' positioning: "Always cited" (LearnFeed), facts "checked against" universities and museums (Upscroll), sources on each story and "No AI-generated visuals" (DeepSwipe), Wikipedia "Good Articles" only (Wiki Rabbit). — [LearnFeed](https://apps.apple.com/us/app/learnfeed/id6759826284), [Upscroll](https://apps.apple.com/us/app/-/id6747803520), [DeepSwipe](https://apps.apple.com/app/id6761348532), [Wiki Rabbit](https://apps.apple.com/us/app/wiki-rabbit/id6758901002)
- "Go deeper" affordances keep appearing as a design answer to shallowness: DeepSwipe "Deep Dives" ([App Store](https://apps.apple.com/app/id6761348532)), ScrollEd's sideways "depth scrolling" ([TechRepublic](https://www.techrepublic.com/article/news-scrolled-ai-infinite-scroll-learning-tool/)), Diven's "related directions" ([Indie Hackers](https://www.indiehackers.com/product/diven)), Wiki Rabbit's trail ([App Store](https://apps.apple.com/us/app/wiki-rabbit/id6758901002)), LearnFeed's short/long bite toggle ([App Store](https://apps.apple.com/us/app/learnfeed/id6759826284)).

**What users criticize (churn drivers)**
- Billing and trial traps are the top complaint for every scaled app:
  - Imprint: charged $100+ after a forgotten trial; renewal charges after cancelling ([App Store](https://apps.apple.com/app/id1482780647), [Trustpilot](https://au.trustpilot.com/review/imprintapp.com)).
  - Blinkist: charged a full year after a trial; misleading countdown timer ([Trustpilot](https://www.trustpilot.com/review/blinkist.com?page=3), [App Store](https://apps.apple.com/us/app/blinkist-book-summaries-daily/id568839295)).
  - Nibble: the paywall can't be dismissed ([App Store](https://apps.apple.com/us/app/-/id6444046612)).
  - Headway: "$15 per month… unfair", user wants a free tier ([App Store](https://apps.apple.com/us/app/headway-daily-micro-learning/id1457185832)).
  - WikiTok clone: "no free version atm (only trial or paid)" ([App Store CA](https://apps.apple.com/ca/app/wikitok-scroll-read-learn/id6584225756)).
- Misleading acquisition ads create churn and 1-star reviews ("there are no lessons on biology", Nibble). — [App Store](https://apps.apple.com/us/app/-/id6444046612)
- Depth and catalog: Blinkist is criticized as "Concept Appreciated, Depth Disappointing" ([Kimola](https://kimola.com/reports/unlock-insights-blinkist-app-feedback-analysis-report-app-store-us-148163)). Nibble "desperately needs more content!" ([App Store](https://apps.apple.com/us/app/-/id6444046612)). Imprint users want more subjects ([App Store](https://apps.apple.com/us/app/imprint-learn-visually/id1482780647)).
- AI quality: Blinkist's AI-era summaries are described as "bot-like", repetitive and containing factual errors, and "Half of everything in the blink is empty text". — [Trustpilot](https://www.trustpilot.com/review/blinkist.com?page=3), [App Store](https://apps.apple.com/us/app/blinkist-book-summaries-daily/id568839295)
- Recommendation and navigation quality: Headway's next book is "often times" unrelated ([App Store](https://apps.apple.com/us/app/headway-daily-micro-learning/id1457185832)). In the WikiTok clone, scrolling up doesn't return to the previous article and "view more" opens a webpage ([App Store CA](https://apps.apple.com/ca/app/wikitok-scroll-read-learn/id6584225756)). Users of the WikiTok web app asked for an algorithm, and the press noted that a random feed lacks the tailoring that drives engagement ([Tubefilter](https://www.tubefilter.com/2025/02/11/wikitok-tiktok-wikipedia-scrolling-learning-project-isaac-gemal/), [PopSci](https://www.popsci.com/technology/wikitok-wikipedia-tiktok/)).
- Seasonality and lack of habit: Revyze US users did not open the app outside exam periods. — [TechCrunch](https://techcrunch.com/2024/10/07/revyze-a-tiktok-for-education-startup-draws-on-duolingo-to-add-a-bite-sized-learning-tool/)
- Indie-founder anecdotes (Indie Hackers): retention after the first session is "where most ed-tech tools stall", and launch spikes from a single distribution hit often churn before day 14 (anecdotal, not measured). — [Indie Hackers (Speakylex)](https://www.indiehackers.com/product/speakylex), [Indie Hackers post](https://www.indiehackers.com/post/258-users-in-2-daysnow-285-with-zero-ads-here-s-exactly-how-we-did-it-and-the-real-problem-we-re-solving-f02173ae1e)

### Inferences
- For a premium, editor-approved product, the biggest avoidable reputation risk is **not content but billing UX**. Every scaled competitor's 1-star reviews cluster around trials converting silently and paywalls that can't be dismissed. Transparent trials (reminder before charge, easy cancel) and a usable free tier would be a visible point of difference.
- **Human editorial approval directly answers the second-largest complaint cluster** (AI filler, factual errors), which is now attached to Blinkist's brand. Showing "verified by an editor" and sources on each card turns that into a feature, as LearnFeed, Upscroll and DeepSwipe do with citations.
- "Unrot your brain" and guilt framing are everywhere in the indie long tail and do not produce traction on their own. Retention seems to come from **habit mechanics plus perceived depth plus content quality**, not from the anti-doomscroll message.
- An "explained news" layer could give a natural daily reason to return (fresh content each day), which pure evergreen curiosity feeds and exam apps like Revyze lack. This is an inference.

### Gaps
- No published D1/D7/D30 retention figures from any knowledge-feed app (only Duolingo publishes comparable metrics).
- No large-scale review mining (for example, thousands of App Store reviews) was done. The quotes are representative samples from visible reviews.
- No Reddit threads from r/SideProject, r/nosurf or r/digitalminimalism with retention numbers were found (mirrors were blocked or returned no relevant posts).

---

## 3. Text cards vs. video: which format works better?

### Takeaway
There is **no head-to-head evidence** inside this category. But the apps that reached large paid scale are **text plus visual cards and/or audio** (Imprint, Headway, Blinkist, Nibble), while the main video case (Revyze) reached 1M users with **human creator video** and then added AI capsules and summaries. Research suggests short video raises **engagement and satisfaction but not retention**. Video is also costlier to produce well: even "simple" images are hard to source legally (DeepSwipe).

### Cited Findings
- Imprint, the highest-rated visual app (4.8 from 62K ratings, #7 Education), uses **animated infographics and click-through visual cards**, not video. Users request audio and video as additions. — [App Store](https://apps.apple.com/us/app/imprint-learn-visually/id1482780647)
- Headway (117K ratings) and Blinkist (159K ratings) are **text plus audio** with 15-minute units. Audio-only is highlighted by Apple. — [Headway](https://apps.apple.com/us/app/headway-daily-micro-learning/id1457185832), [Blinkist](https://apps.apple.com/us/app/blinkist-book-summaries-daily/id568839295)
- Nibble (47K ratings) uses interactive text-and-visual lessons of about 10 minutes with quizzes. — [App Store](https://apps.apple.com/us/app/-/id6444046612)
- Revyze is creator-made short video (2,000 creators, 40K videos, 150M views, 1M users). By 2026 it centers on **capsules** (video plus summary plus quiz) and AI generation from notes. — [TechCrunch](https://techcrunch.com/2024/10/07/revyze-a-tiktok-for-education-startup-draws-on-duolingo-to-add-a-bite-sized-learning-tool/), [App Store](https://apps.apple.com/us/app/revyze-scroll-to-learn/id1614818005)
- TikTok's STEM feed (video) reaches 1 in 3 US teens weekly, but that is platform scale. No learning outcomes are reported. — [TikTok Newsroom](https://newsroom.tiktok.com/bringing-stemtok-to-life-on-national-stem-day?lang=en)
- Indie video and hybrid attempts show no traction difference from text: DeepSwipe (narrated animated stories, 8 ratings), Sift/Scope (aggregated videos, 0 ratings), CogniScroll (cards plus video shorts, 2 upvotes), Studii (AI micro-lessons, 0–1 ratings). — [DeepSwipe](https://apps.apple.com/app/id6761348532), [Scope](https://apps.apple.com/us/app/-/id6760633857), [CogniScroll](https://www.producthunt.com/products/cogniscroll), [Studii](https://apps.apple.com/us/app/studii-doomscroll-learn/id6755154363)
- Production cost: "automating the retrieval of images that are highly relevant, engaging, and properly licensed is tough" (DeepSwipe maker). — [Product Hunt](https://www.producthunt.com/p/deepswipe/deepswipe-tiktok-for-learning)
- Research: a 2026 INTED study (68 university students) found short-form videos raised engagement and satisfaction, but **retention differences were not significant**. — [IATED Digital Library](https://library.iated.org/view/MCKEOWN2026DES)
- Research: a meta-analysis of 50 studies found the effectiveness of instructional video "inconsistent". Outside-class clips showed a slightly negative effect, while in-class clips showed a sizable positive one. — [Springer, Tech Know Learn](https://link.springer.com/content/pdf/10.1007/s10758-023-09669-3.pdf)
- Research: a 2025 arXiv study compared LLM-generated short-form "reels" with long-form video (62 students) on outcomes, engagement and trust. I did not retrieve its results. — [arXiv 2509.05962](https://arxiv.org/html/2509.05962v1)
- The "brainrot study" sub-genre (AI turns PDFs into TikTok-style videos over Minecraft or Subway Surfers footage) appeared in late 2024. TechCrunch called it "a strange iteration on a TikTok trend". — [TechCrunch, 20 Nov 2024](https://techcrunch.com/2024/11/20/pdf-to-brainrot-study-tools-are-a-strange-iteration-on-a-tiktok-trend), [Tubefilter](https://www.tubefilter.com/2024/11/21/brain-rot-memes-pdf-generation-gen-alpha-education/amp/), [Braintok App Store](https://apps.apple.com/us/app/-/id6739608515), [Brainrot Study App Store](https://apps.apple.com/md/app/brainrot-study/id6737690545)

### Inferences
- For an Instagram-style feed with an editor in the loop, **rich visual cards (image, headline, 2–4 swipeable text panels) with optional audio** match the format that has proven to monetize (Imprint and Headway style) and are far cheaper to verify and translate into IT/EN/ES than video. Short video could be added later as a premium layer.
- AI-generated video for factual content carries both the AI-accuracy risk (Blinkist backlash) and the licensing/visual-relevance problem (DeepSwipe). It is probably not the best place to start for a quality-positioned brand.

### Gaps
- No A/B or cohort data comparing text and video retention in a consumer knowledge feed.
- No data on how Imprint's own users split between visual cards and any future audio/video.

---

## 4. Which apps reached real scale, which stayed tiny, and why?

### Takeaway
Scale was reached by apps that **own a premium content catalog produced by teams** (Imprint's animators, Blinkist's and Headway's editors), **monetize with subscriptions supported by paid acquisition**, **localize** (Headway 11 languages, Nibble 7, Revyze 9) and earn **Apple/Google editorial features**. Revyze scaled through a **creator network and an exam-calendar hook** in one country. The 2025–2026 wave of "TikTok for Wikipedia" apps stayed tiny because of commodity content, extreme saturation, solo developers without distribution, and passive feeds with no habit loop.

### Cited Findings
**Reached scale**
- Headway: 150M users (company claim), about $160M estimated 2025 revenue, 117K App Store ratings, 11 languages, Editors' Choice. — [Web Summit PDF](https://websummit.com/wp-media/2025/11/Headway_Inc_Emerges_as_One_of_the_Worlds_Fastest-Growing_EdTech_Companies.pdf.pdf), [Latka](https://getlatka.com/companies/headway.co), [App Store](https://apps.apple.com/us/app/headway-daily-micro-learning/id1457185832)
- Blinkist: claims 42M+ users, 159K ratings, raised $35M and was acquired by Go1 (2023). — [App Store](https://apps.apple.com/us/app/blinkist-book-summaries-daily/id568839295), [Behind the Feature](https://behindthefeature.substack.com/p/a-ukrainian-engineer-wrote-a-note)
- Imprint: 62K ratings at 4.8, #7 in Education, Editors' Choice, Google Play Best App 2023, an estimated $250K/month and 350K installs/month. The founder has a mobile-games background (Pocket Gems, Episode). — [App Store](https://apps.apple.com/us/app/imprint-learn-visually/id1482780647), [ScreensDesign](https://screensdesign.com/discover/apps/imprint-learn-visually/), [Imprint About](https://imprintapp.com/about), [YesPress](https://yespress.io/imprint)
- Nibble: 47K ratings, 7 languages, distributed through deal sites (lifetime offers). — [App Store](https://apps.apple.com/us/app/-/id6444046612), [Entrepreneur](https://www.entrepreneur.com/living/for-busy-professionals-this-69-app-makes-learning-more/503928)
- Revyze: 1M users, No. 1 free on the App Store in France, a third of French ninth graders before the brevet, €7.5M raised. It failed to build a habit in the US. — [TechCrunch](https://techcrunch.com/2024/10/07/revyze-a-tiktok-for-education-startup-draws-on-duolingo-to-add-a-bite-sized-learning-tool/)
- Wondering (YC, AI courses) is mid-scale: 102 ratings, 12k+ learners (YC page). — [App Store](https://apps.apple.com/us/app/-/id6754904253), [YC](https://www.ycombinator.com/companies/wondering)
- Imprint and Headway also appear in paywall/design libraries used by growth teams, which is consistent with conversion-optimized subscription funnels. — [Adapty paywall library (Imprint)](https://adapty.io/paywall-library/imprint-learn-visually/), [ScreensDesign (Headway)](https://screensdesign.com/apps/headway-daily-micro-learning/)

**Stayed tiny (as of Dec 2026)**
- DeepSwipe has 8 ratings and 1 Product Hunt upvote. Curio has 2 ratings. Upscroll has 16. LearnFeed has 1. Wiki Rabbit, Studii and Scope have none. Knowville has 1 upvote, CogniScroll 2, Rabbit Hole 19. MindBits has 100+ Google Play downloads. Reelly, Krum and I Learned This Today return 404 on the App Store (possibly removed). — sources in section 1 ([DeepSwipe](https://apps.apple.com/app/id6761348532), [Curio](https://apps.apple.com/us/app/id6757250584), [Upscroll](https://apps.apple.com/us/app/-/id6747803520), [LearnFeed](https://apps.apple.com/us/app/learnfeed/id6759826284), [Wiki Rabbit](https://apps.apple.com/us/app/wiki-rabbit/id6758901002), [Studii](https://apps.apple.com/us/app/studii-doomscroll-learn/id6755154363), [Scope](https://apps.apple.com/us/app/-/id6760633857), [Knowville](https://www.producthunt.com/products/knowville-learn-daily), [CogniScroll](https://www.producthunt.com/products/cogniscroll), [Rabbit Hole](https://www.producthunt.com/products/rabbit-hole))
- The WikiTok web project went viral in the press but had no business model by design, and there is no evidence of sustained usage after Feb 2025. — [PopSci](https://www.popsci.com/technology/wikitok-wikipedia-tiktok/), [Tubefilter](https://www.tubefilter.com/2025/02/11/wikitok-tiktok-wikipedia-scrolling-learning-project-isaac-gemal/)
- The category is saturated, with more than 30 near-clones found (see section 1, item 19).

### Inferences
- **Why the scaled apps won:** (1) proprietary, professionally designed content that can't be cloned in an afternoon; (2) subscription funnels with trials and paid UA, at the cost of billing complaints; (3) localization; (4) a "course" or "book" unit with a clear end (a sense of completion), not an endless random stream; (5) app-store editorial features driven by design quality.
- **Why the indie feeds stayed tiny:** (1) Wikipedia-derived or generic AI content is free for anyone to copy (WikiTok was built in 2 hours); (2) dozens of clones dilute App Store search; (3) no distribution engine (Product Hunt launches drew 1–19 upvotes); (4) feeds without a daily reason to return; (5) solo developers whose updates stall (Studii's last visible update is Jan 2026; Curio only shipped bug fixes).
- **Implication for the user's app:** the defensible assets are the **editorial layer** (agent-generated, human-approved, cited), **timeliness** (explained news gives a daily reason to return), **trilingual quality** (an underserved IT/ES tier) and **premium design** (the Imprint lesson). A plain Wikipedia/AI facts feed alone would join the long tail.

### Gaps
- No verified download figures for the indie apps (estimates are gated on AppGoblin and AppTail).
- No verified data on paid-UA spend by Headway, Imprint or Nibble. The link between their growth and paid acquisition is an inference.

---

## 5. What do critics and the press say about "learning by scrolling"?

### Takeaway
Press coverage is warm toward the **idea** (WikiTok was framed as an anti-algorithm antidote) but skeptical about **learning outcomes**. Education researchers warn of an "illusion of learning": engagement without effortful retrieval does not build durable knowledge. The constructive critique is to add productive friction (retrieval, spaced review, application), not to compete with TikTok on stickiness.

### Cited Findings
- EdSurge Research (Mi Aniefuna, 8 Dec 2025): such feeds "risk producing the illusion of learning rather than the real thing". Users "have not built the durable mental models that let them explain, use, or remember the ideas later". "The goal is not to compete with short‑form platforms on sheer stickiness". "Learning takes more than clever hooks and sticky formats." "Education apps can be addictive, but I'm not sure we want them to be." The author recommends "productive friction": retrieval, problem-solving and revisiting ideas over time. — [EdSurge](https://www.edsurge.com/news/2025-12-08-is-it-possible-to-make-learning-as-addictive-as-tiktok)
- Blog summary of the same piece: she is "doubtful that scrolling 30-second lessons, each ending with an 'aha' moment and a new fact, will lead to real learning". — [Joanne Jacobs](https://www.joannejacobs.com/post/aha-moments-don-t-add-up-to-learning)
- eLearning Industry (Feb 2025) warns that apps can encourage "surface-level learning, short attention spans, and the illusion of mastery". — [eLearning Industry](https://elearningindustry.com/the-dark-side-of-elearning-apps-are-we-really-learning-or-just-memorizing)
- TechRepublic on ScrollEd (Sep 2026): making lessons easier to consume "does not guarantee better retention", and a feed could encourage skimming. — [TechRepublic](https://www.techrepublic.com/article/news-scrolled-ai-infinite-scroll-learning-tool/)
- Popular Science on WikiTok (Feb 2025): it "may not be the cure-all" for doomscrolling. — [PopSci](https://www.popsci.com/technology/wikitok-wikipedia-tiktok/)
- YPulse (28 Jan 2026) on TikTok's "disgustingly educated" trend (12M+ TikToks): experts say more scrolling isn't the fix. A clinical psychologist frames "brain rot" as a loss of depth, not of intelligence. Even educational clips favor quick hits over sustained focus, so the trend may not rebuild attention. — [YPulse](https://www.ypulse.com/newsfeed/2026/01/28/tiktoks-disgustingly-educated-trend-promises-to-cure-gen-zs-brain-rot-but-theres-a-catch/)
- TechCrunch (Nov 2024) on PDF-to-brainrot tools questioned whether teachers really play Subway Surfers videos in class. — [TechCrunch](https://techcrunch.com/2024/11/20/pdf-to-brainrot-study-tools-are-a-strange-iteration-on-a-tiktok-trend)
- Empirical: short-form video raised engagement but not retention (INTED 2026, n=68) ([IATED](https://library.iated.org/view/MCKEOWN2026DES)). Instructional video effects are inconsistent (meta-analysis of 50 studies) ([Springer](https://link.springer.com/content/pdf/10.1007/s10758-023-09669-3.pdf)).
- Edutopia (Jul 2026) published a checklist for spotting app design features that pull attention away from learning. — [Edutopia](https://www.edutopia.org/article/evaluating-educational-apps-distractions-checklist)
- Positive framing, from TikTok's own figures: the STEM feed lifted STEM hashtag views by more than 30%, with 96% satisfaction. — [Tubefilter](https://www.tubefilter.com/2023/06/30/tiktok-stem-feed-science-kat-voltage-chem-teacher-phil/)
- Doomscrolling context: TechCrunch's 2026 list of "apps to distract you from doomscrolling" (Elevate, Drops, Seterra, NYT Games, Finch, etc.) includes **no** knowledge-feed app. It cites a survey that 64% of Americans doomscroll. — [TechCrunch, updated Nov 2026](https://techcrunch.com/2026/03/18/apps-to-distract-you-from-the-endless-cycle-of-doomscrolling/)
- Founder self-awareness: "Our goal is that you should spend as little time as possible in the app to learn as much as possible" (Revyze, 2022). — [TechCrunch 2022 (via search snippet)](https://techcrunch.com/2022/10/17/revyze/)

### Inferences
- Positioning a curiosity feed as "learning" invites the "illusion of learning" critique. Positioning it as **informed curiosity / understanding the news** with honest claims, plus light retrieval (a 3-question recap of what you read today, spaced resurfacing of saved cards), is both more defensible and consistent with the research.
- The absence of any knowledge-feed app from mainstream "alternatives to doomscrolling" lists (TechCrunch 2026) suggests the press does not yet see a category leader. That is an opening, but also a sign that the press is not impressed by the current offerings.

### Gaps
- No peer-reviewed study specific to text-card "fact feeds" (as opposed to video) was found.
- The results of the arXiv "Reel Deal" study on LLM-generated educational reels were not retrieved.
- No major press feature (Wired, The Verge, Fast Company) evaluating the 2025–2026 indie knowledge-feed apps was found. Coverage beyond WikiTok is mostly Product Hunt or app-store marketing.
