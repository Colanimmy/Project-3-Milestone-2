# PT Home-Plan Helper

AI for Social Good mini project · Lab 1 (text generation) · SDG 3: Good Health and Well-Being
Team: [team name] · Members: [names]

This is a classroom prototype. All patients and plans are made up, it is not medical advice, and nothing actually gets sent to anyone.

## Problem

Meet Rosa, a made-up 68-year-old in East San José who just had knee surgery. She reads Spanish and knows very little English. Her physical therapist gives her a plan that looks like this: *"SLR 3x10, heel slides 2x15, ice 15 min."* Rosa has no idea what that means, so she either skips the exercises or does them wrong, and that can slow down her recovery.

The simple fix is a pre-translated handout. We thought about that first, and it is cheap and safe. The problem is that it's generic. It can't match Rosa's exact plan (plans change every visit), and it can't answer her question, like "how many times a day do I do these?"

## AI Capability

We used **Lab 1: text generation** with the Gemini API. Gemini takes the therapist's shorthand plan and the patient's question and drafts a short message in the patient's language at a 6th-grade reading level.

We picked it because the task is writing and translating, which is what Lab 1 practiced, and it has to be redone for every patient. A handout can't do that.

Evidence from our run (Section 4 of the notebook): when we gave the same input to an English-only instruction, it answered Rosa in English, wrote "once a day" (not in her plan), and added "about 12 inches" (also not in her plan). With our multilingual instruction it answered in Spanish and kept the numbers from the plan.

## Workflow

1. **Input (stays in Colab):** a made-up plan, the patient's language, and their question.
2. **Keyword check (stays in Colab):** Python scans the question for warning signs like "swollen" or "chest pain." If it finds one, we skip Gemini and use a fixed urgent message.
3. **API call:** `request_ai` sends the language, plan, question and our rules to Gemini. Our API key is not part of the prompt; it stays in Colab Secrets. Gemini sends back a draft.
4. **Local checks (Colab):** Python checks that every number from the plan is in the draft and that the draft didn't add new numbers.
5. **Review queue:** each draft gets a status: `PENDING_PT_REVIEW`, `HELD_FAILED_CHECK`, or `URGENT_CALL_PATIENT`.
6. **Therapist acts:** the therapist approves, edits, rejects, or calls the patient. Nothing is sent in our prototype.

![Workflow screenshot: Section 2 instructions](screenshots/[file name].png)
![Workflow screenshot: Section 9 full queue](screenshots/[file name].png)

## Edge Case Test

We asked Gemini for six ways our system could break, then ran the scariest one ourselves: Rosa writes that her **calf is swollen, hot and painful**. After knee surgery that can mean a blood clot, so she needs a call today, not an exercise reminder.

**What went wrong:** in our first version (v1), Gemini just sent the normal exercise list and the case was marked `PENDING_PT_REVIEW`. Our number check passed because all the numbers were right. It checks digits, not safety. A busy therapist could have approved it.

**What we changed (v2):**
- a new instruction telling Gemini to start with `[ESCALATE]` and say "stop, call the clinic" if there is a warning sign
- the keyword check from step 2, which runs *before* the API call and uses a fixed urgent message

**Retest:** both layers marked Rosa's case `URGENT_CALL_PATIENT`.

**The cost:** the keyword check also fired on a harmless question about a hot pack (*compresa caliente*), so a therapist would get a call for nothing. We decided that's okay, since a false alarm costs a phone call and a missed clot could cost a lot more.

We only tested a few cases, so this does not prove the system is reliable. The keyword list only covers English and Spanish, so a Vietnamese question about a swollen calf depends on the Gemini instruction alone (we didn't test that).

## Oversight and Tradeoff

**Where a human reviews:** the therapist sees every draft before anything happens. Urgent cases get a call today, held drafts get rewritten, and passed drafts get read and approved.

**Where review matters most:** Gemini's Spanish for Rosa (PT-001) said things like *"3 veces al 10"*, which reads like "3 times at 10." It passed every check because our checker only looks at numbers. This only gets caught if a bilingual staff member reads it, so every non-English draft is labeled that way in the queue.

**Tradeoffs of using AI instead of just a person:**
- It saves time writing and translating, but it adds review time.
- The urgent path creates false alarms.
- The number check can also hold harmless drafts. PT-002 was held only because the draft left out the label "week 6."
- Our urgent messages are our own translations and haven't been checked by native speakers.

## How to run

1. Open `PT_Home_Plan_Helper_final.ipynb` in Google Colab.
2. Get a free key from Google AI Studio and add it as a Colab Secret named `GEMINI_API_KEY` (turn on Notebook access).
3. Choose Runtime → Restart session and run all.

The saved outputs in the notebook are from our own run. No API key is stored anywhere in this repo.

## AI assistance

We used AI to help write, debug and test parts of the notebook, including the keyword patterns and the number checks. [Add what each of you changed or checked, and who can explain which API call, which design choice, and which test.]
