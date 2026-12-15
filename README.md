# Mandate Mirror (v5.1 · light design, Ask assistant, built to scale)

## What's new in v5.1
Everything from v5 is unchanged: same pages, same features, same words. On top of it:
- **New look, light by default.** Indigo for actions and its complementary colour, marigold, for highlights (the mirror seam, the logo, the active menu item, key numbers). White cards on a soft grey-blue page, deep-indigo sidebar, quieter warning colours, no glows. The old dark look is still in the app: Settings → Theme → Dark.
- **Ask**, a helper on both pages (round button at the bottom right, or **Ask** in the website menu).
  - On the website it answers product questions: what it is, how it works, is it safe, is it free, how it differs from Google Pay, RBI rules, getting money back, parents, Kannada, what's next.
  - In the app it also answers from your own AutoPays: *Which subscriptions should I cancel? · How much do I spend a month? · Any price increases? · What's due this week? · Will I have enough money? · Do I pay for the same thing twice? · Tell me about KaveriFlix · How do I cancel TuneBox Music?* Buttons in the answers open that AutoPay or page.
  - It never suggests cancelling bills, insurance, EMIs or SIPs, and says why. It runs on the device; nothing typed is sent anywhere.
- **Ask understands pictures.** Tap the picture button (or paste / drag a screenshot): a bank SMS is read and checked against your AutoPays (“Does not match what you agreed to”, with reasons), an offer or free-trial screen opens *Check an offer* with its text filled in. The picture is read in the browser with Tesseract.js; it is never uploaded. The text reader is downloaded the first time, so that needs internet.
- **Ask speaks English, हिन्दी and ಕನ್ನಡ.** Buttons at the top of the chat; it remembers the choice. A question typed in Devanagari or Kannada script is answered in that language, and Hinglish like “kitna kharcha hai” works. Every answer has a read-aloud button. Have a native speaker check the Hindi and Kannada before judging.
- **What's next** section on the website: the roadmap from one phone to every bank app, and why it scales.
- **`ARCHITECTURE.md`**: how the system grows (bank SDK, sync service, Account Aggregator, more languages, an optional AI layer).
- The product screenshot on the website was retaken in the new look.


## What's new in v5
- **Android app** (`android/`): reads real bank notifications on a real phone and checks them with the same engine. See `android/README.md`.
- **Pitch mode** (button at the top of the app, or `app.html#pitch`): the 3-minute story in 6 steps. Script in `PITCH.md`.
- **Field evidence page**: enter your street survey, real bank messages and a banking quote. Shown on the landing page once filled. Kit in `FIELDWORK.md`.
- **vs UPI apps**: a comparison section on the landing page and the How it works page.
- **Code walkthrough** in `EXPLAIN.md`: every team member should read it.
- **Backup demo video**: `demo/mandate-mirror-demo.mp4` (69 seconds, recorded with a fallback font).



Every AutoPay, held up to what you agreed.

## Open it
- **Landing page:** double-click `index.html`. It's the page to show judges and investors first.
- **The app:** click **Open the app**, or double-click `app.html`.
- **Straight into the guided tour:** `app.html#tour` (the landing page's **Take the 2-minute tour** button does this).
- In VS Code, use **Live Server** on `index.html` for a local web address.

## Design system (v4)
- **Look:** dark premium fintech. Night background `#070B16`, glass panels (white at 4–7% opacity), hairline borders.
- **Colours:** indigo `#8189FF` for actions, with a soft glow; zari gold `#E8C06A` used sparingly (the mirror seam, key numbers); verdicts only in red `#FF6B6B`, amber `#F5B547`, green `#3DD68C`.
- **Type:** Geist and Geist Mono (Google Fonts), plus Noto Sans Kannada. Without internet the page falls back to the system font and still works.
- **Light mode:** still available in the app under Settings → Theme.
- **Signature element:** the glowing mirror on the landing page, which runs the real engines live on three patterns.
- `assets/app-dashboard.png` is the product screenshot on the landing page. Retake it on your laptop (with fonts loaded) and save over it.

---


Make for Mysuru · Team Ctrl Freaks, VVCE

One place for every UPI AutoPay, card mandate, e-NACH and wallet auto-debit.
Every upcoming debit is **checked against what you agreed to and held until you approve it**. Unanswered debits are **blocked automatically**.

## Run it
- **Easiest:** double-click `app.html` to open it in Chrome or Edge.
- **In VS Code:** install the recommended **Live Server** extension, right-click `index.html`, then **Open with Live Server**.
- Press **Demo tour** (top right) for a guided 10-step walkthrough. It resets the demo first.

Internet is needed only for Google Fonts (including Noto Sans Kannada). Everything else runs offline.

## What's in v2
| Page | What it does | The tech behind it |
|---|---|---|
| **Approvals** | Every debit gets a 0–99 consent-risk score, with each signal's points shown | Explainable rule engine, 10 signals (`engine.js → assess`) |
| | Look-alike UPI IDs, with the changed characters marked | Edit distance after folding 0/o, 1/l, rn/m, dots and dashes; LCS diff |
| | **Paste any bank SMS**: amount, merchant, mandate ref, date, account, UPI ID highlighted | Regex parser across bank formats (`parseSMS`), 4 sample formats |
| | Trusted-person co-approval for risky debits (for parents and grandparents) | Simulated second-device approval, logged to the ledger |
| **Check an offer** (new in 2.1) | Compares the offer screen with the mandate screen: MATCH, REVIEW or MISMATCH, with the exact words as evidence, a 12-month worst case, and a printable report | Deterministic rules (`gap.js`). Validity and trial lengths are read separately so “Validity: 1 year” is never yearly billing. Missing info gives REVIEW, never MATCH |
| **Accuracy** (new in 2.1) | 100 synthetic cases + 15 held-out cases, run live in the browser, with the full test history | `evalcases.js` |
| **All AutoPays** | 6-month price history sparklines, rules, and the real steps to revoke on each rail | |
| **Cash-flow guard** | 35-day balance forecast; warns which AutoPay will bounce before salary day | `forecast`, hover chart |
| **Hidden subscriptions** | Scans a bank statement CSV, finds recurring debits, flags ones still charging after you cancelled | Recurrence detection by cadence and amount spread (`detectRecurring`) |
| **Disputes** | Drafts the complaint letter with RBI rules and ledger proof; tracks 30-day bank and RBI Ombudsman deadlines | |
| **Consent ledger** | Every decision sealed with SHA-256 of the one before. "Simulate tampering" shows the chain break | Hash chain (`chainAppend`, `chainVerify`) |
| **How it works** | Pipeline, regulations, privacy, business model, the full signal table | |
| Everywhere | ಕನ್ನಡ interface for the main screens, spoken alerts (Settings), light and dark | Web Speech API |

## Demo script (about 3 minutes)
1. **Demo tour** → step through, or do it by hand:
2. QuickLoan Rewards: no consent, risk 83, blocks itself in 2½ minutes.
3. Palace City Fitness → **Approve** → **Send request to Ravi** → Ravi says no → **Block it**.
4. Chamundi FiberNet: ₹999 against ₹799, price creep sparkline → **Block and pause AutoPay**.
5. **Check an offer** → **Trial bypass** → MISMATCH, ₹5,988 worst case → **Print or save as PDF**.
6. Paste box → sample **3** → the parser marks every field → **Hold it for my approval**.
6. **Cash-flow guard**: the two-wheeler EMI bounces 3 days before salary. Change the balance to see it update.
7. **Hidden subscriptions** → **Scan sample statement** → gym charged ₹4,800 after cancelling → **Dispute**.
8. **Disputes** → letter → **Mark as sent** → **Skip 30 days** → RBI Ombudsman step unlocks.
9. **Consent ledger** → **Simulate tampering** → red → **Undo**.
10. Switch to **ಕನ್ನಡ**.

## Accuracy: what to say to judges
- Say: “On 100 synthetic cases we get 100/100 with no false clears, but we wrote those cases. On a held-out set run blind once, we got 11 of 15 with one false clear. We fixed those patterns, and real screenshots are our next test.”
- Don't say “100% accurate”.
- Before the demo, type 10–15 real offer and mandate screens into **Check an offer**. Add each result, failures included, to `HISTORY` in `js/evalcases.js`.
- Run the tests from a terminal: `node -e "const G=require('./js/gap.js'),V=require('./js/evalcases.js');const r=V.run(G,V.build());console.log(r.ok+'/'+r.n)"`

## Files
```
index.html       landing page
app.html         the app: 10 pages, dialogs, tour
css/site.css     landing page styles
css/app.css      app design system, light and dark
js/site.js       landing page mirror demo and field evidence
js/evidence.js   your real survey, messages and quote (empty until you fill it)
android/         Android app (Java, notification listener + WebView)
demo/            backup demo video
EXPLAIN.md       how the code works, with judge Q&A
FIELDWORK.md     survey, message collection, bank interview, live phone demo plan
PITCH.md         3-minute script matching Pitch mode
js/engine.js     pure logic: parser, look-alike check, risk engine, statement scanner, forecast, SHA-256 ledger (also runs in Node)
js/gap.js        offer-vs-mandate consent gap rules (also runs in Node)
js/evalcases.js  100 synthetic + 15 held-out test cases, runner and test history
js/data.js       fictional mandates, SMS feed, sample SMS, 6-month sample statement generator
js/app.js        state, rendering, events, Kannada strings, voice, tour
```
Test the engine from a terminal: `node -e "const E=require('./js/engine.js');console.log(E.parseSMS('Rs 499 will be debited on 14-12-2026 towards StreamPlus. UMRN SPL0007199').fields)"`

## Rules it is built on (checked Dec 2026)
- RBI **Digital Payments – E-mandate Framework, 2026** (21 Apr 2026): pre-debit notice at least 24 hours before each debit, with opt-out (needs AFA); no OTP needed up to ₹15,000 per debit, ₹1 lakh for insurance premiums, mutual funds and credit card bills; customer can withdraw a mandate any time (cl. 4(b)); limited-liability rules apply (cl. 9(b)).
- NPCI circular **OC-223** (7 Oct 2025): every UPI app shows and can port all UPI AutoPay mandates, from 31 Dec 2025.
- **RB-IOS 2026** (from 1 Jul 2026): go to the RBI Ombudsman if the bank does not reply in 30 days; file within 90 days after that.

## Honest scope
Front-end prototype. The SMS feed, merchants, banks and people are fictional. A website can't read SMS or stop a bank debit.
The real product is a phone app that acts on the bank's pre-debit notice and uses the bank's opt-out, which the user confirms with AFA.
It never asks for a bank login, UPI PIN, OTP or card number. Kannada strings should be checked by a native speaker before judging.
