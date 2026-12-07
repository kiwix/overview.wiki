# Donation Flow — Cross‑Platform Design Guidelines

_Last updated: 07.09.2026_


Based on the iOS implementation (macOS + iPhone), this wiki is written so the same flow can be reproduced consistently on any future platform (Android, web, etc.) without needing to re‑litigate each decision. You will find the iOS screenshots below.

**Scope:** This covers everything up to the native payment sheet (e.g. Apple Pay), including the custom-built confirmation/review screen that precedes it. What happens after the user taps the platform-pay button itself — success, error, receipt — is owned by the OS payment provider and is out of scope here.

## 1. Core principles
These are the "why" behind most of the rules below. When a new platform raises a question this doc doesn't answer, default back to these:
* **No surprises.** Every control should behave the way that platform's users already expect (standard components, standard button placement, standard gestures). Predictability = trust, and trust matters more on a donation/payment screen than almost anywhere else in the product.
* **Low friction, few steps.** The whole point is to make giving money as easy as possible. Prefer fewer taps over extra confirmation steps, even if that costs a little clarity.
* **Respect the platform, don't fight it.** Native modal patterns, native form controls, native locale formatting, dark mode, dynamic type, etc. should all be inherited from the OS rather than custom-built.
* **Subtle placement, don't harass the user.** The button to support has been placed subtly within the cards/books as well as the settings, there are no popups or CTAs at the top of the screen. On iOS this lives in two places; 
  * a card which sticks to the bottom of the ZIM list, or when the list is long, repeats every N ZIMs as the user scrolls down... or
  * inside Settings → Misc, as a "♥ Support Kiwix". Keep this pattern on other platforms — a clear label + heart icon. Do not invent a new location per platform.

<img width="720" height="500" alt="Donation-button-placement" src="https://github.com/user-attachments/assets/129b8941-829a-4df3-95e0-1fd4c63a36f2" />



## 2. Screen structure
The flow is a single modal/sheet with these regions, top to bottom:
1. **Title bar** — "Donate", with the platform's native close/dismiss control (ie. traffic lights on macOS, an "X" on iOS).
1. **Intro line** — one short sentence giving the _why_ (context for the donation). Keep it short.
1. **Frequency toggle** — a native segmented control: Monthly / One time.
1. **Currency selector** — always visible, next to the frequency toggle (not hidden inside the custom-amount field).
1. **Amount grid** — 4 preset amounts in a 2×2 grid.
1. **Custom amount field** — free-text input below the grid.
1. **Primary action button** — "Continue," disabled until a valid amount is selected/entered.
1. **Confirmation/review screen** — reached after "Continue." Shows the org name ("Support Kiwix"), the chosen frequency ("Monthly"), the chosen amount ("USD 5.00"), a native platform-pay button ("Donate with Apple Pay"), and a short reassurance line about payment security. This screen has its own back control (top-left arrow) that returns to step 3–7, not a full restart.

Give this region more vertical breathing room than feels default. As a rule of thumb, use 1.5–2× the spacing you'd use in a dense list/settings screen.

## 3. Content decisions
* **Monthly is the default/first tab, ahead of One-time.** This is deliberate — it's the higher-value action for the org, and putting it first (plus making it the pre-selected state) nudges toward recurring giving without removing the one-time option.
* **Preset amounts are round**, "expected" numbers (e.g. USD = 5/10/25/50), and in the shipped version they're the same four values regardless of frequency — Monthly and One-time both show the same amounts but their values changes. Important: If a user has selected an amount and then changes payment frequency, their selection must not change (if they selected 5USD in monthly then switch to one time, it 5USD should remain selected). The goal is that the user never has to stop and do math or feel like an outlier — no oddly-specific or "optimised" numbers, of feel like they are being tricked into a sum they did not select.
* **Don't hardcode a "last year's average donation" style prompt** unless you're willing to keep it truthful and updated every year. If used at all, it belongs in the intro copy, not the amount grid — and be aware it cuts both ways: it can motivate someone to give more, but it can also make someone planning a smaller gift feel inadequate and abandon the flow.
* Copy should **give context for why**, not just ask for money — “Help us keep Kiwix and ZIM files updated.”

## 4. Resolved interaction questions
The original brief flagged five open UX questions. Here's how each was resolved, and why — use this section as the answer key for future platforms.

### 4.1 Backward navigation
**Decision: two-tier navigation.** The first screen (amount selection) has no back step — the only way out is the native dismiss control (X / traffic light), same as before. But the confirmation/review screen (§2 step 8) that sits between "Continue" and the native pay button does get a standard back arrow, top-left, returning the user to amount selection with their choice intact. 
So the rule for future platforms is that the entry screen only ever offers _dismiss/close_ (matching native system sheets), but any screen after that offers a normal back-to-previous-screen control. Once the user has committed to a specific amount and is looking at a summary before paying, letting them step back to adjust it is worth more than staying perfectly minimal. Don't extend the "no back button" rule past the first screen.
### 4.2 Currency selection
**Decision: currency picker is always visible, next to the frequency toggle** — not tucked away inside "Custom amount." Every user should be able to change currency regardless of which amount option they're about to pick. (This is about the picker's placement and behaviour; which currencies are offered and what their presets/minimums are is a separate open question — see §6.)
### 4.3 Minimum amount
**Decision: shown inline, in real time, as the user types.** Below the minimum, the custom-amount field itself switches to an error/red fill and a red helper line appears underneath ("Minimum is 5.00"); the "Continue" button is unavailable while this state is active. As soon as the typed value clears the minimum, the field returns to its normal state and "Continue" reappears/enables. Don't wait for the user to tap away from the field or hit submit to show this — validate as they type. 
### 4.4 Switching frequency after choosing a custom amount
**Decision: the toggle stays live and switching just works, because there's nothing to reconcile.** Since Monthly and One-time share the same preset grid (§3) and the same custom-amount field, there's no per-frequency state that could conflict — switching tabs mid-entry doesn't need to reset or reconfirm anything. 
### 4.5 Tap-to-advance vs. select-then-confirm
**Decision: select-then-confirm**. Tapping a preset amount only selects it (the button fills solid blue); the user still has to tap the separate "Continue" button to proceed, exactly like the custom-amount field. This is true for both presets and custom entry, so the interaction is consistent across the whole grid — there's no special "instant" behaviour for presets. 
Why this over tap-to-advance: it costs one extra tap, but it means the user always sees exactly what they've selected before committing to move forward, and it made the later addition of a review screen straightforward, since "confirm" was already a discrete action rather than baked into selection. This is a case where principle #1 (no surprises / let the user see and confirm what they picked) won out over principle #2 (fewest possible taps) — worth keeping in mind since the two principles in §1 can pull in different directions, and this is the resolved example of how that tension was settled.

## 5. Platform-adaptation checklist
When porting this flow to a new platform, confirm each of these explicitly rather than assuming:
* **Modal chrome** uses that platform's native dismiss pattern (not a custom back arrow).
* **Segmented control, buttons, text fields** are native/system components, not custom-styled equivalents — this is what gets you dark mode, dynamic type, and accessibility "for free."
* **Number formatting respects system locale**, not a hardcoded convention. (We initially assumed "always use periods for decimals," but the native components already localise this automatically per device/region — e.g. 5.00 vs 5,00 — so don't override it unless you notice the system is not recognising format.)
* **Dark mode** is supported via semantic/system colours, not fixed hex values.
* **Orientation:** if the platform's payment sheet (Apple Pay, Google Pay, etc.) doesn't support landscape, either build a landscape layout that still works up to the hand-off, or lock orientation to portrait for the duration of the donation flow. Please check the payment provider's constraints first — don't assume.
* **Button placement** follows that platform's conventions for primary/destructive/dismiss actions (e.g. iOS: dismiss top-left, confirm top-right or bottom primary button) rather than reusing the previous platform's layout verbatim.

## 6. Currency & amount configuration
Kiwix donations support USD, EUR, CHF — in that order (see currency picker in §2 step 4). The preset values shown should be: 5 / 10 / 25 / 50 with a 5.00 minimum entry for all of these currencies.

## 7. Out of scope
Everything from the platform-pay button (e.g. "Donate with Pay") onward — success, error, and receipt screens are entirely owned by the native payment provider and cannot be customised. Final copywriting — wording can evolve if necessary. 

If you have any queries that are not addressed in this wiki or you feel like you're going off-brand, please [contact us](mailto:info@kiwix.org).

<img alt="Donation-flow" src="https://github.com/user-attachments/assets/1b741462-c714-4b00-b45a-1767e8a12f25" />
