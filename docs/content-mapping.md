# iSpeak website: mapping the current content to the new structure

_Draft, 2 Dec 2026. Built from the pages of www.ispeak.com.sg that search engines have indexed. This session could not open the live site, so the About Us, FAQ and full homepage copy are still unseen. Check this against the live site or a WordPress export before launch._

## 1. What the current site has

The site runs on WordPress. It is served under **two URL trees at once**, `/wp/...` and root `/...`, so most pages exist twice.

| Current page | URL(s) | Key content found |
|---|---|---|
| Home | `/wp/` | "Let's learn Korean with us!"; "basic to master Korean Language courses conducted by experienced native Korean teachers"; free trial lesson; $50 off for new sign-ups; classroom and online classes |
| Home (2018, old copy) | `/wp/home-2018/` | "Founded by native Korean teachers with years of experience teaching in established institutions such as NUS, NEX and Korean Tour Organization" |
| About Us | in the menu, content not indexed | unknown |
| Standard Courses | `/wp/standard-courses/`, `/standard-courses/` | Basic 1–5 $290 (10 × 1.5 h); Pre-Intermediate $300; Intermediate $320; Pre-Advanced $340; Basic 1 classroom Sat 11:00–12:30, online Thu 11:00–12:30; ages 12+; $50 off for new sign-ups |
| Special Courses | `/wp/special-courses/`, `/special-courses/` | TOPIK prep $200 (5 × 2 h, plus $30 textbook); Grammar Revision $270 (10 sessions); Korean for Travelers (two conflicting versions: $150 for 6 × 1.5 h online, or $40 for 4 × 50 min); Korean for Teenagers $99 (4 × 1.5 h); school-holiday course; "Customised Corporate Courses"; $10 off each when you bring a friend |
| Private Lesson | `/wp/private-lesson/` | 1-to-1 or small group, from $65/h by group size; lessons of 1, 1.5 or 2 h; classroom or Zoom; weekdays 2–6 pm |
| Free Trial Lesson | `/wp/free-trial-lesson/` | trial lesson sign-up |
| Registration | `/wp/registration/` | form for a chosen time slot, automatic acknowledgement email; placement test mentioned |
| FAQ | `/wp/faq/` | Basic 1 listed at $290 for **8 × 2 h** plus $50 textbook (contradicts the Standard Courses page) |
| Contact Us | `/wp/contact-us/` | contactus@ispeak.com.sg · +65 9117 5805 · make an appointment before visiting · **two different addresses**: 111 Somerset Rd #12-22 and 1 North Bridge Rd #15-09 High Street Centre |
| Terms and Conditions | `/wp/terms-and-conditions/`, `/terms-and-conditions/` | policies, not yet read in full |
| Events | `/wp/events/celebrate-lunar-new-year-2018/`, `/wp/events/movie-night-201809/` | 2018 student events, marked "[Past]" |

### Problems to fix in the move
1. **"Native Korean teachers", plural, appears throughout.** That contradicts the founder-led, one-teacher positioning, so every page needs rewriting, not just copying.
2. **Fees and lesson formats conflict** between pages: Basic 1 is 10 × 1.5 h on one page and 8 × 2 h plus a textbook fee on another, and Korean for Travelers has two versions.
3. **Two addresses**, and neither is the planned Orchard room.
4. **Duplicate URLs** (`/wp/` and root) and an old `home-2018` page split search ranking.
5. **Stale content:** events from 2018, and schedules dated across several years.
6. The **free trial lesson** conflicts with the new approach of a free 15-minute level check that screens out people who are only browsing.
7. The **class size** quoted on third-party listings is 6–13, while the new pitch is a small cap of about 6.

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
| Home `/wp/` | **Home** | Rewrite. Keep "classroom & online"; replace "native Korean teachers" with the founder; replace the free trial and $50 offer with *Book a level check* |
| Home 2018 (NUS / NEX / Korean Tour Organization) | **Meet Your Teacher**, credentials | Reuse the institutional track record **only where it is the founder's own**; add the degree, teaching licence, and university, polytechnic and corporate teaching |
| About Us | **Meet Your Teacher** | Merge. Centre history becomes one paragraph in the founder's story |
| Standard Courses: Basic 1–5, Pre-Int, Int, Pre-Adv | **Courses → Group Classes** (pathway table) and **Schedule & Fees** (dates, prices) | Split. Course descriptions and outcomes go on the course page; timetable and fees go only on Schedule & Fees, so they're kept in one place |
| Standard Courses: ages 12+ | **Group Classes** / **Teen Classes** | Group classes become adults only; ages 12–17 go to Teen Classes |
| Special Courses: TOPIK prep | **Courses → TOPIK Preparation** | Keep, and expand: TOPIK I/II tracks, exam dates, mock tests, results |
| Special Courses: Korean for Teenagers, school-holiday course | **Courses → Teen Classes** | Merge into one Saturday / holiday teen offer |
| Special Courses: Grammar Revision | **Group Classes**, listed as a "bridge / revision" module between levels | Fold in, or drop if it rarely runs |
| Special Courses: Korean for Travelers | **Group Classes**, an "entry point" box ("Start here") | Keep as the short taster that feeds into Basic 1. Settle one format and price |
| Special Courses: Customised Corporate Courses | **Corporate Training** | Build out. Today it's one line; it needs a full page for HR and L&D buyers with an enquiry form |
| Private Lesson | **Courses → Private & Semi-Private** | Keep the formats and lengths; sell 10- and 20-hour packages; add "at your office"; review the weekday 2–6 pm restriction against the new timetable |
| Free Trial Lesson | **Book a Level Check** | Replace with the free 15-minute level check |
| Registration form | **Book a Level Check / Contact** and per-class WhatsApp buttons | Replace the form with pre-filled WhatsApp enquiries plus a booking link for the level check |
| Placement test | **Book a Level Check** | Merge (the level check *is* the placement test) |
| FAQ | **FAQ** | Rewrite: remove contradictory fees; add "Is this SkillsFuture-claimable? Not at the moment", missed classes and make-ups, online or in person, textbook, company pays |
| Contact Us | **Contact** | Keep the email and phone; show a single address that's easy to change. Until the room is confirmed, say "Orchard area, near Somerset MRT" |
| Terms and Conditions | **Schedule & Fees → Policies**, plus a footer link | Rewrite for the solo model: make-up lessons when the teacher is away, refunds, transfers, PayNow |
| Events (2018) | none | Drop. Redirect to Home |
| $50 new sign-up, $10 bring-a-friend | **Schedule & Fees** | Decide whether to keep them. The new plan rewards **continuing** students (returning-student rate, priority booking) rather than first sign-ups |

### Content the current site doesn't have (must be written)
- Founder biography, photos and an intro video (the most important new page)
- Student stories: 6–10 quotes with situation and level reached, for the homepage and one on each course page
- What you can do at each level ("order food and chat in Seoul") for the pathway table
- A full Corporate Training page and corporate case studies (with permission)
- Location tags on every course: `Orchard` · `Online` · `Your office`
- Make-up policy for when the teacher is ill or away
- The transition banner: "From [month], every iSpeak class is taught by [Name]"

## 4. Redirects (keep the domain and its search history)

Every old URL, in **both** the `/wp/` and root versions, should 301-redirect to its new home:

| Old | New |
|---|---|
| `/wp/`, `/wp/home-2018/` | `/` |
| `/wp/about-us/` (slug to confirm) | `/teacher/` |
| `/wp/standard-courses/`, `/standard-courses/` | `/courses/group-classes/` |
| `/wp/special-courses/`, `/special-courses/` | `/courses/` |
| `/wp/private-lesson/` | `/courses/private-lessons/` |
| `/wp/free-trial-lesson/`, `/wp/registration/` | `/contact/#level-check` |
| `/wp/faq/` | `/faq/` |
| `/wp/contact-us/` | `/contact/` |
| `/wp/terms-and-conditions/`, `/terms-and-conditions/` | `/schedule-fees/#policies` |
| `/wp/events/*` | `/` |
| any former teacher profile pages | `/teacher/` |

## 5. Decisions for you
1. **Level names:** keep the current *Basic 1–5 → Pre-Intermediate → Intermediate → Pre-Advanced → Advanced* (recommended, because current students already know where they are), or switch to the simpler *Beginner / Intermediate / TOPIK* from the outline.
2. **Correct fees and lesson format** for each level (10 × 1.5 h or 8 × 2 h? textbook included or extra?).
3. Keep or drop **Grammar Revision**, and settle on one **Korean for Travelers** format.
4. Keep the **$50 new sign-up** and **$10 bring-a-friend** offers, or replace them with continuing-student perks.
5. Do the **NUS / NEX / Korean Tour Organization** credentials belong to the founder personally? If not, they can't stay.

## 6. To complete the inventory
Not yet seen: About Us, the full FAQ, the full homepage and terms, and any pages search engines haven't indexed. Any of these fills the gap:
- Start a new session in the **"ispeak"** cloud environment (it allows ispeak.com.sg), which can crawl the live site and its WordPress REST API, or
- Attach a WordPress export (Tools → Export → All content, `.xml`).
