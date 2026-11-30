# Family purity calendar: product and technical spec

Version 0.1 (draft), 30 November 2026

**Status:** nothing is built yet. The halachic rules below are a working draft and **must be reviewed by a rav or yoetzet halacha before anyone relies on the app**.

Labels used in this document:

- **[Decided]**: settled in planning.
- **[Proposed]**: filled in to complete the spec; change freely.
- **[Rav]**: needs halachic review (collected in section 14).

## 1. Purpose

An app that helps Jewish users track the monthly cycle of *taharat hamishpacha*: period onsets, hefsek taharah, the seven clean days, mikveh night, and the upcoming days of separation (*vestot*).

It is a record-keeping and calculation aid. It does not give halachic rulings.

## 2. Decisions

| Topic | Decision | Label |
|---|---|---|
| Audience | Other people, not only one household | [Decided] |
| Platform | Installable web app (PWA) that works offline | [Decided] |
| Data | Stays on each person's own device; no accounts | [Decided] |
| Customs | Every disputed rule is adjustable | [Decided] |
| Language | English only | [Decided] |
| Reminders | None | [Decided] |
| Scope | The full monthly cycle | [Decided] |
| Meaning of "full cycle" | Onset, hefsek, clean days, mikveh, vestot. Pregnancy, nursing, postpartum and fixed cycles are not calculated | [Proposed] |
| Community | Ashkenazic. Settings stay adjustable | [Decided] |
| Other community presets | None | [Proposed] |
| Spouse access and syncing | Left open for later. Version 1 has no syncing | [Decided] |

## 3. Scope

**In version 1**

- First-time setup of customs, with an optional PIN
- Recording period onsets, hefsek taharah, clean-day restarts and immersion
- Calendar with Hebrew and secular dates, each marked day explained
- History that can be edited and deleted
- Backup and restore
- Offline use after the first visit

**Not in version 1**

- Reminders or notifications of any kind
- Accounts, servers that hold user data, syncing, analytics
- Calculating *veset kavua* (fixed cycles), *veset hadilug* or other pattern-based vestot
- Rules for pregnancy, nursing, after birth, medication or menopause (the app pauses instead, see 6.8)
- Location, sunrise and sunset times (the user says whether it was day or night)
- Reviewing questions about stains or checks
- Printable calendar

## 4. Terms

| Term | Meaning in this app |
|---|---|
| Onah | Half of a halachic day: **night** (sunset to sunrise) or **day** (sunrise to sunset) |
| Hebrew date | Begins at sunset, so its night onah comes before its day onah |
| Onset | The start of a period |
| Veset (plural vestot) | An onah of separation because a period may be expected |
| Veset hachodesh | Based on the Hebrew day of the month |
| Onah beinonit | Based on the 30th day |
| Haflagah | Based on the interval between periods |
| Ohr Zarua | The practice of also observing the onah before a veset |
| Hefsek taharah | The check that ends the period and allows the clean days to begin |
| Shiva nekiyim | The seven clean days |

## 5. Dates and onot

### 5.1 Entering a moment

The user picks a secular date and one of:

| Choice | Hebrew date recorded | Onah |
|---|---|---|
| Before sunrise | The one matching that secular date's daytime | Night |
| During the day (sunrise to sunset) | The one matching that secular date's daytime | Day |
| After sunset | The **next** Hebrew date | Night |

- The form shows the resulting Hebrew date and onah before saving.
- "Close to sunset or sunrise, not sure" shows an "ask your rav" notice and does not save an onah until the user picks one. **[Rav]**
- Future onsets cannot be recorded.

### 5.2 Internal representation

- Each Hebrew date is also held as an absolute day number, so all counting is whole-number arithmetic.
- Never derive dates from timestamps or the device time zone. Store calendar dates as `YYYY-MM-DD`.
- All counts are **inclusive**: the starting day is day 1.

### 5.3 Today

The app cannot know whether sunset has passed. "Today" views show the secular date with both relevant onot: that date's day, and the night that begins that evening.

## 6. Calculation rules

All rules in this section are **[Rav]**.

### 6.1 Veset hachodesh

- The same day of the month in the following Hebrew month, in the same onah as the onset.
- "Following month" is the next month in the calendar. In a leap year, Shevat → Adar I → Adar II → Nisan.
- If the onset was on the 30th and the following month has 29 days, apply the setting `missing30`.

### 6.2 Onah beinonit

- Day 30 counting the onset as day 1 (onset + 29 days), in the same onah as the onset.
- `beinonitSpan = full` marks both onot of that Hebrew date.
- `beinonitDay31 = on` also marks day 31, with the same span.
- Counted from the most recent onset only.

### 6.3 Haflagah

- Interval = (latest onset day number − previous onset day number) + 1.
- The veset is day *interval* counting from the latest onset (latest + interval − 1), in the latest onset's onah.
- Needs two onsets with no gap or pause between them (6.7, 6.8). Until then the app says why no haflagah is shown.
- Counted in days. Counting in onot is not supported in version 1.

### 6.4 Longer intervals not yet uprooted

When `keepLongerHaflagah = on`, keep a list of active intervals. Process intervals oldest first:

1. Remove every active interval **shorter** than the new one (its day passed without a period).
2. Add the new interval.

Each active interval produces a veset counted from the latest onset. Once its day passes with no period, it is removed by rule 1 when the next interval is recorded.

Example: intervals 30 then 25 leave {30, 25} active. A following interval of 28 leaves {30, 28}.

When the setting is off, only the latest interval is used.

### 6.5 Ohr Zarua

When on, also mark the onah immediately before each veset onah (6.1 to 6.4):

- Before a day onah on Hebrew date H: the night onah of H.
- Before a night onah on H: the day onah of H − 1.

With a full 24-hour onah beinonit, the extra onah is the one before the onset's matching onah. If that is already marked, nothing is added.

### 6.6 Combining results

- Vestot falling on the same onah are shown once, listing every reason.
- A veset hachodesh from an earlier onset stays until its date passes, even if a newer onset has been recorded. Onah beinonit and haflagah restart from the latest onset. **[Rav]**
- Results are always recalculated from history and settings, never stored.

### 6.7 Gaps

An onset can be marked "I may have missed one before this". No interval is calculated across that point, and longer intervals from before it are dropped. The app says so and suggests asking a rav.

### 6.8 Pause

The user can pause calculations (pregnancy, nursing, after birth, medication, menopause or other).

- No new vestot are generated, and the calendar shows a banner: "Calculations are paused. Different rules may apply. Ask your rav."
- History is kept.
- After resuming, intervals are not calculated across the pause.

### 6.9 Possible fixed cycle

Show a notice, never a calculated veset, when the last three onsets share any of: the same Hebrew day of the month, or the same interval between them (which takes four onsets), in the same onah. Text: "Your history may show a pattern. Please ask your rav whether you have a fixed veset."

This detection is deliberately rough and does not decide whether a fixed veset exists.

### 6.10 Hefsek taharah

- Earliest day = onset day counted as day 1, then day `hefsekMinDay`.
- The app shows "Hefsek possible from [date], before sunset".
- The user records the date it was done. A date earlier than the minimum shows a warning and asks for confirmation. It is not blocked, because a rav may have ruled otherwise.

### 6.11 Seven clean days

- Day 1 is the Hebrew date after the hefsek; day 7 is hefsek + 7.
- The app shows "Day N of 7". Optionally, the user can tick the checks done each day.
- **Restart:** the user records a new hefsek. The earlier attempt stays in history marked as restarted, and the count begins again.
- The app never decides on its own that a count is broken or complete in the halachic sense. A missed tick only shows as unticked.

### 6.12 Mikveh night

- The night after day 7, which is the night onah of Hebrew date hefsek + 8.
- Display it in plain words, for example "Monday evening, 23 November (14 Kislev)".
- Show an "ask your rav about timing" notice when that night is Friday night, the night after Shabbat, Yom Tov, the night after Yom Tov, Yom Kippur or Tisha B'Av. **Never move the date automatically.**
- Holiday detection needs the setting `location = Israel | Diaspora`.
- The user can record the date of immersion, which closes the cycle. It may differ from the expected night.

## 7. Settings

The app is for Ashkenazic practice. Setup prefills `hefsekMinDay = 5`, labelled as the Ashkenazic default, and the user confirms or changes it. Every other halachic setting requires an explicit choice and is **not preselected** until a rav or yoetzet halacha has confirmed the Ashkenazic default for it **[Rav]**. Each has a short explanation and "If unsure, ask your rav."

| Key | Question | Options | Rule |
|---|---|---|---|
| `beinonitSpan` | How long is onah beinonit? | `same` onah / `full` 24 hours | 6.2 |
| `beinonitDay31` | Also observe day 31? | on / off | 6.2 |
| `ohrZarua` | Also observe the onah before? | on / off | 6.5 |
| `missing30` | Onset on the 30th, next month has no 30th | `none` / `nextFirst` (1st of the month after) / `day29` / `both` | 6.1 |
| `keepLongerHaflagah` | Keep longer intervals until uprooted? | on / off | 6.4 |
| `hefsekMinDay` | Earliest day for hefsek taharah | 4 / 5 / other (1 to 10) | 6.10 |
| `location` | Where do you keep Yom Tov? | Israel / Diaspora | 6.12 |

`hefsekMinDay` of 5 is common Ashkenazic practice; customs vary, and the app should say so. **[Rav]**

Changing a halachic setting recalculates everything and shows a summary of which upcoming dates were added or removed.

## 8. Screens

**8.1 Setup (first run)**
1. Welcome and disclaimer, which must be acknowledged
2. Customs (section 7)
3. Optional PIN
4. Install instructions for iPhone and Android
5. First onset, or "Skip"

**8.2 Home**
- Today's status, for example "Veset tonight: haflagah", "Clean day 3 of 7", or "Nothing marked today"
- The next three vestot
- One main button for the current step: "Record period", "Record hefsek", or "Record immersion"
- "Record period" is always reachable, since an onset can happen at any stage

**8.3 Calendar**
- Month grid; the user switches between secular and Hebrew months
- Each cell shows both dates
- Night and day onot are marked separately within a cell, with a note that a night onah begins the previous evening
- Marks use an icon or pattern as well as color
- Tapping a day lists every mark, the rule, the setting and the source entry, for example "Haflagah: 29 days, from onsets 4 Heshvan and 2 Kislev"

**8.4 History**
- Cycles newest first: onset, hefsek, restarts, immersion, interval
- Edit and delete. Delete asks for confirmation and offers a short undo
- Editing recalculates and reports changed upcoming dates

**8.5 Settings**
- Customs, PIN, backup and restore, pause, erase all data, about and disclaimer, app version

## 9. Cycle states

| State | Enters when | Leaves when |
|---|---|---|
| Between cycles | Setup done, or immersion recorded | Onset recorded |
| Period | Onset recorded | Hefsek recorded |
| Clean days | Hefsek recorded | Day 7 passes (to Awaiting immersion), or restart (new hefsek) |
| Awaiting immersion | Day 7 passed | Immersion recorded |
| Paused | User pauses | User resumes |

A new onset from any state starts a new cycle. Upcoming vestot are calculated in every state except Paused.

Validation: hefsek must be on or after its onset; immersion must be after the hefsek; entries cannot be in the future; two onsets within 4 days ask the user to confirm.

## 10. Privacy and security

This is intimate health information.

- No account, analytics, advertising, error-reporting service or third-party requests. Fonts and code are served by the app itself.
- A strict Content Security Policy blocks connections to other origins.
- Data is stored in IndexedDB on the device. The app requests persistent storage.
- **Optional PIN or passphrase:** data is encrypted with AES-GCM using a key derived with PBKDF2 (Web Crypto). The app locks when closed or after 2 minutes in the background.
- Be honest in the UI: a short PIN deters casual viewing but can be guessed by someone who copies the data. A forgotten PIN cannot be recovered; only a backup restores the history.
- Discreet home-screen name ("Calendar") and a neutral icon.
- "Erase all data" requires typed confirmation.

**Backup**
- Export a single file containing a format version, settings and entries, encrypted with a passphrase the user chooses. An unencrypted export is allowed only after a clear warning.
- Import checks the file fully before changing anything, then asks before replacing current data.
- The app shows when the last backup was made and mentions it gently after new entries. This is in-app only, not a notification.
- Losing the phone or clearing browser data erases history unless there is a backup. Say this during setup.

## 11. Technical design

All **[Proposed]**.

- **Stack:** TypeScript, React, Vite, `vite-plugin-pwa` (service worker and manifest).
- **Hosting:** static files on any https host. The host sees ordinary file requests, never entries.
- **Hebrew calendar:** an established library such as `@hebcal/core`, which also provides holidays. **Check its license before choosing:** I believe it is GPL-2.0, which would affect how the app is distributed. Cross-check conversions in tests against the platform's `Intl` Hebrew calendar.
- **Engine:** a pure module with no UI, storage or clock access: `compute(entries, settings, today) → marks`. Every mark carries its reasons.
- **Updates:** a new version applies on next launch. Data migrations are versioned and tested.
- **Text:** English only, with Hebrew terms transliterated. No translation or right-to-left support.

### Data model

```ts
type Onah = "night" | "day";

interface Moment { date: string; when: "beforeSunrise" | "day" | "afterSunset"; }
// date is the secular date as picked; Hebrew date and onah are derived (5.1)

interface Cycle {
  id: string;
  onset: Moment;
  gapBefore: boolean;
  hefseks: { date: string; cleanChecks: number[] }[]; // last one is active
  immersion?: string;
}

interface Pause { from: string; to?: string; reason: string; }

interface Settings {
  beinonitSpan: "same" | "full";
  beinonitDay31: boolean;
  ohrZarua: boolean;
  missing30: "none" | "nextFirst" | "day29" | "both";
  keepLongerHaflagah: boolean;
  hefsekMinDay: number;
  location: "israel" | "diaspora";
}

interface Mark {
  hebrewDay: number; // absolute day number
  onah: Onah;
  reasons: {
    type: "chodesh" | "beinonit" | "beinonit31" | "haflagah" | "ohrZarua";
    sourceCycleIds: string[];
    interval?: number;
  }[];
}

interface Store { version: 1; settings: Settings; cycles: Cycle[]; pauses: Pause[]; }
```

### Usability

- Works at 320 px width and on a computer browser.
- Meets WCAG 2.2 AA; usable with a screen reader and large text.
- Light and dark themes.
- Supports current and previous major versions of Safari on iOS and Chrome on Android, plus current desktop browsers.
- Plain language, with Hebrew terms explained where first used.

### Disclaimer text

> This app helps you keep records and count days. It does not give halachic rulings and can be wrong. Check the settings and any question with your rav or a yoetzet halacha.

## 12. Worked examples

Secular and Hebrew dates were checked with the platform's `Intl` Hebrew calendar. The **rules applied** still need review.

**A. Basic vestot.** Onsets: Thursday 15 October 2026, day (4 Heshvan 5787), then Thursday 12 November 2026, day (2 Kislev). Interval = 29.

| Veset (from the 12 November onset) | Hebrew date | Secular daytime | Onah |
|---|---|---|---|
| Haflagah (day 29) | 30 Kislev | Thu 10 Dec | Day |
| Onah beinonit (day 30) | 1 Tevet | Fri 11 Dec | Day |
| Day 31, if on | 2 Tevet | Sat 12 Dec | Day |
| Veset hachodesh | 2 Tevet | Sat 12 Dec | Day |

- On 12 December, veset hachodesh and day 31 appear as one mark with two reasons.
- With Ohr Zarua on, the haflagah also marks the night of 30 Kislev, starting the evening of Wednesday 9 December.
- The veset hachodesh from the first onset (4 Kislev, 14 November) is still listed under rule 6.6.

**B. After sunset.** An onset on Thursday 12 November after sunset is recorded as 3 Kislev, night.

**C. Missing 30th.** Onset on 30 Kislev 5787 (Thu 10 December 2026), day. Tevet has 29 days. `none`: no veset hachodesh. `day29`: 29 Tevet. `nextFirst`: 1 Shevat. `both`: 29 Tevet and 1 Shevat.

**D. Full cycle.** Onset 12 November (2 Kislev), `hefsekMinDay = 5`:

- Earliest hefsek: 6 Kislev, Monday 16 November, before sunset
- Clean days: 7 to 13 Kislev (17 to 23 November)
- Mikveh night: Monday evening, 23 November (14 Kislev)

## 13. Testing and acceptance

**Engine tests**
- Every worked example above
- Every setting value, alone and in the combinations that interact (full beinonit with Ohr Zarua and day 31)
- Month and year edges: 29 and 30 day months, Heshvan and Kislev variation, Adar I and II, Rosh Hashanah
- All three entry times, including year rollover
- Gaps, pauses, edits and deletes
- Hebrew conversion matches `Intl` for every day from 1990 to 2100
- Same results in different device time zones

**App tests**
- Setup cannot finish with an unanswered halachic setting
- Works with the network off after first load
- Backup, erase, restore gives identical data
- A wrong passphrase or damaged file changes nothing
- No request leaves the app's own origin
- PIN lock hides all data, including in the app switcher where the platform allows

**Release gate**
1. All tests pass.
2. A rav or yoetzet halacha has reviewed section 6, the settings wording and the worked examples, and their corrections are in.
3. Tried on a real iPhone and a real Android phone.
4. A few intended users can complete setup and record a cycle without help.

## 14. Open questions

### For a rav or yoetzet halacha
1. Is each rule in section 6 correct, and are the setting options complete?
2. Missing 30th: which options should be offered (6.1)?
3. Does an earlier onset's veset hachodesh stay after a newer onset (6.6)?
4. Is the uprooting method in 6.4 right?
5. How does Ohr Zarua apply to each veset, including a 24-hour onah beinonit and day 31?
6. Should counting haflagah in onot, which some follow, be added?
7. Are there customs that add days before the hefsek in some circumstances?
8. Should the seven clean days screen prompt for checks, and how should it be worded?
9. Is the fixed-cycle notice (6.9) triggered appropriately?
10. What should the Ashkenazic default be for each setting in section 7, and where do Ashkenazic customs differ enough that the user must choose?

### For the product owner
1. Is leaving out pregnancy, nursing, postpartum and fixed cycles acceptable for version 1?
2. Do any intended users avoid smartphones, making a printable or computer version a priority?
3. Where will it be hosted, and under what name?
4. Free and open source, or something else? This affects the calendar library choice.
5. Who will do the halachic review?
6. Later: should a spouse be able to see the dates, and should there be syncing? Syncing would change the on-device-only privacy design (section 10).

## 15. Build order

1. Calculation engine and tests (sections 5, 6, 12)
2. Storage, setup and settings
3. Recording entries and history
4. Home and calendar
5. PIN, encryption, backup and restore
6. Offline support and installation
7. Review and release gate (section 13)

The halachic review should start as soon as this spec is read, not at step 7.
