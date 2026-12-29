# Build Plan

**Status: 🟡 waiting for Kel's approval (written 2026-12-28).** No site code gets written until Kel says yes.
Decisions live in `BLUEPRINT.md`; rules live in `CLAUDE.md`. This file only covers how and in what order we build.

## The goal

**One thing the site must do: get people to book a call.** That's why Let's Talk is built early, not last.

## Checked against the Brief

| Brief answer | How the build serves it |
|---|---|
| **For** local and small businesses first | Services and Let's Talk come before the portfolio pages |
| **Feel:** undeniable, effortless, curious | Real work, one entrance moment, fast pages |
| **Must do:** book a call | Header button on every page, and every page ends by pointing there |
| **Different:** both sides of the brain | Case studies show the thinking and the work |
| **Not** blocky, loud, try-hard, or fake | The approved final design is the standard; no stock, no invented claims |

## Every page and its address

| Page | Address |
|---|---|
| Home (the nucleus) | `/` |
| Services | `/services` |
| Campaigns | `/campaigns` |
| PlayStation · Tayst | `/campaigns/playstation` · `/campaigns/tayst` |
| The Fun | `/the-fun` |
| Dove · Taco Bell · Movie posters | `/the-fun/dove` · `/the-fun/taco-bell` · `/the-fun/movie-posters` |
| The Individual | `/the-individual` |
| Let's Talk | `/lets-talk` (inquiry tab: `/lets-talk#inquiry`) |
| **Privacy (new, needs Kel's OK)** | `/privacy`, a small footer link |
| Page not found | `/404` |

**Why a privacy page:** the form collects names and emails, and California law asks commercial sites that do that to post a privacy policy. It would be short and in plain English. Claude drafts it, Kel approves it. _(Not legal advice.)_

**Search text still to write:** the three pieces in The Fun, Privacy, and Page not found. Claude drafts, Kel approves.

## The order

| Step | What gets built | Done when |
|---|---|---|
| **Design first** (added 2026-12-28, Kel) | The finished look: pick a direction, then finish every page in it on the sketch | Kel approves every page's final look on phone and desktop |
| **0. Setup** | Node.js, Astro, fonts saved with the site, colors and type sizes, images resized for the web | An empty page runs on Kel's Mac with the right fonts and colors |
| **1. Nucleus** | Home, the entrance moment, top row, page card, Back and Close | Every node opens a real address in place, and works with scripts off |
| **2. Let's Talk + Services** | Both tabs, the form's checks, How I work, all four services, Boiler Room clips | Someone can go from Home to booking in two clicks |
| **3. Campaigns** | PlayStation, Tayst, carousels, expandable pictures | Every piece is captioned, credited, labeled spec, and opens full screen |
| **4. The Fun** | The shelf, Dove, Taco Bell, posters | Same checks as Campaigns |
| **5. The Individual + Privacy** | Kel's write-up, headshot, privacy page | The words match the approved copy exactly |
| **6. Search and share** | Titles, descriptions, share card, site map | Every page has its own, and the card shows correctly |
| **7. Final review** | Everything in the checklist below | Report to Kel, then **stop** |

**After each step:** screenshots on phone and desktop, Kel looks, then a save on GitHub.

## How it's put together

- **Words and work live in simple content files**, separate from the design. Adding a campaign means adding files, not rebuilding a page.
- **The nucleus stays put** while pages open over it. If scripts fail, each address still opens as a normal page.
- **The final design is the reference, not the code.** It's rebuilt cleanly; the sketch's test options don't come along.
- **Your email and phone stay out of the public code** and are added at go-live.
- **The form and Calendly use clear stand-ins** until go-live. Nothing is sent before then.
- **Calendly and YouTube load only when needed,** so they don't slow down the first page.

## How it's tested

**Automatic checks, every step:** no broken links · every page has a title, description, one main heading, and picture descriptions · copy matches the approved text · no placeholders · text contrast.

**By hand, every step:** real clicks and taps at 320, 375, 768, and 1280+ wide · keyboard only · reduce motion on · Safari and Chrome.

**Speed goal:** the main content shows within 2.5 seconds on a phone.

**Final review:** the full checklist in `CLAUDE.md` §6 · fresh reviewer who hasn't seen the project · Kel's thumb test · VoiceOver on an iPhone · a last look at color and motion.

## Going live (only on Kel's separate yes)

Kel creates the accounts and buys kelatta.com; Claude walks through each step. During the quiet week, the site asks Google not to list it. That comes off at the public launch.

## What Claude needs from Kel

| What | Needed by | If it's late |
|---|---|---|
| Yes to this plan | Before anything | Nothing starts |
| Yes to installing Node.js | Step 0 | Nothing starts |
| Headshot | Step 5 | A stand-in holds the spot; can't launch without it |
| Business email and phone | Go-live | Can't launch without the email |
| Calendly link | Go-live | Can't launch without it |
| Start times for the three Boiler Room clips | Step 2 | Clips start at the beginning |
| Yes to the privacy page | Step 5 | Decide before launch |
