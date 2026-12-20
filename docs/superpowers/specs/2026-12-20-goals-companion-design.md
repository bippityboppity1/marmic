# 2027 Goals Companion — design

Date: 2026-12-20 · Status: draft, awaiting approval

## Intent

A personal Android app with a home-screen widget that helps one person reach
three goals in 2027. A cartoon character based on the user lives in the app,
in the spirit of a Tamagotchi. It levels up as the user does the things that
move the goals, it changes through the day, and its world fills in as the year
goes. The widget is the main surface: it must change often enough that the user
keeps looking at it. The user's biggest stated risk is getting bored, so
visual change is a core requirement.

## The goals the app tracks

The user's actual amounts are private. They are entered on the phone during
first-run setup and never committed to this repository, which is public.

| Goal | Measure | Target | Logged |
|---|---|---|---|
| **Income** | Average monthly income over the last 12 months, from 3 sources (salary, rent, side business) | User-set monthly target | Once a month: the 3 amounts for the month just ended |
| **Side business (rental management)** | Business income received in the last 12 months; number of houses managed | User-set 12-month target; houses: no target, shown as a count | Monthly amount (with income); "new house signed" as an event |
| **Family** | Family moments (small experiences); big trips | 52 moments (1 a week); 2 trips | One tap per moment or trip |

- The business is seasonal. Its progress is shown against an **expected pace**
  for the time of year, built from last year's monthly amounts (entered at setup;
  optional, with an even spread as the fallback). The app says "ahead of pace" or
  "behind pace", never a red monthly number in the quiet months.
- At setup, the user also enters baseline monthly amounts for each income
  source, so the 12-month figures are complete from 1 January.
- **The weekly quest** resets every Monday at 00:00 local time: 1 family moment +
  2 business actions. A business action is one of:
  contact a possible owner, adjust prices on one house, or check one house
  against the market.
- Big business events, logged as such: **new house signed** (houses +1),
  **price rise accepted**.
- Family moments beyond 1 a week are bonuses, never required.

## What the user sees

### The character

- A cartoon of the user, drawn from a reference photo or description (hair,
  beard, glasses, skin tone, usual clothes). The reference photo is used only
  for drawing and is never stored in the repository or the app.
- Built from layered vector parts (body, head, hair, face, outfit, props), so
  any combination of level, time of day, mood and goal state can be drawn
  without new artwork for each state.
- **Levels change the character:** outfits and props unlock as XP grows (the
  first level-up should come within the first week or two). Proposed unlock path,
  to be tuned once the art exists:
  1. casual clothes, small balcony; 2. coffee cup and sunglasses;
  3. business polo and a ring of house keys; 4. terrace with a sea view;
  5. scooter; 6. blazer; 7. terrace with plants and string lights;
  8. a boat on the sea; 9. a watch; 10. villa terrace; 11. golden keys;
  12. "2027 complete" sunset celebration.
- **Goals change the world around it, independent of level:**
  - The skyline shows one small white house per managed house; houses signed
    in 2027 glow gold.
  - In a week with a family moment, the user's family members appear beside
    the character.
  - Each big trip adds a postcard to the wall.
- **Time of day changes the scene and the pose:**
  morning 06–12 (coffee, bright sky), afternoon 12–18 (working, phone or laptop),
  evening 18–22 (terrace, sunset), night 22–06 (asleep, moon and stars).
- **Mood comes from actions, never from money:**
  - energetic: the weekly quest is complete;
  - content: something logged in the last 7 days;
  - bored and droopy-eyed: nothing logged for 7+ days;
  - asleep: 22–06.

  It never dies, never gets sick, and is never sad because income is low or
  behind target.
- In the app the character moves: idle breathing and blinking, a reaction when
  tapped, and a celebration on level-up. The widget shows still pictures,
  because Android home-screen widgets can't animate.

### Home screen (app)

- The character's scene fills the top half.
- Below it: level and XP bar, days left in 2027, and 3 goal cards
  (income, business, family). Each card shows current value, target, and where
  the user started, so growth is visible.
- The weekly quest card has big log buttons.

### Logging

- Family moment: 1 tap, optional short note.
- Business action: 1 tap, then pick the type. At most 2 taps in total.
- From the widget, "+ Family" and "+ Business" log without opening the app.
  The business type is picked in a small dialog.
- Monthly income check-in: a form with the 3 sources. Salary and rent are
  prefilled with last month's amounts, so usually only the business amount is
  typed.
- Big events (new house, price rise accepted, trip) are in a "more" menu.
- Every logged event can be deleted from the history to fix a mistake.

### Level-up

A full-screen celebration shows the newly unlocked outfit, prop or scene, the
next level's reward, and a short animation.

### Year view

Every day of 2027 as a dot, in month rows. Colors mark family moments,
business actions, trips, and days with both. Empty stretches are easy to see.
Below the dots: the business-income pace chart and the trailing income line.

### Widget

- **Small:** close-up of the character (mood and time of day), days left, and a
  weekly quest ring.
- **Medium:** the character plus 3 slim goal bars.
- **Large:** the full scene (skyline, family, postcards), the goal bars, quest
  progress, and the 2 quick-log buttons.
- The widget updates at each time-of-day change, at midnight (days left), and
  right after every log.

### Reminders

These can be switched off in settings.

- Sunday at 19:00, only if the weekly quest isn't complete.
- On the 1st of each month at 10:00: the income check-in.

## Rules

### XP and levels

XP is **derived from the event log**, never stored as a running total, so
deleting an event corrects everything. Values are constants, tuned after a few
weeks of real use.

| Event | XP |
|---|---|
| Family moment | 50 (25 for the 2nd and later moments in the same week) |
| Big trip | 300 |
| Business action | 30 |
| New house signed | 250 |
| Price rise accepted | 150 |
| Monthly income check-in | 40 |
| Weekly quest completed | 100 |
| Income milestone (each +€100 of the highest 12-month average reached so far) | 100 |

- Income milestones count the **highest** average ever reached, so seasonal dips
  never take XP away.
- Level thresholds (cumulative XP): L2 200 · L3 500 · L4 900 · L5 1,400 ·
  L6 2,000 · L7 2,800 · L8 3,800 · L9 5,000 · L10 6,500 · L11 8,300 ·
  L12 10,500.
- A year on pace earns about 12,000 XP, which reaches L12 in late autumn.

### Calendar

- Weeks run Monday–Sunday in the phone's time zone.
- "Days left" counts to 31 December 2027, 23:59.
- After the year ends, the app shows a "2027 complete" summary. Planning for
  2028 is out of scope.

## Approaches considered

1. **Claude widget, with the data in a Google Sheet** (rejected). It was fast,
   but Claude widgets don't allow a person as a character and allow only small,
   flat character changes. That can't deliver the core idea.
2. **Web app in a native wrapper (Capacitor) with a native widget** (rejected).
   Its main benefit was letting friends on any phone use it, and sharing with
   friends was dropped. The widget would need native code anyway.
3. **Native Android app** (chosen). Full freedom for the character and its
   animation, a widget that updates instantly, no accounts, works offline.
4. **AI-generated character pictures** (rejected, as the art method). They can't
   stay consistent across dozens of combined states. Layered vector parts can.

## Technical decisions (builder's calls, open to change)

- **Language and libraries:** Kotlin, Jetpack Compose (Material 3) for the app;
  Jetpack Glance for the widget; Room for the event log; DataStore for settings;
  WorkManager for widget refreshes and reminders. minSdk 26.
- **Character in the widget:** the character is drawn with Compose Canvas
  drawing code. The same code renders it to a bitmap for the widget, sized
  within RemoteViews bitmap limits.
- **Data:** on the phone only. Android Auto Backup keeps it in the user's
  Google account backup. That only works with the phone's Google backup on,
  so setup checks for it and says so. A CSV export can be shared through the
  share sheet, for example to Drive or Sheets.
- **Delivery:** GitHub Actions builds a signed APK and publishes it as a release
  asset. The signing key is fixed and kept as a repository secret, so each new
  version installs over the old one without losing data. The user installs from
  the release link.
- **Testing:**
  - unit tests for metrics, pace, XP, levels, mood, time of day and weeks;
  - screenshot tests of character states and widget sizes, reviewed visually;
  - a manual check on the user's phone for each release.

## Privacy

This repository is public. It never contains the user's amounts, employer,
family members' names or reference photos. Personal values exist only on the
phone. The character's drawing code is visible to anyone while the repository
stays public.

## Goals, non-goals, anti-goals

- **Goals:**
  - a character the user enjoys checking;
  - logging in 1–2 taps;
  - a widget that looks different every week;
  - progress shown honestly against the starting point.
- **Non-goals:**
  - sharing or friends;
  - multiple users;
  - accounts or a server;
  - iPhone;
  - Play Store release;
  - planning for 2028.
- **Anti-goals:** each of these counts as failure even if the app works.
  - Guilt mechanics: death, sickness, or sadness about money.
  - Logging that takes more than 2 taps for the common actions.
  - A widget that looks the same all week.
  - Personal data in the public repository.

## Left to the builder

- Final art style and palette.
- Exact widget layouts.
- Animation details.
- XP and threshold tuning.
- The order of level unlocks.
- The app's name. The working title is "Level 27".
