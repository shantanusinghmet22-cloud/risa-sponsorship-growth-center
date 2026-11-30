# CampusFest Sponsorship Growth Center

> **Review this submission:** Download and extract the [complete project ZIP](Shantanu_Singh_RISA_Final_Submission.zip), then open `index.html` to run the working demo. The ZIP contains the complete source, dataset, screenshots and tests referenced below. [Strategy PDF](Shantanu_Singh_RISA_Growth_Strategy.pdf) and [growth model](Sponsorship_Growth_Model.xlsx) are also available here.

**Shantanu Singh · IIT (BHU) Varanasi · RISA Labs Growth APM assignment · Challenge B: Sponsorship growth**

Goal: maximise sponsorship **cash received before gates open** at the next CampusFest, held in **Mumbai**.

## Open the demo in 60 seconds

**[Open the live demo](https://shantanusinghmet22-cloud.github.io/risa-sponsorship-growth-center/)** in your browser. The dashboard and offline copilot are ready to use, and edits are saved in your browser.

| Option | How | Needs |
|---|---|---|
| **Offline (always works)** | Unzip and double-click **`index.html`** | Any modern browser; no sign-in or install. The data is built in. The copilot runs as a rule-based analyst over the same tools; paste a Gemini key in *Data & settings* for open-ended AI |
| **Hosted with Gemini** | Deploy this folder to Vercel (section 7, about 5 minutes). The verified link is added here after testing in an incognito window | A free Gemini key, kept server-side |

On first load, the Overview shows a **“Start here: a 60-second tour”** card. Its six buttons walk through the full product: jump to a past date, ask an unfamiliar question, ask a follow-up, change a deal and ask again, run the experiment rules, and ask something the data cannot answer.

**The demo moment.** On 20 March, Food and beverage leads confirmed sponsorship value at **₹4.25L**. Confirm Evergreen Pantry at ₹90,000 (tour button 4 pre-fills the form) and **Consumer products moves ahead at ₹4.35L**, while the 19 March snapshot stays unchanged. The copilot recomputes from the edited data and shows the rows it used.

| Deliverable | File |
|---|---|
| 3-slide strategy | `docs/Shantanu_Singh_RISA_Growth_Strategy.pdf` (HTML source: `docs/slides_source.html`) |
| Working product: dashboard, campaign and task manager, AI copilot | `index.html` (single file) + `api/gemini.js` (serverless AI proxy) |
| Model with live formulas, bets, thresholds and downside cases | `model/Sponsorship_Growth_Model.xlsx` |
| Original dataset, unchanged | `data/Sponsor_Dataset.xlsx` |
| Analysis scripts and tests | `analysis/` |

## The answer

| | Deals | Confirmed value | **Cash received before gates open** | How it is built |
|---|---|---|---|---|
| Last edition (dataset) | 24 | ₹22.4L | ₹20.0L cash-type committed; **₹0 receipts recorded** | Measured |
| **Base (commit)** | 48.6 | ₹43.7L | **₹30.9L** | 2025 conversion rates at their 95% one-sided Wilson lower bound |
| Expected | — | — | ₹42.6L | Median of 50,000 simulated runs |
| **Stretch (aim)** | 65.4 | ₹71.3L | **₹58.8L** | 85% of 2025 rates, +10% tier pricing, one ₹8L anchor sponsor |

**Downside checks:**
- Stretch without the anchor sponsor: **₹52.2L**.
- Base with 15% fewer new leads (intros, referrals, inbound): **₹27.7L**.
- Balance collection at 60% instead of 70%: **₹29.0L**.
- Renewal rate of 35% instead of 50%: **₹28.5L**.
- Base net of the full ₹1.6L acquisition budget: **₹29.3L**.

**How to read the simulation:** under the stated input distributions, 94% of runs reach base and about 4% reach stretch. These are properties of the model, not observed probabilities.

---

## Judge walkthrough: expected results you can repeat

Each row is also an automated test (`analysis/test_review_scenarios.js`, `analysis/test_submission.js`).

| Test | Do this | Expected result |
|---|---|---|
| **1. The demo moment: changed data** | Tour buttons 1–2 (date 20 Mar; ask *“On 20 March, which industry had the highest confirmed sponsorship value?”*), then **tour button 4**. It pre-fills Evergreen Pantry (O048) → Confirmed, ₹90,000, effective 20 Mar; click **Save stage**. | Before: **Food and beverage, ₹4.25L** (26% of ₹16.6L), with a “Data behind this answer” table. After the edit, the copilot asks again automatically and answers **Consumer products, ₹4.35L**. The **19 Mar snapshot is unchanged** at ₹17.4L confirmed, so nothing leaks backwards. |
| **2. Follow-up by date** | Then ask *“How did that change by 20 April?”* | **Food and beverage moves back to the top by 20 Apr (₹5.50L)**, replacing Consumer products (₹4.35L on 20 Mar → ₹5.40L), with per-industry changes. On unedited data it reports “Food and beverage still leads, ₹4.25L → ₹5.50L”. |
| **3. Every part of the question** | Ask *“Which owner had the highest value of lost deals on 20 April?”*, *“Which industry had the most confirmed deals worth over ₹1 lakh?”*, *“Which campaign had the second highest confirmed value?”*, then *“Which industry had the most confirmed deals in Mumbai?”* | **Nisha Rao, ₹2.80L** of proposed value on lost deals. **Mobility, 3 deals** over ₹1,00,000. **#2 Warm Partner Introductions**, tied with Creator Network Referrals at ₹7.85L. Then a refusal: *“I couldn’t apply ‘mumbai’”*. Every answer starts with an **“Interpreted as”** line naming the grouping, measure, filters, date and rank it applied. |
| **4. Measure in the question** | Ask: *“Which industry led in cash-type commitments on 20 March?”*, then *“Which campaign had the highest reply rate on 20 April?”*, then *“Which industry had the most meetings per week?”* | **Consumer products, ₹3.45L** on the original data, or ₹4.35L after the row-1 edit, because Evergreen Pantry is a ₹90k cash deal in Consumer products. In-kind value is excluded; on the original data the all-value leader would be Food and beverage, ₹4.25L. Then **a 3-way tie at 100%**: Creator referrals 19/19, Partner Interest Form 17/17, Warm intros 8/8, each with numerator and denominator shown. The third question gets a **refusal**: offline answers are single-date snapshots, and it won’t substitute a different measure. |
| **5. Missing evidence** | Ask: *“Did sponsor activations increase festival attendance?”* | *“The data cannot answer this”*. It then lists what is missing: check-ins tied to each activation, a comparison group, and activation dates and spend. |
| **6. Pre-opening cash** | At 20 Apr, open **Beardo (O001)** → Log payment **₹55,000 dated 11 Apr**, then **₹30,000 dated 12 Apr**. | **Pre-festival cash logged = ₹55,000**. All cash logged = ₹85,000; confirmed cash-type commitments are shown separately. Gates opened 12 Apr 10:00 IST, and date-only receipts are stamped end of day, so the 12 Apr receipt counts as after opening. |
| **7. Rules → task** | Tour button 5 (or *Insights → Next-edition experiments → Load example readings*), then **Draft tasks with copilot** → **Confirm** a card. | Week 4: Warm intros **SCALE**, paid storefront **STOP** (₹2,600/form), renewals **CHANGE**, creator referrals **WAIT**, rescue **CHANGE**, plus the reassignment guardrail. The confirmed card becomes a task with an owner and shows in the change log. |
| **8. Constraint change** | *Next-edition plan* → owners 5 → 3 | Meeting capacity drops from 120 to 72 slots; the plan flags load above 100%. |

**Testing the real AI provider.** After deploying, run `node analysis/live_ai_check.js <your-deployment-url>` (Node 18+, no installs). It loads the same app headlessly and sends the questions above to the **real Gemini endpoint**. It applies the Evergreen Pantry edit mid-run, re-asks, and checks each answer against the engine’s own result. It saves question, answer, tool calls, timing and PASS/REVIEW to `docs/AI_TRANSCRIPT.md`.

---

## 1. Choices: challenge and city

**Why Challenge B.** The sponsor data tells one sharp, testable story: relationships close and cold outreach doesn’t. Sponsorship is also a B2B pipeline: prospect → conversation → proposal → signed → cash. That is the same motion as RISA’s own enterprise sales, so the thinking transfers.

**Why Mumbai.**
- **Budget-holders are a meeting away.** HUL is headquartered in Andheri, and the major agency networks have their India HQs in the city. In our data, meetings close deals.
- **Audience.** The University of Mumbai serves 7 lakh+ students through 792 colleges.
- **Proven appetite.** IIT Bombay’s Mood Indigo has been reported at over ₹1 crore of corporate sponsorship from 50+ corporates.
- **Category fit.** F&B, consumer products and personal care brought 54% of last edition’s deal value: the categories Mumbai’s FMCG headquarters sell.
- **Trade-off.** Bengaluru leads on tech and D2C; those sponsors are pitched virtually.

External facts inform the city choice only; they are never model inputs (sources in section 10).

## 2. Data and what it shows

The provided workbook (fictional CampusFest 2025) has:
- the event record and two target versions;
- 180 brands and 270 contacts;
- 6 campaigns and 953 interaction rows;
- 434 qualification-history rows;
- 58 opportunities with 230 history rows;
- 3 activations.

**Handling rules** (in `src/engine.js`, verified against an independent pandas implementation):
- **Duplicates.** Import copies are removed by stable ID: 3 interactions, 1 qualification version and 2 opportunity versions.
- **As-of snapshots.** A record counts only if dated on or before the end of the selected day (IST). History tables use the latest version on or before it, so later outcomes never leak into earlier views.
- **Versioned targets.** The 40 qualified / 20 partnerships plan applies from 15 Jan; 55 / 28 applies from 15 Mar.
- **Attribution:**
  - activity → the interaction’s campaign;
  - qualification → the source campaign of the latest assessment;
  - deals → the opportunity’s originating campaign.
- **Touches** = root events only (outreach sent, introduction received, inbound form).
- **Confirmed value is not cash.** Cash comes only from receipts logged in the app. The source has none.

| Finding | Evidence |
|---|---|
| Relationship channels produced every win | Intros 8/9, inbound form 7/18, creator referrals 9/21 → 24 deals, ₹22.4L. Cold email 0/224, LinkedIn 0/54, revival 0/44. |
| Outbound stalls after the proposal | Proposal → confirmed: relationship 24/24 brands, outbound 0/21. 26 open deals (₹14.4L) idle 12–80 days at festival time. |
| Qualified brands left unworked | 18 qualified brands never got an opportunity; 12 came from the two best channels. |
| Price mismatch | All 6 flat ₹1.25L asks to outbound leads lost. Beardo signed a ₹2L sponsorship through a warm intro. |
| Confirmation ≠ cash | Cobalt Learning confirmed ₹80k, then withdrew: 1 of 25 ever-confirmed deals. |
| Who signs | Every win had a Partnerships Manager as primary contact. |
| Pace collapsed late | No new opportunities after 24 Mar. Final count 24 vs a revised target of 28. Median 10 days from opportunity to confirmation. |

## 3. Target model

The full model is in `model/Sponsorship_Growth_Model.xlsx`: blue inputs, formula outputs, and 174 formulas with 0 errors after recalculation. It also runs live in the app under *Next-edition plan*, with **Recalibrate from current data**.

| Channel | Leads (countable pool) | Lead → signed, base / stretch | Avg deal | Base / stretch cash pre-fest |
|---|---|---|---|---|
| Renew 2025 partners | 24 (all confirmed 2025 partners) | 50% / 65% **(assumption)** | ₹93,333 | ₹7.9L / ₹13.2L |
| Warm intros | 24 = 12 connectors × 2 **unique** intros over the sprint | 62.3% / 75.6% (8/9) | ₹98,125 | ₹10.4L / ₹16.1L |
| Creator referrals | 36 = 18 partners × 2 | 26.9% / 36.4% (9/21) | ₹87,222 | ₹6.0L / ₹10.4L |
| Sponsor storefront (inbound) | 30 | 22.7% / 33.1% (7/18) | ₹95,714 | ₹4.6L / ₹8.6L |
| Pipeline rescue | 51 known brands (18 qualified with no proposal + 33 stalled or lost) | 10% / 15% **(assumption)** | ₹55,385 | ₹2.0L / ₹3.8L |
| Cold email and LinkedIn | 0: rejected (0/322) | — | — | ₹0 |
| Anchor sponsor (stretch only) | 6 targets | 1 win **(assumption)** | ₹8,00,000 | — / ₹6.6L |

- **Rounding:** channel rows are rounded to ₹0.1L, so they may not add exactly to the totals (stretch rows sum to ₹58.7L against an exact total of ₹58.80L).
- **Each sponsor is credited to one channel:** renewals and rescue first, then the earliest verified source. Cash is counted once.
- **Base conversion** uses the **95% one-sided Wilson lower bound** (z = 1.6449) because samples are tiny (9–21 leads). For example, 8 of 9 gives 62.3%.
- **Stretch conversion** is 85% of the observed rate, to allow for decay as volume roughly doubles.

**Calculation chain (base):**
1. Deals: 12.0 + 15.0 + 9.7 + 6.8 + 5.1 = **48.6**.
2. Confirmed value = Σ deals × average deal = **₹43.66L**.
3. × 89.29% cash share (2025 actual: ₹20.0L ÷ ₹22.4L).
4. × **79.2%** collected before gates open, where 79.2% = (50% advance × 95% paid + 50% balance × 70% paid) × (1 − 4% withdrawal).
5. Result: **₹30.88L**.

**Stretch:** 92% cash share; 98% / 85% / 2% collection (89.7%); +10% deal size; ₹8L anchor → **₹58.80L**.

**Funnel and capacity:**

| | Prospects | Conversations | Proposals | Signed | Cash |
|---|---|---|---|---|---|
| Base | 165 | 81 | 65 | 48.6 | ₹30.9L |
| Stretch | 171 | 96 | 82 | 65.4 | ₹58.8L |

- **Meetings:** 5 owners × 3 per week × **8 selling weeks (W3–W10)** = **120 slots**. Base uses 81 of 120 slots (67%); stretch uses 96 of 120 (80%), leaving 24, so meeting slots are the constraint to watch. Weeks 1–2 are setup and weeks 11–12 are collection.
- **Inventory:** 80 sponsor slots, 61% / 82% used.
- **Budget:** ₹1.6L cap.

**Simulation** (`analysis/monte_carlo.py`, 50,000 runs, seed 7). Inputs:
- conversion ~ Beta(wins + 1, misses + 1);
- scale decay ~ Uniform(0.75–1);
- volume ~ Triangular(0.7×–1.2×);
- deal size × Uniform(1–1.10) × lognormal noise;
- anchor sponsor with probability 0.35;
- cash share and collection drawn from uniform ranges.

**Result:** P10 ₹32.8L, P50 ₹42.6L, P90 ₹53.9L. The app reruns 20,000 draws and reproduces these figures.

**Sensitivity:** deal size +10% → +₹3.1L; balance collection +10 points → +₹1.9L; intro conversion +10 points → +₹1.7L; renewal rate +10 points → +₹1.6L.

## 4. Bets, budget and the decision

**Score = base cash (₹L) × confidence ÷ person-weeks**, then adjusted for dependencies and time to cash.

| Rank | Bet | Base / stretch cash | Confidence | Effort | Budget | Score |
|---|---|---|---|---|---|---|
| 1 | Warm-intro engine | ₹10.4L / ₹16.1L | 0.85 (8/9) | 10 pw | ₹45k | 0.88 |
| 2 | Sponsor storefront: tiers ₹50k / ₹1L / ₹2L / title, public page, audience-proof kit | ₹4.6L / ₹8.6L | 0.70 | 4 pw | ₹20k | 0.81 |
| 3 | Renew and upsell the 24 partners | ₹7.9L / ₹13.2L | 0.60 (no history) | 6 pw | ₹15k | 0.79 |
| 4 | Creator and community referral bounty | ₹6.0L / ₹10.4L | 0.75 (9/21) | 6 pw | **₹30k base / ₹52k stretch** (5% of cash received) | 0.75 |
| 5 | Pipeline rescue and cash desk | ₹2.0L / ₹3.8L, plus protects ~₹7.5L of collections | 0.50 | 4 pw | ₹20k | 0.25 (guardrail) |

**Budget fits the ₹1.6L cap:**

| | Fixed (₹45k + ₹20k + ₹15k + ₹20k) | Creator bounty | Reserve | Total |
|---|---|---|---|---|
| Base | ₹1.0L | ₹30k | ₹30k | ₹1.6L |
| Stretch | ₹1.0L | ₹52k | ₹8k | ₹1.6L |

**The decision:**
- **Build the storefront first** (live by week 2), because every other bet sells from it.
- **Put most people on intros and renewals:** 16 of 30 management person-weeks and most meeting slots, for 59% of base cash.
- **Run referrals lean.**
- **Keep the cash desk as a guardrail.**
- **Drop cold outreach at scale:**
  - cold email (0/224, 7 opt-outs);
  - LinkedIn cold DMs as a closer (0/54); kept only to reach a second contact on live deals;
  - revival blasts (0/44);
  - paid ads for sponsor leads.
- **Keep the title-sponsor hunt out of the base.**

## 5. Experiments: executable rules

Each bet has a weekly input and a rule that returns **SCALE, CHANGE, STOP or WAIT**, with an owner and an action. The table matches the code in `src/engine.js` (`EXPERIMENTS`) and the workbook’s Thresholds sheet; stop rules are checked first. They are implemented in *Insights → Next-edition experiments* and in the copilot tool `review_experiments`. **WAIT** means the decision week hasn’t arrived or an input is missing.

| Bet (owner) | Weekly input | Scale | Change | Stop |
|---|---|---|---|---|
| Warm intros (Riya Kapoor) | connectors, intros, intro → meeting % | W3+: ≥3 intros and ≥70% to meetings | W3+ with data below scale | W4+: <1 intro/week |
| Storefront (Kabir Shah) | forms, discount, share of quotes at ₹1L+, paid cost per form | W3+: ≥3 forms, ≤10% discount, ≥25% at ₹1L+ | discount >15% or <25% at ₹1L+ | paid cost >₹2,000 per form |
| Renewals (Meera Iyer) | meeting within 10 days of ROI note | W3+: ≥60% | W3+: below 60%, before the stop rule fires | W4+: <30% |
| Creator referrals (Nisha Rao) | qualified within 7 days, signed, bounty share | W5+: ≥40% qualified and ≥2 signed → add 10 creators, bounty stays 5% inside the ₹1.6L cap | W5+: below the scale bar, qualification known | W5+: <20% qualified or bounty >10% of receipts |
| Rescue and cash desk (Kabir Shah) | stalled %, advances on time, expired deals | ≥80% advances on time and ≤25% stalled | >25% stalled | idle 21+ days after T−21 |

**Portfolio guardrail:** if cumulative cash is below 80% of the plan curve for two consecutive measured weeks, move one owner from the lowest-scoring bet to the strongest.

**Backtest:** replaying 20 Mar 2025, the app:
- projects **25.3** deals (actual 24);
- flags 17 qualified brands without a proposal and 15 stalled deals (₹7.2L);
- returns STOP on cold email.

## 6. The product

| Requirement | Implementation |
|---|---|
| **Measure** | KPI strip: confirmed vs the target in effect; confirmed value split cash and in-kind; **pre-festival cash logged**; qualified brands; pipeline; win rate. The projection card separates **cash before opening**, **all cash logged** and **confirmed cash commitments**. Also: funnel by first-touch channel, weekly pace vs target (with a table fallback), campaign scorecard with pre-festival cash and spend, and two forecasts. |
| **Diagnose** | Rule-based signals, each naming its rule: stalled deals, qualified with no proposal, unqualified opportunities, SCALE/FIX/STOP campaigns, unverified cash, withdrawals, slowdown, overdue tasks. Plus biggest funnel drop, “what changed” between any two dates, and owner and industry tables. |
| **Decide** | Editable decision rules; an evidence-adjusted forecast with required vs trailing pace; the next-edition plan with live recalibration, capacity and inventory checks and simulation; executable experiment rules. |
| **Execute** | Pipeline board (drag to change stage), deal and brand drawers (log interactions, receipts, qualification), new opportunities, campaign status, owner and budget, task board. Every change is a dated, versioned record, appears in the change log and updates all analytics and the copilot. Changes persist in the browser. Import an edited `.xlsx` or CSVs; export; reset. |
| **AI copilot** | Described below. |

**Copilot design.**
- **Grounding.** The model gets a live context plus **15 tools** that call the same engine as the dashboard:
  - overview, funnel, campaign scorecard, diagnose, forecast;
  - `query_data`: filter, group and aggregate over 10 tables;
  - entity lookup, time series, date comparison;
  - `calculate`: exact arithmetic;
  - plan, experiment review, data notes;
  - `propose_task` and `propose_change`.
- **Evidence.** Every answer shows a **“Data behind this answer”** table built from the actual tool results, plus the full tool trace.
- **Uncertainty.** It states the as-of date and separates evidence from assumptions. When data is missing (receipts, loss reasons, attendee impact), it says so and names the evidence needed.
- **Actions.** Proposals render as editable cards; nothing is saved until a person clicks **Confirm**. The confirmation is fed back to the model.
- **Engines:**
  - Gemini, through `api/gemini.js`; the key stays on the server;
  - an **offline analyst**, used when no AI is connected or a call fails. It uses the same tools to answer:
    - natural-language rankings by industry, campaign or owner, for counts, value and rates;
    - cash-type or in-kind, channel-group and stage filters;
    - date follow-ups, status, cash, stalled deals, campaigns, entities and experiments.

    A **full-question parser** accounts for every word before ranking. It applies:
    - the grouping and the measure (count, value, average, median or rate);
    - deal stage, single or several;
    - cash or in-kind, and channel group;
    - rupee thresholds, such as “over ₹1 lakh”;
    - rank requests (top N, 2nd highest), the date, and “before the festival”.

    If any word cannot be applied, or a qualifier is ambiguous (“over 5”: rupees or a count?), it refuses and names the word. Every answer shows an **“Interpreted as”** line.

## 7. Setup

**Deploy to Vercel (about 5 minutes).**
1. Create a free Gemini key at https://aistudio.google.com/apikey.
2. Put this folder in a GitHub repository.
3. On vercel.com: **Add New → Project → Import** the repository.
   - Any project name works, for example `shantanu-risa-growth-center`.
   - Framework preset: **Other**. No build command. Root directory: this folder.

   Alternatively, use the CLI: `npx vercel login`, then `npx vercel --prod`, then `npx vercel env add GEMINI_API_KEY production`, then `npx vercel --prod` again.
4. **Environment Variables:** `GEMINI_API_KEY` (optional `GEMINI_MODEL`, default `gemini-2.5-flash`). Redeploy after adding it.
5. Open the production URL Vercel shows in an **incognito window**. Check that:
   - the copilot badge reads *Gemini (gemini-2.5-flash)*;
   - asking the industry question works;
   - after editing Evergreen Pantry and asking again, the answer changes.
6. Run `node analysis/live_ai_check.js <your-production-url>` and add the generated `docs/AI_TRANSCRIPT.md`. Put the verified URL at the top of this README and in the slides.

**Local:** open `index.html`, or run `python3 -m http.server 8000` and open http://localhost:8000.

**Rebuild:** `python3 src/build.py` inlines `src/*` and `data/source_data.json` into `index.html`.

## 8. Testing

| Test | Covers |
|---|---|
| `node analysis/test_engine.js` | 114 checks: 19 metrics × 6 dates, including the 15 Mar target switch, matching pandas exactly. |
| `node analysis/test_submission.js` | Boots the bundled app: startup, historical snapshots, query follow-ups, refusal, confirmed task, reload persistence, the pre-opening receipt cut-off, data edits, experiment rules, and the mocked Gemini tool loop. |
| `node analysis/test_review_scenarios.js` | The judge walkthrough above, end to end, including every question reviewers tried outside the script: cash-type commitments, reply-rate tie, lost-deal value by owner, deals over ₹1 lakh, 2nd-highest rank, and refusals. Output is in `analysis/review_scenarios_output.txt`. |
| `node analysis/live_ai_check.js <url>` | The same questions against the **real** deployed AI, written to `docs/AI_TRANSCRIPT.md`. |
| Browser checks (Playwright, Chromium) | Tour, natural-language answer with evidence table, experiment verdicts, task confirmation, pipeline and plan views, light and dark themes, 390px mobile layout, no JavaScript errors. |
| Workbook | 174 formulas recalculated in LibreOffice with 0 errors; values match the app and the slides. |

## 9. Tools used, and known limits

**Tools:**
- **AI-assisted coding and analysis.** The calculations were independently recomputed in Python and checked with the tests above.
- Python with pandas, NumPy, openpyxl and LibreOffice.
- Vanilla JavaScript, Chart.js 4.4.1, SheetJS 0.18.5, the Archivo font.
- Gemini API through Vercel.
- Playwright, for tests and to render the slides to PDF.

**Limits:**
- **Data gaps.** The dataset has no receipts, detailed loss reasons, attendee check-ins or causal sponsor ROI. The app says so whenever asked.
- **Planning inputs.** Budgets (until edited), stage weights, collection rates, renewal and rescue rates, the anchor and inventory are planning assumptions and are labelled as such. Experiment readings are team inputs; the example readings are simulated and marked.
- **Persistence.** On Vercel, data lives in each browser’s storage; production would use a shared database such as Supabase.
- **Dates.** Date-only receipts are stamped end of day in IST.
- **AI behaviour.** Numbers come from tools, but the model chooses which tools to call. The offline analyst covers common question patterns, not every phrasing.

## 10. Sources

- Provided dataset: `data/Sponsor_Dataset.xlsx`.
- University of Mumbai HRDC (students, colleges): https://hrdc.mu.ac.in/university.html
- DNA India on Mood Indigo sponsorship: https://dnaindia.com/mumbai/report-brands-rule-at-iit-bombay-fest-1140945 and https://www.dnaindia.com/mumbai/report-corporates-get-into-the-mood-i-1141506
- Hindustan Unilever (headquarters, Andheri): https://en.wikipedia.org/wiki/Hindustan_Unilever
- Gemini model availability (`gemini-2.5-flash`): https://docs.cloud.google.com/vertex-ai/generative-ai/docs/start/express-mode/overview
