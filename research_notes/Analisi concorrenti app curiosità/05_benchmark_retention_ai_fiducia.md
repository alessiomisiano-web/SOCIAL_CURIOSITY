# Cross-cutting benchmarks for a curiosity + explained-news app: retention, monetization, growth, AI trust, EU rules (as of Dec 2026)

Scope: evidence for an Instagram-style feed of verified curiosities and short explained news, written by AI agents and approved by a human editor, in IT/EN/ES, built by a solo founder. Numbers are reported only as found, with source and date. Many retention figures come from vendor blogs that copy one another, and their methods differ, so treat them as ranges, not targets.

---

## Q1. What retention and conversion numbers should a new curiosity/news app expect, and what is a realistic "success" threshold after a beta?

### Takeaway
News apps have the best D30 retention of any category (about 10–15% on iOS). Education apps have one of the worst (about 2–3%). A "curiosity + news" hybrid should be measured against the news curve, not the education one. For money, the 2025 medians are about 6.5% download-to-trial (Education), about 2–3% download-to-paid by D35, and about $0.30 revenue per install by D14 (Education). Only 17% of new subscription apps reach $1K a month in revenue within two years.

### Cited Findings
**Retention by category (D1 / D7 / D30)**
- D30 retention, iOS vs Android: News 15.3% / 9.9%; Education 2.7% / 2.2%; Entertainment 3.6% / 2.8%; Social media 3.0% / 1.6%; Health & Fitness 3.9% / 3.4%; Finance 6.6% / 3.1%. Credited to "AppsFlyer data via Business of Apps, 2026" (Braze article dated 24 Jul 2026) — [Braze](https://www.braze.com/resources/articles/mobile-app-retention)
- Approximate category curves compiled by Phiture (updated Mar 2026; sources Statista H1 2024, AppsFlyer, Adjust, Business of Apps 2026, Sendbird): News ~27% D1 / ~15% D7 / ~11–13% D30; Education ~14–15% / ~6% / ~2–3%; Health & Fitness ~20% / ~8% / ~3–4%; Social ~25–29% / ~9–10% / ~4–5%. Cross-industry averages are ~25–26% D1, ~11–13% D7, ~5–7% D30 — [Phiture](https://phiture.com/mobilegrowthstack/managing-retention-rate-benchmarks-and-expectations/)
- What counts as "good," from the same Phiture piece citing Lenny Rachitsky and Casey Winters: 6-month retention for consumer social is 25% good / 45% great, and for consumer SaaS 40% / 70%. DAU/MAU of about 20% is good and above 25% is excellent. A flattening retention curve is the main sign of product-market fit — [Phiture](https://phiture.com/mobilegrowthstack/managing-retention-rate-benchmarks-and-expectations/)
- All-app averages from AppsFlyer (Q3 2024 data): D1 23.9% iOS / 20.3% Android; D30 3.7% iOS / 2.1% Android. iOS retention was 46% higher than Android in 2024 — [AppsFlyer 2025 retention report](https://appsflyer.com/?p=453529) (as quoted by search summaries and [Getstream](https://getstream.io/blog/user-retention/))
- Conflicting Education data: a OneSignal dataset quoted by Getstream gives Education 27.5% D1 / 17.76% D7 / 8.02% D30, far above the AppsFlyer/BoA figures of about 2–3% D30 — [Getstream](https://getstream.io/blog/user-retention/); contradicted by [Braze/AppsFlyer](https://www.braze.com/resources/articles/mobile-app-retention)
- Pushwoosh averages: D7 6.89% iOS / 5.15% Android; D30 3.10% iOS / 2.82% Android (search summary) — [Pushwoosh](https://pushwoosh.com/blog/increase-user-retention-rate)
- Duolingo found that CURR (current user retention rate, the day-to-day retention of active users) had about 5x the impact on DAU of the next-best metric. A 21% rise in CURR over four years cut daily churn of its best users by more than 40% — [Lenny's Newsletter (Jorge Mazal)](https://www.lennysnewsletter.com/p/how-duolingo-reignited-user-growth)

**Subscription conversion (RevenueCat State of Subscription Apps 2026, 2025 data, 115,000+ apps, $16B+ revenue)**
- Education download-to-trial median (D30) is 6.5%, behind Business at 9.1% and Health & Fitness at 6.9%. 78.5% of Education trial starts happen on Day 0, the lowest share of any category. Only 28.5% of Education paid conversions happen on Day 0, also the lowest — [RevenueCat SOSA 2026 – Education](https://www.revenuecat.com/state-of-subscription-apps-2026-education)
- Education D35 download-to-paid on iOS is 3.1% at the median, and 12–14% at the top end — [RevenueCat SOSA 2026 – Education](https://www.revenuecat.com/state-of-subscription-apps-2026-education)
- Overall D35 download-to-paid is 2.0% at the median. By access model: hard paywall 10.7% vs freemium 2.1% (D35), and D14 RPI $2.32 vs $0.27 — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps-2026-education)
- Overall median trial-to-paid by trial length: ≤4 days 25.5%, 5–9 days 37.4%, 17–32 days 42.5%. Day-0 cancellations: 55.4% of 3-day trials vs 31.1% of 30-day trials. Half (50.6%) of Education trials are 5–9 days long — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps-2026-education)
- Trial-to-paid by region: North America 34.2%, Western Europe 29.7% — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps-2026-education)
- SOSA 2025 (2024 data): p90 apps reached a 20.3% trial start rate vs 6.2% for the median. 82% of trial starts happened on install day — [RevenueCat SOSA 2025](https://revenuecat.com/state-of-subscription-apps-2025) (via search summary)
- Revenue: Education median D14 RPI is $0.30, and Year-1 realized LTV per payer is $22.82. Overall, D14 RPI is $0.23 and D60 RPI $0.34; Year-1 RLTV is $23, with $44+ top quartile — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps-2026-education)
- Milestones: 17.3% of new apps reach $1K monthly revenue and 4.6% reach $10K within two years. The median time to $1K is 58 days and to $10K is 109 days — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps-2026-education)

### Inferences
- Proposed beta thresholds (my synthesis, not a published standard): D1 ≥ 25–30%, D7 ≥ 12–15%, D30 ≥ 8–10% would put the app near the News median. D30 above about 12% on iOS would be strong. A D30 near 2–3% would mean the app behaves like a typical education app and is not forming a habit. The decisive signal is a flattening curve from D30 to D60, not any single number.
- Monetization sanity check: at Education medians, 10,000 installs produce roughly $3,000 of revenue by D14 ($0.30 RPI) and about 300 paying users (3.1% D35 iOS). Reaching $1K a month in revenue probably needs tens of thousands of installs, unless conversion is top-decile.
- iOS-first is justified: iOS retention is about 46% higher, and the News D30 figure is 15.3% on iOS vs 9.9% on Android.

### Gaps
- I could not reach the primary 2025 or 2026 Adjust or AppsFlyer category tables. The category figures come from secondary compilations (Braze, Phiture, Getstream) and disagree, especially for Education D30 (about 2% vs about 8%).
- I found no benchmark specific to "curiosity/trivia feed" apps. They have no App Store category of their own; they fall under Education, Entertainment, or News.
- I found no country-level (IT/ES) retention or conversion medians.

---

## Q2. Monetization: prices, plan mix, paywall placement, ads, hybrid models

### Takeaway
Education has the highest median prices of any category ($9.99 a month, $44.99 a year). Hard paywalls convert about 5x better than freemium, with the same Year-1 retention. Annual plans keep about 28% of subscribers through Year 1 and monthly plans about 8%. Ads earn little for a small European text app: banner eCPMs are under $1.50 even in Tier-1 countries. Few apps (about 10%) run a true hybrid model.

### Cited Findings
- Education median prices are $44.99 a year (the highest category) and $9.99 a month (tied for highest). Overall medians are $5.99 weekly, $10 monthly, and $34.80 yearly (up from $31.60). Across all apps, 42% of subscriptions sold are monthly and 34% yearly — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps-2026-education)
- Year-1 retention (overall, 2024 cohort): annual 28% (down from 31%), monthly 8% (down from 10%), weekly about 1.2%. Freemium vs hard paywall Year-1 yearly retention is 28% vs 27%, so a hard paywall does not hurt retention. About 30% of Education annual-plan cancellations happen in Month 1 — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps-2026-education)
- Price tier vs annual Year-1 retention: low-priced 36%, mid 26%, high-priced 23%. Refunds run 3–4% in most categories; hard paywall 2.5% vs freemium 2.9% — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps-2026-education)
- Intro offers bring in about 30% of new payers at the median, with a median discount of -50.1%. Reactivation within 1 year: monthly 20%, annual 5% — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps-2026-education)
- AI apps (27.1% of all apps) have higher trial starts (8.5% vs 5.6%) but worse annual 12-month retention (21.1% vs 30.7%) and monthly retention (6.1% vs 9.5%) — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps-2026-education)
- Paywall format: 72% of Education paywalls are scrolling paywalls. Overall, 41–60% of paywalls show two plans — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps-2026-education)
- Hybrid models: about 10% of apps run true hybrid monetization. Web purchases are 3.2% of revenue — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps-2026-education)
- Paywall placement (Adapty data, 16,000+ apps, via Airbridge): install-to-paid is 1.78% for an onboarding paywall with a trial vs 0.76% for an in-app gate with no trial — [Airbridge](https://www.airbridge.io/en/blog/paywall-conversion-structural-decisions) (via search summary)
- Paywall redesign case studies (RevenueCat, apps unnamed): +20% paywall conversion (2.7%→3.24%), +17% ARPU, +31% install-to-trial and +64% revenue, +72% install-to-trial. The same article says Apple began rejecting apps with a free-trial toggle on the paywall from February 2026 — [RevenueCat blog](https://www.revenuecat.com/blog/growth/paywall-redesigns-case-studies/)
- Ad eCPMs (Playwire, Sep 2025): Tier-1 banner $0.50–1.50, interstitial $5–8, rewarded $15–30. Global averages are banner $0.20–0.80, interstitial $2.50–5, rewarded $8–18 — [Playwire](https://www.playwire.com/blog/admob-ecpm-benchmarks-what-publishers-should-expect). Games data for Europe+North America (H1 2025): rewarded $12.24, interstitial $10.27 — [TopOn report](https://mores.toponad.com/reports/TopOn%20Global%20Mobile%20Games%20Monetization%20Report%20_%202025%20H1.pdf)
- Ads drive people away: nearly 30% of consumers delete an app because of excessive ads and notifications (CleverTap survey, 2,000+ users, updated Jan 2025) — [CleverTap](https://clevertap.com/blog/uninstall-apps/)
- Paying for news is rare: 17% pay for online news across a 20-country basket (DNR 2026), down from 18% in 2025. Germany is 13% and the UK 10% (2025) — [Reuters DNR 2026](https://reutersinstitute.politics.ox.ac.uk/digital-news-report/2026/dnr-executive-summary); [DNR 2025](https://reutersinstitute.politics.ox.ac.uk/digital-news-report/2025/dnr-executive-summary)
- Direct competitor pricing: Doomlearning ("Learn while you scroll") charges $2.99 a month or $14.99 a year — [App Store listing via search](https://apps.apple.com/us/app/doomlearning/id6757226003)

### Inferences
- A premium positioning supports Education-level prices ($40–50 a year). Low-priced competitors at about $15 a year exist, though, and low-priced annual plans retain better (36% vs 23% for high-priced).
- Banner and native ads on a calm, premium feed would likely earn little: at about $1 eCPM, 1,000 DAU seeing 10 ads a day would earn on the order of $10 a day. Ads would also undercut the "healthy scrolling" brand. Rewarded or optional formats, or a subscription, fit better. This is an illustrative calculation, not a sourced figure.
- Show the paywall during onboarding, after the value demo, with a 5–9 day trial. The data favours this placement over a hard gate on day 1 for a content app whose value depends on habit. A soft or freemium approach converts later; for Education, only 28.5% of paid conversions happen on Day 0.

### Gaps
- I found no source with data on lifetime (one-time) purchase uptake in subscription apps.
- I found no Italy- or Spain-specific eCPM for non-game content apps. AdMob's opt-in "Trends and benchmarks" report is the suggested source.
- I could not retrieve Education-specific plan mix (annual vs monthly), Education refund rate, or Education Year-1 retention.

---

## Q3. Which growth and habit tactics are proven for this kind of app with zero marketing budget, and what is the backlash evidence?

### Takeaway
The strongest public evidence is Duolingo's: streaks, streak freezes, leaderboards, and a carefully protected notification channel. Its referral program did little. A share artifact built for social (Wordle's emoji grid) is the clearest zero-budget viral case. Widgets help according to qualitative reports only. ASO matters because most App Store downloads come from search. The backlash risks are real: most news users refuse alerts, users disable push at low frequency, and broken streaks drive churn.

### Cited Findings
**Streaks, leaderboards, referral (Duolingo)**
- Learners who reach a 7-day streak are 2.4x more likely to come back the next day than learners without a streak (search summary of Duolingo blog) — [Duolingo blog](https://blog.duolingo.com/how-duolingo-streak-builds-habit)
- 7-day-streak learners are 3.6x more likely to complete their course. The streak milestone animation raised the chance a new learner was still active 7 days later by +1.7%. Allowing two Streak Freezes raised daily active learners by +0.38%. More than 6 million people held 7+ day streaks (date of post not captured) — [Duolingo blog](https://blog.duolingo.com/how-duolingo-streak-builds-habit)
- DAU grew 4.5x over four years. Leaderboards raised learning time by 17% and tripled highly engaged learners. The share of DAU with a 7+ day streak rose almost 3x, to more than half of DAU. **The referral program raised new users by only 3%** — [Lenny's Newsletter](https://www.lennysnewsletter.com/p/how-duolingo-reignited-user-growth)
- Notifications: Duolingo's principle is "protect the channel." Bandit-algorithm tests produced "dozens of small- and medium-size wins," and sending more notifications required strong justification and CEO approval — [Lenny's Newsletter](https://www.lennysnewsletter.com/p/how-duolingo-reignited-user-growth); [search summary](https://www.lennysnewsletter.com/i/104096876/push-notifications-vector)
- Busuu saw a 15% increase in total sessions in the month after adding a streak (Sensor Tower), and Sensor Tower notes that how well streaks generalize is still unknown — [Sensor Tower](https://sensortower.com/blog/duolingo-streak-feature-app-engagement-growth)

**Widgets**
- Duolingo reports that widget users had "far better retention," even after controlling for the fact that committed learners are more likely to add the widget. Half of widget users had streaks of 6+ months. Learners said the widget was "just as effective as … push notifications." Duolingo published no effect size — [Duolingo blog – widget](https://blog.duolingo.com/widget-feature)

**Push notifications**
- 79% of people across markets either never received news alerts or have disabled them (DNR 2025) — [Reuters DNR 2025](https://reutersinstitute.politics.ox.ac.uk/digital-news-report/2025/dnr-executive-summary)
- News apps' opt-in rate is below the all-industry average on both platforms, though nearly half of iOS users accept (Pushwoosh 2025, search summary) — [Pushwoosh](https://www.pushwoosh.com/blog/push-notification-benchmarks/)
- Android opt-in fell from 85% to 67% in one year after Android 13 introduced a permission prompt (Batch) — [Batch](https://batch.com/blog/case-studies/benchmark-notifications-push-crm-mobile). Android and iOS opt-in are now at "near parity." Onboarding campaigns lifted opt-in up to 40% above the category average. Airship's dataset covers 681B pushes to 3B+ users — [Airship 2026 benchmarks](https://www.airship.com/blog/your-guide-to-airships-mobile-app-push-notification-benchmarks-for-2026/)
- Fatigue: 43% of users say 2–5 pushes a week would make them disable push, and 13% would disable after even one a week (helplama survey, Apr 2025, unverified methods) — [search summary](https://helplama.com/?p=9035). Among UK 16–24s, 28% turn off push every time they install an app — [Research Live](https://www.research-live.com/article/news/two-thirds-of-young-uk-app-users-turned-off-by-ads/id/4012016)

**Shareable artifacts (viral loop)**
- Wordle had 90 players on 1 Nov 2021. The emoji-grid share feature arrived in mid-December 2021. Wordle had 300,000+ players on 2 Jan 2022 and 2M+ a week later. 1.2M results were shared on Twitter between 1 and 13 Jan 2022 — [Wikipedia (secondary)](https://wikipedia.com/wiki/Wordle); [NPR](https://www.npr.org/2022/01/14/1072980440/a-simple-word-game-is-the-newest-social-media-phenomenon); [Sprout Social](https://sproutsocial.com/insights/?p=157355)
- Instagram reaches 42% of 18–24s for news, the largest social platform for news in that age group (DNR 2026). 46% get news from creators of any kind — [Reuters DNR 2026](https://reutersinstitute.politics.ox.ac.uk/digital-news-report/2026/dnr-executive-summary)

**ASO**
- About 65% of App Store downloads came from search (Sensor Tower, 2017–18 data; non-game apps 69%). The 2020 figure was 59%. The Asodesk 2022 average was 64.7% across 7 countries. These numbers are dated — [Sensor Tower](https://sensortower.com/blog/app-store-download-sources); [Asodesk](https://medium.com/blog-asodesk-com/aso-index-2022-64-7-of-app-downloads-in-the-app-store-come-from-search-c60bca2c88aa)

**Quizzes and spaced retrieval (learning science)**
- Testing effect: Rowland (2014) meta-analysis g = 0.50. Adesope et al. (2017), 217 studies, reported g ≈ 0.70 (secondary report). The effect is stronger when the gap between study and test exceeds 1 day. Spaced vs massed retrieval: g = 0.74 — [Learning Scientists](https://www.learningscientists.org/blog/2017/2/9-1); [Springer meta-analysis](https://link.springer.com/10.1007/s10648-021-09595-9); [WSU PDF](https://education.wsu.edu/documents/2018/01/rethinking-use-tests.pdf/)

**Backlash: streaks**
- Silverman & Barasch (2023, *Journal of Consumer Research*): streaks motivate, but broken streaks demotivate, and users who break streaks are more likely to leave the platform — [Psychology Today](https://www.psychologytoday.com/us/blog/ulterior-motives/202306/how-broken-streaks-sap-motivation); [The Decision Lab](https://thedecisionlab.com/insights/consumer-insights/streak-creep-the-perils-of-too-much-gamification)
- Duolingo itself acknowledges that "the fear of losing a streak could prevent learners from even attempting one." It frames Streak Freeze as built-in slack — [Duolingo blog](https://blog.duolingo.com/how-duolingo-streak-builds-habit)

**Cautionary case**
- Artifact, the AI news app from the Instagram co-founders, shut down in Jan 2024 because "the market opportunity isn't big enough to warrant continued investment." It had about 12,000 new installs in Oct 2023 — [TechCrunch](https://techcrunch.com/2024/01/12/instagram-co-founders-news-aggregation-startup-artifact-to-shut-down); [search summary](https://www.engadget.com/instagrams-founders-are-shutting-down-artifact-their-year-old-news-app-233431390.html)

### Inferences
- Zero-budget stack, by order of evidence: (1) ASO in three languages, which gives three keyword surfaces; (2) a shareable 9:16 "curiosity card" for Instagram Stories and TikTok with a subtle branded deep link, the Wordle-style loop; (3) one daily, opt-in "fact of the day" push with the permission request placed after a value moment; (4) a home-screen widget showing today's curiosity; (5) a forgiving streak with freezes, or a weekly rather than daily goal; (6) a short 1–3 question quiz on yesterday's items, which also gives spaced retrieval. Referral programs are low priority.
- Push limit: keep it to about 1 a day at most. 79% of news users refuse alerts, and a meaningful share disable push at 2–5 a week.
- A Duolingo-style streak needs a forgiving design (freeze, repair, weekly goals) to fit the "healthy scrolling" brand. A broken streak raises churn risk.

### Gaps
- I found no controlled study isolating the effect of widgets on DAU or retention.
- I found no published data on share-card conversion rates (shares → installs) for content apps.
- ASO search-share data dates from 2017–2022, and I found no 2025–26 primary update.

---

## Q4. How do users feel about AI-written informational content, and which safeguards increase trust?

### Takeaway
Comfort with AI-made news is low and has not moved: 12% are comfortable with fully AI-made news, about 19–21% with a "human in the loop," and 62% with fully human news. Labels are expected, but they can lower trust in the outlet by about half a point on an 11-point scale. Showing the sources used largely removes that penalty. Accuracy risk is real: 45% of AI-assistant news answers had a significant issue. A visible human editor, cited sources, and AI used for translation or summaries are the safeguards most supported by evidence.

### Cited Findings
- Reuters Institute *Generative AI and News Report 2025* (6 countries: AR, DK, FR, JP, UK, US): 12% are comfortable with news made entirely by AI, 21% with AI plus a human in the loop, 43% with human-led news with some AI help, and 62% with entirely human news — [Nieman Lab](https://www.niemanlab.org/2025/10/people-are-using-chatgpt-twice-as-much-as-they-were-last-year-theyre-still-just-as-skeptical-of-ai-in-news/)
- Same report: acceptable AI uses are spelling and grammar (55%), translation (53%), a realistic image where no photo exists (26%), and an artificial presenter or author (19%). Only 27% of Americans believe journalists "always or often" check AI outputs. Net expectation that AI makes news less trustworthy: -19 — [Nieman Lab](https://www.niemanlab.org/2025/10/people-are-using-chatgpt-twice-as-much-as-they-were-last-year-theyre-still-just-as-skeptical-of-ai-in-news/)
- Same report: 19% see AI labelling daily, and 60% say they don't see audience-facing AI features — [journalism.co.uk](https://www.journalism.co.uk/what-the-public-wants-seven-opportunities-for-newsrooms-in-the-age-of-generative-ai/)
- *Generative AI and News Report 2026* (9 countries, published Nov 2026): 12% are comfortable with news made entirely by AI and 19% with some human oversight. 24% saw an AI-content label in the past week. AI use for news is 9% (up from 6% in 2025 and 3% in 2024). 38% used AI to get information last week (up from 24% and 11%). People are even less comfortable with AI for commentary or opinion — [Nieman Lab](https://www.niemanlab.org/2026/11/ai-is-becoming-an-information-gateway-audiences-still-dont-want-it-making-their-news/)
- DNR 2026 (48 markets, n = 97,520): trust in news is 37%, the lowest since 2015. Trust in AI chatbot answers is 20%. 42% of chatbot news users always or often click through to sources (vs 36% for social and 44% for search). Weekly chatbot news use is 10% (16% of under-35s) — [Reuters DNR 2026](https://reutersinstitute.politics.ox.ac.uk/digital-news-report/2026/dnr-executive-summary)
- DNR 2025: net expectations of AI's effect on news are cheaper (+29), more up-to-date (+16), easier to understand (+7), less transparent (-8), less accurate (-8), and less trustworthy (-18). Interest in AI features: article summaries 27%, translations 24%, better recommendations 21%, news chatbots 18%. When checking whether something is true, people go first to trusted news brands (38%), official sources (35%), and fact-checkers (25%) — [Reuters DNR 2025](https://reutersinstitute.politics.ox.ac.uk/digital-news-report/2025/dnr-executive-summary)
- Pew (n = 5,153 US adults, Aug 2025): 65% at least sometimes see AI summaries in search. Of those, 53% have at least some trust in them, but only 6% trust them a lot. 75% never get news from AI chatbots — [Pew](https://www.pewresearch.org/short-reads/2025/10/01/americans-have-mixed-feelings-about-ai-summaries-in-search-results/)
- Toff & Simon experiment: an "AI-generated" label lowered trust in the outlet by about 0.5 points on an 11-point scale. **The penalty largely disappeared when the article listed the sources used.** More than 80% said outlets should disclose AI use — [Nieman Lab](https://www.niemanlab.org/2023/12/most-readers-want-publishers-to-label-ai-generated-articles-but-trust-outlets-less-when-they-do/); [Oxford ORA](https://ora.ox.ac.uk/objects/uuid:65830edf-2b12-41f6-98e3-5855de38dfdd)
- The wider literature is mixed. A NN/g-summarised review (Licenji & Hoxha) found 47 studies, of which only 10 isolate the effect of disclosure, with no consistent credibility penalty. A small 2026 study (n = 40) found that detailed disclosures lowered trust while one-line disclosures did not — [NN/g](https://www.nngroup.com/articles/disclose-ai-paced/); [arXiv 2601.09620](https://arxiv.org/html/2601.09620v1)
- Accuracy risk: the EBU/BBC study (Oct 2025; 22 public broadcasters, 18 countries, 14 languages, 3,000+ answers) found 45% of AI-assistant news answers had at least one significant issue. 31% had serious sourcing problems and 20% had major accuracy issues, including hallucinations. Gemini had issues in 76% of answers — [EBU](https://www.ebu.ch/news/2025/10/ai-s-systemic-distortion-of-news-is-consistent-across-languages-and-territories-international-study-by-public-service-broadcaste)
- EBU News Report 2025: newsrooms consider a "human in the loop" necessary, "perhaps even an asset" — [EBU / search summary](https://ebu.ch/guides/open/report/news-report-2025-leading-newsrooms-in-the-age-of-generative-ai)

### Inferences
- "Written by AI, approved by a human editor" still falls in the low-comfort "human in the loop" bucket (about 19–21%), not the "human-led" bucket (43%). Positioning should stress that a human editor selects, verifies, and is accountable, with AI used for drafting and translation (53% find translation acceptable).
- Safeguards in rough order of evidence: (1) a visible source list or link on every card, which offsets the label penalty and matches the 42% who click through; (2) a named, accountable editor, which also satisfies the AI Act exemption (Q5); (3) a short, one-line AI disclosure in an "About / How we work" page rather than heavy per-card labels; (4) a visible corrections log; (5) avoiding AI for opinion or commentary.
- The 45% error rate in AI-assistant news answers argues for a strict fact-check step, especially for "news explained" items, which carry more risk than evergreen curiosities.

### Gaps
- I found no study testing a "verified by a human editor" badge specifically against "AI-generated" or no label.
- The 2026 Generative AI and News Report sample size and country list were not in the coverage I read.
- I found no IT- or ES-specific comfort figures for AI-made news.

---

## Q5. Which EU legal transparency obligations apply to AI-generated informational content in 2026?

### Takeaway
AI Act Article 50(4) has applied since **2 August 2026**. A deployer publishing AI-generated text "to inform the public on matters of public interest" must disclose it as AI-generated, **unless** the text has undergone human review or editorial control **and** a natural or legal person holds editorial responsibility. The Commission's July 2026 guidelines require substantive review (fact-checking at minimum); AI-on-AI review and cursory sign-off do not count. The text exemption does not cover deepfake-type images. For a publisher-only app with no user uploads, most DSA platform duties don't apply, and micro or small enterprises are exempt from the online-platform section anyway.

### Cited Findings
- Art. 50(4) text: deployers of an AI system generating or manipulating text "published with the purpose of informing the public on matters of public interest shall disclose that the text has been artificially generated or manipulated." The duty does not apply "where the AI-generated content has undergone a process of human review or editorial control and where a natural or legal person holds editorial responsibility for the publication." Deepfake image, audio, or video must be disclosed, with a lighter regime for evidently artistic or satirical works — [AI Act Service Desk – Art. 50](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50)
- Art. 50(5): information must be given "in a clear and distinguishable manner at the latest at the time of the first interaction or exposure" and must meet accessibility requirements — [AI Act Service Desk](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50)
- Dates (Commission FAQ): Article 50 applies from 2 August 2026. Systems placed on the market before that date have until **2 December 2026**, but only for the Art. 50(2) machine-readable marking duty, which falls on providers. Content generated before 2 Aug 2026 need not be labelled retroactively, though the Commission encourages it — [Commission FAQ](https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act). An Italian commentary says pre-Aug-2026 texts published after that date must be labelled — [ItaliaOggi (search summary)](https://www.italiaoggi.it/diritto-e-fisco/giustizia/intelligenza-artificiale-la-stretta-solo-per-il-futuro-u213k8qa)
- Exemption criteria (Commission FAQ): human review means "substantive examination by knowledgeable people." Editorial control means an entity able to approve, alter, or reject content on substantive grounds such as fact-checking. "Superficial, solely formal, or procedural checks" such as spell-checking do not qualify. Editorial responsibility means a person holds ultimate legal responsibility for publication. "Public interest" examples include politics, public health, and environmental protection — [Commission FAQ](https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act)
- Guidelines of 20 July 2026 (non-binding): text "reviewed and edited by another AI system" does not qualify. Substantive AI changes after editorial sign-off void the exception for that content. The guidelines recommend publicly identifying the responsible person or function and how to contact them. The two conditions are cumulative — [ComplexDiscovery](https://complexdiscovery.com/an-ai-agent-can-write-the-story-but-eu-law-asks-whether-a-human-reviewed-it/); [DLA Piper](https://www.dlapiper.com/en-be/insights/publications/2026/08/the-eus-new-guidelines-on-ai-transparency)
- Code of Practice on Transparency of AI-Generated Content (published 10 June 2026, voluntary): the Commission and the AI Board judged it adequate for Art. 50(2), (4) and (5). Non-media signatories commit to written policies naming the responsible person. It "does not entail having to document individual instances of human review" — [ComplexDiscovery](https://complexdiscovery.com/an-ai-agent-can-write-the-story-but-eu-law-asks-whether-a-human-reviewed-it/); [Commission FAQ](https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act)
- Roles: providers develop the AI system or place it on the market. Deployers use one under their own authority, and a natural person earning economic benefit regularly counts as a deployer — [Commission FAQ](https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act)
- Penalties: up to €15M or 3% of worldwide turnover. For SMEs and startups, the lower of the two is the ceiling. Enforcement is by national market surveillance authorities, and any person may complain — [ComplexDiscovery](https://complexdiscovery.com/an-ai-agent-can-write-the-story-but-eu-law-asks-whether-a-human-reviewed-it/); [Commission FAQ](https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act)
- Digital Omnibus: commentary says the EU approved a delay for high-risk AI rules, but "most transparency obligations remain" — [ComplexDiscovery](https://complexdiscovery.com/an-ai-agent-can-write-the-story-but-eu-law-asks-whether-a-human-reviewed-it/)
- Italy, Law 132/2025 (in force 10 Oct 2025): adds no obligations beyond the AI Act. It creates a new crime of unlawful dissemination of AI-generated or manipulated content causing harm, punishable by up to 5 years. The implementing sanctions decree is still pending — [Normattiva](https://www.normattiva.it/eli/id/2025/09/25/25G00143); [Cleary Gottlieb](https://www.clearygottlieb.com/-/media/files/alert-memos-2025/la-nuova-legge-italiana-sullia-la-prima-normativa-nazionale-in-nella-ue-che-affianca-lai-act.pdf)
- DSA: micro and small enterprises (under Rec. 2003/361/EC) are exempt from Section 3, the online-platform obligations, except Art. 24(3). They are also exempt from Art. 15 annual transparency reports. The exemption does not apply to VLOPs, and a 12-month grace period applies after growing out of small status — [CRC Bulgaria](https://crc.bg/en/rubrics/826/exclusion-of-micro-and-small-enterprises); [Commission DSA page](https://commission.europa.eu/strategy-and-policy/priorities-2019-2024/europe-fit-digital-age/digital-services-act_en)

### Inferences
- The app can probably rely on the 50(4) exemption for text if: (a) a knowledgeable human fact-checks every item, not just spot checks; (b) a named person or entity is publicly identified as editorially responsible, with a contact; (c) the AI agents do not rewrite text after approval. This includes the IT/EN/ES translations: if an AI translates after sign-off, the translated text arguably needs its own review or a label. Translation as "substantive change" is my reading, not confirmed by a source.
- Even with the exemption, a short voluntary disclosure ("drafted with AI, verified by our editors") matches audience expectations (>80% want disclosure) and lowers regulatory risk. Any AI-generated image that looks like a real person, place, or event must be labelled whatever the editorial review.
- If the app has no user-generated content (no comments or uploads), it is arguably a publisher, not a hosting service, and DSA notice-and-action duties would not apply. Adding comments would bring basic hosting duties (Art. 16 notice and action, Art. 17 statement of reasons, Art. 14 terms) even for a micro-enterprise. This reading is mine, not confirmed by a source.
- If the app offers an in-app AI chatbot ("ask about this fact"), Art. 50(1) requires telling users they are interacting with AI, unless that is obvious.

### Gaps
- I did not read the full July 2026 guidelines PDF. The details come from the Commission FAQ and law-firm or press summaries.
- Spain's national AI labelling bill (draft) was not researched.
- I found no source that addresses machine translation after editorial approval directly.

---

## Q6. Design/UX and the "doomscrolling guilt" angle: does premium design, readable text, and "learn while you scroll" positioning resonate?

### Takeaway
The evidence that premium design improves retention is mostly indirect: paywall redesigns lift conversion by 17–72%, and Apple's design awards spotlight news, wellbeing, and learning apps. Light text on dark backgrounds reads slightly worse than dark on light, so default to light or system mode for text cards. The demand side for "healthier scrolling" is real (45% of US teens say they spend too much time on social media, up from 36% in 2022). But "learn while you scroll" is already a crowded pitch with many small AI-feed apps, and news avoidance is high, so the differentiator has to be verified quality and calm, not the slogan.

### Cited Findings
**Design and readability**
- NN/g's review of studies: positive polarity (dark text on light background) gave better reading performance, and small text was harder to read in dark mode. Users did not perceive a difference even when they performed worse. Dark mode may help some low-vision users. NN/g ran no study of its own — [NN/g](https://www.nngroup.com/articles/dark-mode/); [Fast Company](https://www.fastcompany.com/90421232)
- 2025 Apple Design Awards: 12 winners from 36 finalists. Finalists reportedly include Ground News (news), Opal (screen-time wellbeing), and Vocabulary (learning). For the second year running, Apple skipped AI-centric apps — [Apple Newsroom](https://www.apple.com/newsroom/2025/06/apple-unveils-winners-and-finalists-of-the-2025-apple-design-awards/); [TechCrunch](https://techcrunch.com/2025/06/04/apple-names-2025-design-awards-winners)
- Paywall design changes yielded +17% to +72% gains in conversion or revenue (see Q2) — [RevenueCat](https://www.revenuecat.com/blog/growth/paywall-redesigns-case-studies/)
- Format preference: 55% prefer reading news, 31% watching, 15% listening (DNR 2025). Norway, Germany, and the UK lean strongly to text — [Reuters DNR 2025](https://reutersinstitute.politics.ox.ac.uk/digital-news-report/2025/dnr-executive-summary)
- Imprint ("visual micro-learning") is estimated at about $150K revenue with a 4.8 rating (third-party UX teardown, unverified) — [ScreensDesign](https://screensdesign.com/apps/imprint-learn-visually/). Headway's onboarding is a long questionnaire with progress bars, and the teardown argues long flows suit higher prices — [Paddle](https://www.paddle.com/studios/shows/fix-that-funnel/headway)

**Digital wellbeing / doomscrolling**
- Pew (US teens 13–17, surveyed 2024, published Apr 2025): 45% say they spend too much time on social media, up from 36% in 2022. 44% have cut back on social media or smartphone time (girls 48%, boys 40%) — [Pew](https://www.pewresearch.org/internet/2025/04/22/teens-social-media-and-mental-health/)
- Bursztyn, Handel, Jiménez-Durán & Roth (AER 2025, "product market traps"): among college students, 57% and 58% would prefer a world without TikTok and Instagram respectively, and users would pay to have them removed for everyone. The percentages are from a secondary source — [AER](https://www.aeaweb.org/doi/10.1257/aer.20231468); [Brookings](https://www.brookings.edu/articles/product-market-traps-in-social-media-evidence-and-policy-implications/); [secondary](https://techandsocialcohesion.substack.com/p/ill-pay-money-to-get-rid-of-social)
- University of Sussex (2,000+ people): social media scrolling ranked lowest for joy and highest for time spent. An iSelect commissioned survey (500 AU + 1,000 UK, Aug 2025) found 19% pick scrolling over time with loved ones (search summaries) — [Big Issue](https://www.bigissue.com/life/health/doomscrolling-steals-our-joy/); [iSelect](https://www.iselect.com.au/health-insurance/insights/doomscrolling-health-impact-report/)
- News avoidance: 42% sometimes or often avoid news (DNR 2026), up from 29% in 2017. Younger people cite powerlessness, irrelevance, and news being hard to follow (DNR 2025) — [Reuters DNR 2026](https://reutersinstitute.politics.ox.ac.uk/digital-news-report/2026/dnr-executive-summary); [DNR 2025](https://reutersinstitute.politics.ox.ac.uk/digital-news-report/2025/dnr-executive-summary)
- Competitive crowding: "learn while you scroll" or "doomscroll & learn" apps already include Doomlearning, Studii, Reelly, WikiTok, CogniScroll, BrainFeed, DeepSwipe, ScrollEd (Sep 2026), and Revyze (France, high-school). Most show little evidence of traction — [search results incl. Tubefilter](https://www.tubefilter.com/2026/09/21/scrolled-turns-textbooks-into-tiktok-feeds-new-app/amp/); [TechCrunch – Revyze](https://techcrunch.com/2024/10/07/revyze-a-tiktok-for-education-startup-draws-on-duolingo-to-add-bite-sized-learning-too)

### Inferences
- Default to light or system mode for text-heavy cards, with a well-tuned dark mode as an option. Use larger type, since the evidence penalises small text in dark mode.
- The "healthier scrolling" need exists, especially among young people and women, but a slogan alone does not set the app apart in a crowded field of AI-generated feeds. The defensible angle is "verified, finite, calm": a daily finite set ("you're done for today"), visible sources, and a human editor. This also counters the feeling of powerlessness behind news avoidance, with explained rather than alarming news.
- Since Apple's awards favour craft and avoid AI-centric apps, a premium design story should lead with editorial craft, not "AI-powered."

### Gaps
- I found no controlled evidence linking visual design quality to retention in content apps. Brilliant, Calm, and Imprint have no public before/after metrics.
- I found no survey that measures willingness to pay for an "educational alternative to doomscrolling."
- I found no adult (18+) Pew equivalent of the "too much time on social media" figure in the sources reviewed.
