# iSpeak website: mapping the current content to the new structure

_Updated 2 Dec 2026. Built from the live site, read through the WordPress REST API: every published page and post on both installs (see 1.1), the main menu, the footer and the sitemaps. An earlier draft used search-engine snippets. Several "conflicts" it reported came from the old install, and they are corrected below._

## 1. What the current site has

### 1.1 Two separate WordPress sites are live on one domain

| | Current site | Old site |
|---|---|---|
| Where | `www.ispeak.com.sg/wp/...` | `www.ispeak.com.sg/...` (root) |
| Theme / age | Avada, built 2018, last edited Sep 2026 | SiteOrigin, built 2014, last edited Nov 2017 |
| Status | the real site; the bare domain `/` 301-redirects here | **still live and indexed**, listed in the root `sitemap.xml` |
| Content | current prices, the Somerset address | 2014–2017 prices, the old North Bridge Rd address, a page with two named teachers |

So the root URLs are **not** duplicates of `/wp/`. They are an outdated second site that search engines still send people to. That's where the earlier draft's "$200 TOPIK", "$99 teens", "$40 travelers", "8 × 2 h" and "High Street Centre" came from.

### 1.2 Current site (`/wp/`), page by page

**Menu:** About Us · Courses (Standard Courses, Special Courses, Private Lesson) · Registration (Free Trial Lesson, Placement Test) · FAQ · Contact Us.
**Footer:** Somerset address, phone, email; Facebook, Instagram, WhatsApp; a "Media mention" link to The Fun Empire's list of Korean schools; a sitemap whose "Home" link points to the **old 2018 homepage**; "© 2021".
**Floating WhatsApp button:** already on every page (to +65 9117 5805).

| Page | URL | Content |
|---|---|---|
| Home | `/wp/` (title "Home – 2021") | "iSpeak Korean Language School was founded by native Korean teachers with years of experience teaching in established institutions such as NUS, NEX and Korean Tour Organization". Three banners (Free Trial + "$50 discount for new sign-up", Special Courses, Standard Courses). "We offer both Classroom & Online Classes!" Three routes: *I'm new* → Standard Courses, *I've learned before* → Placement Test, *Just wanna try out* → Free Trial. "Upcoming": free trials 11 Oct and 1 Nov (Sun 3–4 pm, online); Basic 1 classroom Sat 14 Nov 2026 11:00–12:30, online Thu 12 Nov 2026 11:00–12:30; Special Course "Coming soon" |
| Home 2018 | `/wp/home-2018/` | Older homepage, still linked from the footer. "Small classes (min 6, max 14)", "8 mins from City Hall MRT, 5 mins from Clarke Quay MRT", "Customised Courses: Private / Corporate courses / Online lesson" (link is broken), Basic 1 evening and weekday-daytime slots from Feb–Mar 2021 |
| About Us | `/wp/about-us/` (2020) | "set up by professional native Korean teachers with years of experience teaching in NUS, NEX and Korean Tour Organization in 2014". "Our teachers are all native Koreans with a teaching certificate". Teaching approach: interactive, multimedia, humour, culture alongside language. "Our principle teacher is with years of experience teaching in … NUS and NUS Extension". "Small size class (min 4, max 10)". Location given as City Hall / Clarke Quay (the old address). **14 testimonials, Dec 2016 – Aug 2018**, one naming the teacher Stella Choi |
| Standard Courses | `/wp/standard-courses/` | Full level system (table below). Syllabus "closely aligned to TOPIK". Online students get the textbook and materials delivered free. "$50 discount for new sign up to any levels". "S$10 Discount Voucher" for referring a friend. Free placement test or one free trial lesson for Basic 2 and up. "suitable for anyone of ages 12 and up" |
| Special Courses | `/wp/special-courses/` (Jan 2026) | Four tabs, all "class starts when minimum 4 students register", $50 offer excluded: **TOPIK II Writing** (TOPIK II grade 4–5, 3+ years of study, 6 × 1.5 h online, Sun 1:30–3 pm, 16 Nov – 21 Dec **2025**, $250 incl. materials); **School Holiday Special** (ages 12+, 6 × 1.5 h online, Mon & Thu 10:30–12, 24 Nov – 11 Dec, $190); **Advanced level Review** (after Sogang 4A/4B, TOPIK 4–5 grammar + conversation, 8 × 2 h Mon 7:30–9:30 pm, April–June with no year, $320); **Korean for Travelers** (6 × 1.5 h online, Sun 2–3:30 pm or Mon 10:30–12, $150 incl. materials). All four "Register now" buttons are broken (`http://registration/`) |
| Private Lesson | `/wp/private-lesson/` (Dec 2024) | 1-to-1 or small group, any level Basic–Master, Standard syllabus plus topics of interest; 1, 1.5 or 2 h lessons; classroom or Zoom; **weekdays 2–6 pm** (other times by request). Terms of 6 lessons (9 h) or 8 lessons (12 h). Per hour, per student: **1:1 $65 · 1:2 $55 · 1:3 $40 · 1:4 $30** (e.g. 1:1 = $585 / $780 per term) |
| Registration | `/wp/registration/` | How Basic 1 and other-level sign-ups work (auto-acknowledgement, confirmation and payment details 5 days before start). "Basic 1: $290 $240 ($50 discount for new sign-up, excluding materials)". Form course list includes "Private Lesson (Mon–Fri) 10–6pm", which disagrees with the Private Lesson page (2–6 pm) |
| Free Trial Lesson | `/wp/free-trial-lesson/` | Monthly 1-hour online trial for beginners (11 Oct, 1 Nov, Sun 3–4 pm). "Waiver of Registration Fee if you sign up after the Trial lesson" plus $50 off Basic 1. Higher levels get one free trial lesson in a real class after a level check. Form with "Where did you hear about us?" |
| Placement Test | `/wp/placement-test/` (2020) | Free, about 30 min including an interview, by Zoom or phone. "$10 registration fee waiver + $50 discount" if you then register. Form asks how long and which textbook you studied, and preferred time |
| FAQ | `/wp/faq/` (Dec 2025) | **Fee table for all 32 terms** (matches Standard Courses: 10 weeks × 1.5 h; textbook/workbook **$60 extra** at the start of each book, $40 for Master 1). Payment: cash/cheque on site, bank transfer, PayNow (account and UEN are on the page). Placement test. Code of conduct (no recording or sharing lessons). Free trial. Make-up lessons "subject to availability". Certificate at **70 % attendance**, PDF by default. Promotions: $50 new sign-up (Standard Courses only, not combinable), $10 referral voucher |
| Contact Us | `/wp/contact-us/` (Jan 2026) | contactus@ispeak.com.sg · +65 9117 5805 · **111 Somerset Rd #12-22, Singapore 238164**, 2 min from Somerset MRT · hours **Mon–Fri 6–9:30 pm, Sat 10 am–6 pm**, closed on public and school holidays · "make an appointment before you drop by" · Facebook, Instagram · enquiry form (General, Registration, Free Trial, Make Up Lesson, Feedback, Event Registration) |
| Terms and Conditions | `/wp/terms-and-conditions/` (2020) | No class changes after the course starts (1 week's notice before). Class may be postponed up to 3 weeks if **fewer than 8** students. Class may skip one lesson per term if 90 % agree. Make-ups subject to availability. Certificate at 70 %. Vouchers: Standard Courses only, 12 months, not for cash. **No refunds**, not transferable. School may postpone or cancel lessons and "provide **relief teachers**". PDPA marketing consent. No recording or sharing |
| 4 thank-you pages | `/wp/thank-you/`, `/wp/free-trial-thank/`, `/wp/placement-test-thank/`, `/wp/registration-thank/` | Form confirmations ("The teacher in charge will contact you soon") |
| 2 event posts | `/wp/events/celebrate-lunar-new-year-2018/`, `/wp/events/movie-night-201809/` | Tteokguk and yutnori (2018); kimbap and the film *Sunny* (2018). Marked "[Past]". `/wp/events/` itself is a 404 |

**Level system (Standard Courses, every term 10 × 1.5 h, once a week):**

| Band | Terms | Textbook | Fee / term | Time to finish | Equivalent | Can-do (current copy) |
|---|---|---|---|---|---|---|
| Basic | 1–5 | Sogang 1A/1B | $290 | ~12 months | TOPIK 1 | greetings, buying, ordering; simple everyday sentences |
| Pre-Intermediate | 1–5 | Sogang 2A/2B | $300 | ~12 months | TOPIK 2 | speech that fits familiar social topics |
| Intermediate | 1–5 | Sogang 3A/3B | $320 | ~12 months | TOPIK 3 | transactions in public places, social relationships |
| Pre-Advanced | 1–6 | Sogang 4A/4B | $340 | ~15 months | TOPIK 4 | news, social issues, abstract topics |
| Advanced | 1–6 | Sogang 5A/5B | $360 | ~15 months | TOPIK 5 | professional work and research, formal vs informal |
| Master | 1–6 | Sogang 6 | $360 | ~15 months | TOPIK 6 | near-native professional fluency |

Only Basic 1 is scheduled publicly. Every other level says "Contact us for current schedule".

### 1.3 Old site (root URLs), still live

`/about-us/`, **`/about-us/our-teachers/`**, `/standard-courses/`, `/standard-courses/standard-courses-schedule/`, `/special-courses/`, `/special-courses/special-courses-schedule/`, `/korean-travelers/`, `/korean-teenager/`, `/korean-drama-fan/`, `/topik/`, `/private-tuition/`, `/registration/`, `/free-trial-lesson/`, `/faq/`, `/contact-us/`, `/terms-and-conditions/`, `/event-samulnori/`, `/free-trial-thank/`, `/registration-thank/` (the root `/` already redirects to `/wp/`).

All show the old **1 North Bridge Rd #15-09 High Street Centre** address and 2014–2017 prices. **Our Teachers** profiles two "Principal Teachers":
- **Ms Kim Ji Min**: teaching Korean in Singapore since 2007; NUS Extension, EDB, Korea Tourism Organization "and many other organizations"; Bachelor's in Business and a Post-graduate Diploma in Korean Language Education, Kyung Hee University (2005, 2007).
- **Ms Stella Choi**: Immigrant Culture Center (Korea), NUS and NUS Extension; Post-graduate Diploma in Korean Language Education, Seoul National University; Graduate Certificate for Korean Language Teaching to Foreigners, Ministry of Culture, Sports & Tourism.

### 1.4 Problems to fix in the move
1. **"Native Korean teachers", plural**, on Home, About Us, Home 2018, the old site and in the T&Cs ("relief teachers"). Every page needs rewriting around one teacher.
2. **The old site is still live.** People who find it see wrong prices, the wrong address and two teachers. It must come down, with every URL redirected.
3. **Class size is quoted four ways:** min 4 / max 10 (About Us), min 6 / max 14 (Home 2018), "minimum 8 students" to start (T&Cs), minimum 4 (Special Courses).
4. **Registration fee is unclear:** a $10 fee is "waived" on the trial and placement pages but never listed as a fee; special courses say "no registration fee".
5. **Private-lesson hours** are 2–6 pm on one page and 10 am–6 pm on the form.
6. **Stale content:** TOPIK dates from 2025, Advanced Review dates with no year, "© 2021", 2018 events, 2016–2018 testimonials, the City Hall / Clarke Quay directions on About Us.
7. **Broken links:** `/wp/standard-courses-schedule/` (Home "More info"), `/wp/customised-courses/` (Home 2018), `/wp/events/`, every "Register now" on Special Courses, FAQ links into the old site.
8. **Corporate training has no page at all**, only a dead link on the 2018 homepage.
9. The **free trial lesson** and the **free placement test** overlap; the new plan merges both into a free 15-minute level check.
10. **Opening hours** (weekday evenings and Saturday) don't match the classes actually running (Basic 1 at 11 am Thu and Sat) or the plan to add daytime retiree and office-hours corporate classes.

## 2. The new structure (agreed earlier)

```
Home  (includes student stories)
├── Meet Your Teacher
├── Courses
│   ├── Group Classes (the level pathway)
│   ├── Private & Semi-Private Lessons
│   ├── TOPIK Preparation
│   └── Teen Classes
├── Corporate Training
├── Schedule & Fees  (includes policies)
├── FAQ
└── Book a Level Check / Contact
```
Main navigation: Courses · Corporate · Schedule & Fees · Meet Your Teacher · FAQ · Contact, with a "Book a level check" button and a floating WhatsApp button on every page.

## 3. Mapping, old to new

| Current content | Goes to | Action |
|---|---|---|
| Home `/wp/` | **Home** | Rewrite. Keep "classroom & online" and the three routes (*new / learned before / just curious*), but point all three at the level check or Group Classes. Replace "founded by native Korean teachers" with the founder. Drop the trial and $50 banners |
| Home 2018 | none | Drop; redirect. Remove from the footer |
| About Us: history (2014), teaching approach, culture | **Meet Your Teacher** | Merge. Keep the approach paragraphs (interaction, humour, culture) in the founder's voice; history becomes one line |
| About Us + old Our Teachers: credentials | **Meet Your Teacher**, credentials | Use **only the founder's own** profile (see decision 3). Keep the institutions the founder personally taught at (NUS, NEX, EDB, KTO…), degree, diploma and licence; add university, polytechnic and corporate teaching |
| About Us: 14 testimonials | **Home** and course pages | Keep the ones about the founder (with first name and month/year); ask 6–10 current students for new ones. Drop quotes that praise "the teachers" in the plural or name someone else |
| Standard Courses: band descriptions, can-do lines, Sogang books, TOPIK equivalents | **Courses → Group Classes** (pathway table, all six bands to Master) | Keep; rewrite the can-do lines in plain language ("order food and chat in Seoul") |
| Standard Courses + FAQ: fees, textbook charges, schedule | **Schedule & Fees** only | Move here and keep in one place, so prices can't drift apart again |
| Standard Courses: "ages 12 and up" | **Group Classes** / **Teen Classes** | Group classes become adults only; ages 12–17 go to Teen Classes |
| Special: TOPIK II Writing | **Courses → TOPIK Preparation** | Keep and expand: TOPIK I and II tracks, upcoming exam dates, mock tests, results |
| Special: School Holiday Special | **Courses → Teen Classes** | Becomes the teen holiday intensive |
| Special: Advanced level Review | **Group Classes**, a "bridge / revision" module for Pre-Adv and Advanced students | Keep if it runs; it suits the long-term students the solo model wants to keep |
| Special: Korean for Travelers | **Group Classes**, "Start here" box | Keep as the short taster that feeds into Basic 1 ($150, 6 × 1.5 h online) |
| Private Lesson | **Courses → Private & Semi-Private** | Keep the price ladder and the 9 h / 12 h terms; add 20-hour packages and "at your office"; settle the hours (decision 6) |
| Free Trial Lesson + Placement Test + Registration | **Book a Level Check / Contact** | Replace with the free 15-minute level check (Zoom or phone, as now) and pre-filled WhatsApp buttons per class. Keep the useful placement question: "how long and which textbook have you studied?" |
| 4 thank-you pages | one confirmation page | Merge |
| FAQ | **FAQ** | Keep: payment methods, make-ups, certificate (70 %, PDF), code of conduct, online materials delivered free. Add: "Who teaches my class?", "Is this SkillsFuture-claimable? Not at the moment", "Can my company pay?", "Online or in person?". Move the fee table to Schedule & Fees |
| Contact Us | **Contact** | Keep email, phone, Facebook, Instagram, WhatsApp. Show one address that is easy to change; until the Orchard room is confirmed say "Orchard area, near Somerset MRT". Opening hours become "by appointment" plus class times |
| Terms and Conditions | **Schedule & Fees → Policies**, plus a footer link | Rewrite for one teacher: remove "relief teachers"; say what happens when the teacher is ill or away (rescheduled lesson added at the end of the term); one minimum class size; keep no-recording, PDPA consent, 12-month voucher expiry; review the strict no-refund rule |
| Promotions ($50 new sign-up, $10 referral, $10 registration-fee waiver) | **Schedule & Fees** | Decision 5 |
| Footer media mention (The Fun Empire) | footer or Home "As featured in" | Keep if the listing still describes iSpeak correctly |
| Events (2018) | none | Drop; redirect to Home. Culture events can come back later as a "Student community" section |
| Old site (all root URLs) | see 4 | Take the old install offline and 301 every URL |

### Content the current site doesn't have (must be written)
- Founder biography, photos and an intro video (the most important new page)
- New student stories: 6–10 quotes with situation and level reached
- A full **Corporate Training** page for HR and L&D buyers, with formats, past clients (with permission) and an enquiry form
- Teen Classes page (Saturday term + holiday intensive)
- Location tags on every course: `Orchard` · `Online` · `Your office`
- A timetable built around the solo model: retiree daytime groups, corporate office-hours slots, evening and Saturday adult classes
- The transition banner: "From [month], every iSpeak class is taught by [Name]"

## 4. Redirects (keep the domain and its search history)

Every URL on **both** installs should 301-redirect to its new home:

| Old | New |
|---|---|
| `/wp/`, `/wp/home-2018/` | `/` |
| `/wp/about-us/`, `/about-us/`, `/about-us/our-teachers/` | `/teacher/` |
| `/wp/standard-courses/`, `/standard-courses/`, `/standard-courses/standard-courses-schedule/`, `/wp/standard-courses-schedule/` | `/courses/group-classes/` |
| `/wp/special-courses/`, `/special-courses/`, `/special-courses/special-courses-schedule/` | `/courses/` |
| `/topik/` | `/courses/topik/` |
| `/korean-teenager/` | `/courses/teens/` |
| `/korean-travelers/`, `/korean-drama-fan/` | `/courses/group-classes/#start-here` |
| `/wp/private-lesson/`, `/private-tuition/` | `/courses/private-lessons/` |
| `/wp/customised-courses/` | `/corporate/` |
| `/wp/free-trial-lesson/`, `/free-trial-lesson/`, `/wp/placement-test/`, `/wp/registration/`, `/registration/` | `/contact/#level-check` |
| all thank-you pages (`/wp/*-thank/`, `/wp/thank-you/`, `/free-trial-thank/`, `/registration-thank/`) | `/contact/` |
| `/wp/faq/`, `/faq/` | `/faq/` |
| `/wp/contact-us/`, `/contact-us/` | `/contact/` |
| `/wp/terms-and-conditions/`, `/terms-and-conditions/` | `/schedule-fees/#policies` |
| `/wp/events/*`, `/event-samulnori/` | `/` |

Also replace the hand-made root `sitemap.xml` (it lists the old site) with one generated for the new site, and submit it in Google Search Console.

## 5. Decisions for you
1. **Level names.** The current system runs Basic → Pre-Intermediate → Intermediate → Pre-Advanced → Advanced → **Master** (32 terms, Sogang 1–6, TOPIK 1–6). Recommended: keep it, since current students know their level by these names.
2. **Fees.** The earlier "fee conflict" came from the old site; the current pages agree ($290–$360 per 10 × 1.5 h term, plus $60 per textbook). Do these prices stand for the new site, and should the textbook stay a separate charge or be built into the fee?
3. **Whose profile goes on Meet Your Teacher?** The old site profiles Ms Kim Ji Min and Ms Stella Choi as principal teachers. Which one is the founder who will teach every class, or is it someone else? Only that person's credentials and the testimonials about them can stay.
4. **Special courses.** Which still run: TOPIK II Writing, School Holiday Special, Advanced level Review, Korean for Travelers?
5. **Offers.** Keep the $50 new sign-up, $10 referral and $10 registration-fee waiver, or replace them with continuing-student perks (returning-student rate, priority booking)? Is there actually a $10 registration fee?
6. **Private lesson hours and class sizes.** Which hours can you offer private lessons in the new timetable, and what is the real minimum to start a group and maximum per class?
7. **The old site.** Can you (or whoever hosts the domain) remove the old root install? The redirects in section 4 need access to the hosting or the `.htaccess` file.
