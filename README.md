# India School Education Survey (self-hosted)

A one-page online survey for the 12-question questionnaire. Every response is saved as a row in
`data/responses.csv` (change the location with the `RESPONSES_FILE` environment variable).
The file opens directly in Excel; back it up regularly during fieldwork.

## Run it
    pip install flask
    ADMIN_PASSWORD=choose-a-password python app.py

- Survey: http://localhost:8000/?rid=RESPONDENT_ID
- Admin (user `admin`, your password): http://localhost:8000/admin
- CSV export: http://localhost:8000/admin/export.csv

For production, run behind HTTPS, e.g. `pip install gunicorn` then
`gunicorn -w 2 -b 0.0.0.0:8000 app:app`.

## Panel integration
Pass the panel respondent id as `?rid=`. Each rid can respond once (a second visit sees "already taken part").
Set `REDIRECT_COMPLETE` and `REDIRECT_TERMINATE` (use `{rid}` as a placeholder) to send respondents back to the panel.
Set `REQUIRE_RID=1` to block entry without an id.

## What's stored (`data/responses.csv`)
One row per respondent: respondent id, status (complete / terminated), termination reason, quality flags,
start/finish times, length of interview, every answer as a code and a label (multi-selects joined with `;`),
"Other – specify" text, time received and browser. Writes are locked, so simultaneous submissions are safe,
including with several gunicorn workers on Linux.

## Survey logic implemented
- Q1 = No → terminate. Q6 = F (not directly involved) → terminate. Termination message from the questionnaire.
- Q2 searchable State/UT list; selected State piped into Q7.
- Q3 = Other → specify text, flagged "review eligibility".
- Q4 mandatory, 30–500 characters; auto-flags short/generic, nonsense-looking or off-topic text for review (never auto-disqualifies).
- Q5 NGO/department/EdTech/Other → flagged "confirm relevance". Role vs organisation mismatches flagged.
- Q6 multi-select; E and F exclusive.
- Q10 max 3; M and N exclusive; Other → specify.
- Speeders (under 2 minutes) and "Not sure" on all rating questions are flagged.

Edit `static/survey.html` to change wording; the questions are defined at the top of its script.

## Deploying from GitHub

### Railway
1. railway.com → New Project → Deploy from GitHub repo → choose **SurveyQ**. Railway detects Python from
   `requirements.txt` and uses the start command in `railway.json`.
2. **Add a Volume (required, or responses are lost on every redeploy):** right-click the service →
   Attach Volume → mount path `/data`. The app writes to `/data/responses.csv` automatically.
3. Service → Variables → add `ADMIN_PASSWORD` (and optionally `REDIRECT_COMPLETE`, `REDIRECT_TERMINATE`, `REQUIRE_RID`).
4. Service → Settings → Networking → Generate Domain. Survey: `https://<domain>/?rid=TEST1`, admin: `/admin`.
5. Every push to `main` redeploys automatically; the Volume keeps the responses.
Keep a single replica: the CSV lives on one Volume, so don't scale to multiple instances.

### PythonAnywhere (simplest; storage is permanent)
1. Open a Bash console on PythonAnywhere and run:
   `git clone https://github.com/ashwanimarwah/SurveyQ.git` then `pip install --user -r SurveyQ/requirements.txt`
2. Web tab → Add a new web app → Manual configuration → choose a Python 3 version.
3. Edit the WSGI file so it contains:
   ```python
   import os, sys
   sys.path.insert(0, "/home/YOUR_USERNAME/SurveyQ")
   os.environ["ADMIN_PASSWORD"] = "choose-a-strong-password"
   from app import app as application
   ```
4. Reload the web app. Survey: `https://YOUR_USERNAME.pythonanywhere.com/?rid=TEST1`, admin: `/admin`.
5. To update later: `cd SurveyQ && git pull`, then Reload.

### Your own server (Ubuntu VM, Lightsail, DigitalOcean)
    git clone https://github.com/ashwanimarwah/SurveyQ.git && cd SurveyQ
    python3 -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt
    ADMIN_PASSWORD=choose-a-password gunicorn -w 2 -b 0.0.0.0:8000 app:app
Put it behind HTTPS (e.g. Caddy or nginx + Let's Encrypt).

### Getting the data
- Browser: open `/admin`, log in as `admin`, click **Download responses.csv**.
- Server: copy `data/responses.csv` (it is git-ignored, so it is never pushed to GitHub).

---

# Golden Corral survey (`/gc`)

USA gen pop, n=500, ~15 min, expected IR ~70%. Lives in the same app as the India survey.

- Survey link for the panel: `https://<your-domain>/gc?rid={panel_id}`
- Fieldwork dashboard: `https://<your-domain>/admin/gc` (completes vs quota, incidence, screen-out reasons, median LOI)
- Data: **Download gc_responses.csv** on that page, or `gc_responses.csv` on the volume.

## Screening
| Question | Rule |
|---|---|
| S1 ZIP | Must be one of the 7,581 ZIPs within 10 miles of the 353 Golden Corral stores (`gc_zips.json`, from the client file). Checked again on the server at submission. |
| S2 Age | Under 18 → terminate |
| S3 Gender | Recorded for quotas |
| S4 Household income | $75,000–$99,999 or $100,000–$149,999 → terminate; "Prefer not to say" → terminate |
| S5 Industry | Market research/advertising or restaurant/food service → terminate |

## Main questionnaire (10)
Q1 unaided buffet awareness (open, 3 boxes) · Q2 brand funnel grid (10 brands, randomized) ·
Q3 Golden Corral frequency (P12M visitors) · Q4 who they went with (P12M) · Q5 attribute ratings (P12M) ·
Q6 recommend 0–10 (ever visited) · Q7 visit intent next 3 months (aware) · Q8 barriers (aware, not visited P12M) ·
Q9 motivators (aware) · Q10 attitude grid (all) with attention check · D1 children in household · D2 Hispanic origin.
The brand is not shown until Q2, so Q1 is truly unaided.

## Status values in the data
`complete`, `terminated` (screen-out), `quality` (failed the Q10 attention check), `overquota`.
Flags for review: speeders (< 150 s), straight-lining in Q5/Q10, gibberish in Q1.
Each row also carries `gc_store_numbers` / `gc_store_locations` for the respondent's ZIP.

## Settings (Railway → Variables)
- `GC_QUOTA` (default 500): the survey closes once this many completes are in.
- `GC_REDIRECT_COMPLETE`, `GC_REDIRECT_TERMINATE`, `GC_REDIRECT_OVERQUOTA`, `GC_REDIRECT_QUALITY`:
  panel return links, use `{rid}` where the respondent id goes.
- `GC_REQUIRE_RID=1` to block entry without a panel id.
- Uses the same `ADMIN_PASSWORD` as the India survey.

---

# Germany cash-only merchants survey (`/de`)

B2C small businesses in Germany that accept cash only: why, the cost of cash, intent to adopt card or
digital payments, preferred solutions, fee tolerance and provider choice. n=260, LOI 10–15 min.
German by default; reviewers can switch to English with the DE/EN toggle or `?lang=en`.
Codes are stable and the `_label` columns are in English whatever language the respondent used.

- Panel link: `https://<your-domain>/de?rid={panel_id}`
- Dashboard: `https://<your-domain>/admin/de` · data: **Download de_responses.csv**

## Screener
| Q | Rule |
|---|---|
| S1 Age | under 18 or over 75 → terminate |
| S2 Gender, S3 Bundesland | recorded |
| S4 Employment | unemployed, retired, student/apprentice, homemaker, other → terminate |
| S5 Position | recorded |
| S6 Industry | market research/marketing or advertising/PR → terminate |
| S7 Employees | 100+ or don't know → terminate (max 99) |
| S8 Customers | about equal / mostly / only businesses → terminate ("mostly consumers" passes, flagged) |
| S9 Where customers buy | online only → terminate (mobile stand passes, flagged) |
| S10 Payment decision | not involved → terminate |
| S11 Payment methods accepted | anything other than cash alone → terminate |

## Main questionnaire
Q1 years in business · Q2 average purchase · Q3 reasons for cash only · Q4 how often customers ask for card ·
Q5 lost sales · Q6 cash-handling attitudes grid (attention check row → `quality`) · Q7 likelihood to adopt in 12 months ·
Q8 preferred solution (likely adopters) · Q9 reasons not to adopt (unlikely) · Q10 acceptable fee · Q11 provider choice factors ·
Q12 information sources · Q13 open end: what would need to change · D1 revenue · D2 locations.

## Settings (Railway → Variables)
`DE_QUOTA` (default 260), `DE_REDIRECT_COMPLETE`, `DE_REDIRECT_TERMINATE`, `DE_REDIRECT_OVERQUOTA`,
`DE_REDIRECT_QUALITY` ({rid} placeholder), `DE_REQUIRE_RID=1`.

## Adding another survey
`survey_blueprint.make_survey(slug, title, page, default_quota)` gives any new page the same storage,
quota, de-duplication, redirects and dashboard; register it in `app.py`.

---

## Screen-out reasons shown to respondents
When someone is screened out, the end page shows the question that ended the survey, their answer and the
requirement (German/English on `/de`). This is on by default, which helps testing. For live fieldwork you may
want to hide it so respondents can't learn how to qualify: set `SHOW_REASON=0` (India), `GC_SHOW_REASON=0`
(Golden Corral) or `DE_SHOW_REASON=0` (Germany) in Railway → Variables. With a panel redirect set, the page
waits 8 seconds before redirecting when a reason is shown.

## Running one survey on its own service
Set `ONLY_SURVEY=de` (or `gc`) on a Railway service built from this repo: `/` redirects to that survey,
`/admin` to its dashboard, and every other survey's pages, APIs and data return 404 on that service.
The German survey runs this way on its own service with its own volume (see Railway project SurveyQ).

## Switching a survey off on a deployment
`DISABLED_SURVEYS=de` (comma-separated slugs) closes a survey on that service: its API and dashboard return 404.
With `DE_MOVED_TO=<url>` the old survey link redirects there and keeps `?rid=`. The shared SurveyQ service uses
this to send the old `/de` link to the German survey's own service.

---

# US men 18+ general survey (`/men`)
USA, men 18+, n=500, LOI ~15 min, IR ~30%, all devices, 3 days in field. Runs on its own Railway service
(SurveyQ-Men, `ONLY_SURVEY=men`), so `/` opens the survey and `/admin` its dashboard.

Screener: S1 gender (male only) · S2 age (18+) · S3 state (US only) · S4 industry security (market research,
advertising/marketing/PR, journalism → terminate).
Main: Q1 life satisfaction · Q2 activities · Q3 free time · Q4 devices · Q5 streaming/audio · Q6 social media ·
Q7 news source · Q8 online shopping frequency grid · Q9 attitudes grid (attention check → `quality`) · Q10 grocery role ·
Q11 exercise · Q12 wellness goals · Q13 health self-rating · Q14 life priorities · Q15 purchase plans · Q16 open end.
Demographics D1–D8: marital status, children, education, employment, income, Hispanic origin, race, community type.
Flags: speeder < 300 s, straight-lining Q8/Q9, Q16 gibberish, Q2 near-all selected.
Settings: `MEN_QUOTA` (500), `MEN_REDIRECT_COMPLETE|TERMINATE|OVERQUOTA|QUALITY`, `MEN_REQUIRE_RID`, `MEN_SHOW_REASON`.

---

# Independent Industry Research – Canada (`/resto`)
B2B, 1 wave, n=300+ at $17 CPI, LOI ~15 min, IR ≥25%. English and Canadian French (browser language decides,
`?lang=fr` / `?lang=en` override, toggle in the header); `_label` columns are always English.
Intended to run on its own Railway service with `ONLY_SURVEY=resto`.

Screener: S1 owner/manager (supervisors, staff, non-restaurant → terminate) · S2 full-service with table service
(QSR, fast casual, café, bar, catering, food truck → terminate) · S3 independent or small independent group, not a
franchise or chain · S4 Toronto, Montreal, Vancouver or Calgary incl. metro areas · S5 industry security.
Main: Q1 years open · Q2 seats · Q3 cuisine · Q4 average bill · Q5 employees · Q6 sales trend · Q7 top challenges ·
Q8 menu price changes · Q9 attitudes grid (attention check → `quality`) · Q10 tools/technology · Q11 delivery & takeout
share · Q12 supplier types · Q13 supplier choice factors · Q14 investment plans · Q15 outlook · Q16 open end ·
D1 years in industry · D2 age.
Settings: `RESTO_QUOTA` (300), `RESTO_REDIRECT_COMPLETE|TERMINATE|OVERQUOTA|QUALITY`, `RESTO_REQUIRE_RID`, `RESTO_SHOW_REASON`.

---

# H&R Block DIY customer survey (`/hrb`)
US GenPop 18+, no demo quotas; must be H&R Block do-it-yourself customers who filed their 2025 return on the
Free or Deluxe plan (not Premium, Self-Employed, Basic or Premium & Business). LOI ~14 min, IR ~2.5% on genpop,
n=200 (`HRB_QUOTA`). Runs on its own Railway service with `ONLY_SURVEY=hrb`.

Screener: S1 age 18+ · S2 gender · S3 US state · S4 industry security (MR, advertising/PR, tax prep/accounting,
tax/financial software) · S5 has filed a 2025 federal return · S6 prepared it themselves with software · S7 used
H&R Block (picking fictitious "TaxPilot Plus" → `quality`) · S8 Online or desktop software (desktop flagged) ·
S9 plan Free or Deluxe · S10 personally used it.
Main: Q1 years with H&R Block DIY · Q2 previous method (first-year users) · Q3 reasons for choosing · Q4 overall
satisfaction · Q5 attribute satisfaction grid · Q6 NPS 0–10 · **Q7 open end: reason for NPS score** · Q8 problems ·
Q9 upgrade prompts · Q10 reaction to prompts · Q11 extras paid for · Q12 total paid · Q13 attitudes (attention check) ·
Q14 likelihood to use again · Q15 consideration next year · **Q16 open end: one thing to change** · D1–D8 filing status,
refund/owed, income types, household income, employment, education, Hispanic origin, race.
Flags: speeder < 280 s, straight-lining Q5/Q13, low-quality or identical open ends, desktop users, Free plan paying $50+ with no extras.

---

# Chase Media Solutions A&U Tracker – Wave 3 (`/chase`)
Programmed from *Chase_Media_Solutions_AU_Tracker_W3_v3_11.9.26_For_Programming.docx*. n=500 US digital-marketing decision
makers (merchant or agency), 15 min. Option, row and column codes follow the questionnaire; struck-through items are excluded.
Hosted on the main SurveyQ service (the Railway project is at its volume limit).

- Hidden variables: `wave`=3, `h_s5` (Agency / Consumer-Business-facing), `h_age_band` (S1 bands 1–7), `h_generation`,
  `h_state`/`h_region` (from S3 ZIP prefix; Census regions), `h_industry` (S7 or S8), `h_clo_user` (S16=6), `h_b_brands`
  (brands assigned to the B loop: Chase first if aware, then random, up to 3), `h_a1_order`.
- Quotas (server-enforced, checked after S14 and again at submission): each of the 12 industries max 50, Agency max 125,
  B2B (S14=2) max 50, total 500. Monitored on the dashboard: Financial Services, Consumer/Business-facing, CLO non-users,
  1–5 yrs experience × Manager/Analyst. Override any cap with `CHASE_CAP_<CELL>` (e.g. `CHASE_CAP_IND_11=60`).
- Quality terms (`quality` status): A10 red herring, S17=4 without S16 CLO, S12 >10 departments (S11≠1), S9A employees vs revenue.
- Flags: speeder <300 s, straight-lining A1/A2/A3, S12 >7 departments, S9A 11–20 employees with $2B+, A4A consistency checks, low-quality open ends.
- S18 = not likely → S19 open end is captured, then terminated.

---

# Questionlab × Optivate: Peligroso microgame vs. sweepstakes (`/opt`)
Programmed from *Questionlab_Optivate_Microgame_Questionnaire_v5.docx*. US adults 25–45, mobile only, n=400 (200 per cell).
Runs on the main service alongside Chase (`ONLY_SURVEY=chase,opt`).

- **Cells:** `hCELL` 1 = Microgame, 2 = Sweepstakes, assigned at S7 by least-fill within gender (100 per cell) and Census-region
  quotas per cell (South 76, West 48, Midwest 42, Northeast 34). Caps can be changed with `OPT_CAP_<CELL>` (e.g. `OPT_CAP_C1_NORTHEAST=40`).
- **Experience links:** set `OPT_GAME_URL` and `OPT_FORM_URL` in Railway. Placeholders `{rid}`, `{cell}` and `{return}` are filled in;
  if `{rid}` is absent, `rid` and `cell` are appended. Default mode opens the experience in a new tab and times exit → Continue
  (the documented fallback). With `OPT_RETURN_MODE=redirect` the experience opens in the same tab and must send people back to
  `{return}` adding `&status=complete` (and optionally `&score=`), which fills `hRETURN_STATUS` / `hGAME_SCORE`.
- **Testing:** add `?qa=1` to allow desktop; with no links set, QA mode uses a stand-in at `/api/opt/mock`.
- **Stimuli:** `static/opt/*.jpg` are interim crops from the questionnaire's preview; replace with Optivate's PNGs (same names).
- **Hidden variables:** hCELL, hBRANDORDER, hDECOYPOS, hA6ORDER, hSHELFVER (Peligroso in position 1/3/5), hAGEBAND, hGENDER, hREGION,
  hTEQUILA30, hALC30, hA1_PELIGROSO, hP1_CORRECT, hD1_CORRECT (fuzzy match), hD2_CORRECT, hT_S/A/E/P/F/D/Z, hT_F_START/END, hT_EXIT,
  hT_RETURN, hEXPOSURE_SEC, hRETURN_STATUS, hGAME_SCORE, hDEVICE, duration_ex_exposure_sec.
- **Flags:** speeder (<210 s excluding exposure; recompute vs. one third of median LOI after soft launch), straight-lining A4/A6/P4/P8/F1/D5,
  failed F5 attention row, Loma Serena at A2 or D2, gibberish A1/F7/D1, very short exposure. E1 "did not finish / did not load" → over-quota (replace).

# Dog Owners | Chuckit! Color Assortment (`/clh`)

From `SURVEY-CLH_Color-7.17.26.docx`. US dog owners, n=800, any device.

- **Samples (S0 / `hSAMPLE`):** TARGET 1 Gen pop n=400 (1), TARGET 2 Chuckit! buyers n=400 (2). Assigned after QC1.
- **Order (`CLH_PHASE`):** `sequential` (default): Gen pop first; the buyer sample opens automatically once Gen pop reaches 400, and from then on non-buyers end at S5a. `genpop` = Gen pop only, `buyers` = buyers only, `parallel` = both open (Gen pop preferred).
- **Quotas:** Gen pop 100 per Census region with 18-44 M 24 / F 36 and 45+ M 16 / F 24. Buyers 100 per region, at least 15 per age × gender cell (each cell capped at 55 so the other three can reach 15). "Other, non-binary" counts only toward the region. Override any cap with `CLH_CAP_<CELL>` (e.g. `CLH_CAP_GP_WEST_YF=30`).
- **Terminates:** S1 no dog, S3 not involved, S6a none, D3 under 18, D4 under $55k, QC1 not "Somewhat disagree" (quality).
- **Colors:** blocks C1 Gray, C2 Cream, C3 Navy, C4 Pink, C5 Burgundy, C6 Black in random order (`hCOLORORDER`, `hPOS_C1..6`); data columns always use the questionnaire codes. Images in `static/clh/` come from the questionnaire.
- **Autocodes:** S5b, D1b, P0, DD3b (multi-dog: all groups), L1b, L5b, L6b (Non-fans include codes 6 and 7).
- **Flags:** speeder (<180 s), all six C grids straight-lined, bought Chuckit! but not aware, gibberish open ends.

---

# The Human Trust Index (`/hti`)
*The Human Trust Index: Consumer and Corporate Confidence in an AI-Driven World.* US, online, any device.
Consumers 18+ n=2,000 (~15 min) and business decision-makers (BDMs) n=500 (~20 min). Runs on the main SurveyQ
service with `ONLY_SURVEY=hti`, so `/` opens the survey and `/admin` its dashboard.

- **Segments (`hSEGMENT`):** BDM = S4 employed full-time or self-employed, S6 50+ employees, S7 manager or above,
  S8 involved in technology/AI decisions. BDMs answer the consumer core (A–E), then Section F, then G and demographics.
- **Quotas:** `consumer` 2,000 and `bdm` 500 (override with `HTI_CAP_CONSUMER`, `HTI_CAP_BDM`), checked after the
  screener and again at submission; total `HTI_QUOTA` 2,500. Age, gender, region, income (consumers) and company size,
  industry (BDMs) are monitor cells on the dashboard; give any of them a cap with `HTI_CAP_<CELL>` (e.g. `HTI_CAP_CON_AGE1=700`).
- **Terminates:** S1 under 18, S3 outside the US, S5 market research/advertising or journalism/media.
  C1 attention row not "Strongly disagree" → `quality`. S5 = works in AI is kept and flagged.
- **MaxDiff G1:** 12 items, 9 screens of 4, each item 3 times, no pair twice. Items relabelled per respondent (`hMD_PERM`),
  screens and positions shuffled. Data: `g1_<n>_items`, `g1_<n>_best`, `g1_<n>_worst`; counts `g1_score_<item>` (−3..+3).
- **Index scores (completes, 0–100):** `hti_ai_trust` (C1 1–4, 6R, 7R, mean of C2), `hti_corp_trust` (mean of D1, D2 1–5, 6R, 7R),
  `hti_control` (E2), `hti_outlook` (G2 row 6, G3 reversed), `hti_index` = 35/35/15/15 weighted. `cci_index` for BDMs whose
  organization uses AI (F3, F8 with 4R, 5R). `f11_pct` = F11 × 10 and `hti_corp_truster` (corp ≥ 62.5) give the Trust Gap.
  "Don't know" (99) is left out of every average.
- **Flags:** speeder (< 360 s consumers, < 480 s BDMs), straight-lining C1/D2/E1, gibberish B6/D6/G5, B6 = G5, works in AI.
- **Settings:** `HTI_QUOTA`, `HTI_REDIRECT_COMPLETE|TERMINATE|OVERQUOTA|QUALITY` ({rid}), `HTI_REQUIRE_RID=1`, `HTI_SHOW_REASON=0`.

---

# HVAC Homeowner Survey (`/hvac`)
Programmed from the *HVAC Homeowner Survey Questionnaire* doc (2026-12-15). US single-family detached homeowners, 30+, living in
the home, home 3+ years old, primary decision maker for home improvement. n=200 (`HVAC_QUOTA`), ~10 min, any device, no conjoint/MaxDiff.
Runs on the main SurveyQ service next to HTI via `ALSO_SURVEYS=hvac` (adds surveys to an `ONLY_SURVEY` service; `/` still opens the first).

- Panel link: `https://<domain>/hvac?rid={panel_id}` · dashboard: `/admin/hvac` · data: **Download hvac_responses.csv**
- **Terminates:** S1 under 30, S3 non-US ZIP, S4 HVAC/trades, HVAC equipment, home improvement retail, MR/advertising, utility,
  S5 not detached, S6 renter, S7 not primary residence, S8 under 3 years or not sure, S9 shares equally / not primary.
  S12 not "Blue" → `quality`.
- **Quotas (server-enforced after S12 and at submission):** region and age/gender caps at target +10 completes
  (NE 44, MW 58, S 86, W 52; 30–44 66, 45–59 74, 60+ 90; male/female 110). Minimums of 50 air quality monitor users
  (S11a standalone or built-in) and 50 homes over 2,500 sq ft (S10) are held by capping `no_aqm` and `no_large` at 150.
  Override any cap with `HVAC_CAP_<CELL>` (e.g. `HVAC_CAP_NO_AQM=600` if n goes to 800).
- **Hidden:** hSTATE, hREGION (1 NE, 2 MW, 3 S, 4 W), hAGEBAND, hAQM_USER, hLARGE_HOME, hRECENT_REPLACE (C1 ≤ 5 yrs), quota_cells, `<q>_order`.
  Scales are coded 5 = most positive … 1. A1b and C6 are piped from A1 and C5 (top-2 box).
- **Flags:** speeder < 240 s, straight-lining A5/C5/D1, failed D1 attention row.
- **Settings:** `HVAC_QUOTA`, `HVAC_REDIRECT_COMPLETE|TERMINATE|OVERQUOTA|QUALITY` ({rid}), `HVAC_REQUIRE_RID=1`, `HVAC_SHOW_REASON=0`.

---

# WHMV contractor survey (`/whmv`)
Programmed from *SURVEY-WHMV-v2.3-12.21.26.docx*. US residential HVAC contractors, n=200 (`WHMV_QUOTA`), ~10 min, any device.
Runs on the main SurveyQ service, switched on with `WHMV_ENABLED=1`.

- Panel link: `https://<domain>/whmv?rid={panel_id}` · dashboard: `/admin/whmv` · data: **Download whmv_responses.csv**
- **Terminates:** Sc1 not residential, Sc2 mostly new builds, Sc4 almost never recommends.
- **Quota:** 50 per climate type, coded from D1a with the questionnaire's map (`d1b`); checked after Sc5 and at submission.
  Override with `WHMV_CAP_CLIMATE_1` … `_4`.
- **Routing:** `hsegment` 1 = Seller (C3 1-3), 2 = Non-seller (C3 4-5). S6 if C3=1, S8 if C3=3, Co4a-b if C3=2-5, S11b if S11a=1-8.
  S9b / N3b are asked of everyone in the segment (the questionnaire has no filter).
- **Ranking (S9d / N3d):** codes carry the source list (`a6`, `b11`, `c21`) because code 11 is used in both the a- and b-lists.
  `a6` is replaced by the specific b-items when any are picked. One barrier → rank 1 automatically; none → `98`; `_auto`=1 in both cases.
- **Hot spots (Co1-Co3):** the concept is live text with 18 elements. `co1` = elements marked (98 = None), `co1_e1..e18` = marks per element,
  `co1_spots` = element, word and position in % of the concept box.
- **Flags:** speeder (< 200 s), low-quality or repeated open ends.
- **Settings:** `WHMV_REDIRECT_COMPLETE|TERMINATE|OVERQUOTA|QUALITY` ({rid}), `WHMV_REQUIRE_RID=1`, `WHMV_SHOW_REASON=0`.
