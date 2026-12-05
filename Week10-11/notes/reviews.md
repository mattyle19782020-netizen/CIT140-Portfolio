# CIT 140 Week 10-11 · Part B: Four recorded design reviews and one change

Baseline (unchanged): `Week09/Artifact/Le_Matthew_CIT140_Week09_Design.drawio`, last changed in commit `64a9316` ("Week 9: clarify that Approach A still needs Archive Council approval").
Reviewed versions:
- **v1** = `Week10-11/Artifact/Le_Matthew_CIT140_Week10_Design.drawio`, marked copy with K-01 to K-04 labels and legend, 5 Dec 2026, before fixes
- **v2** = same file after the two fixes below, 5 Dec 2026

These are design-level reviews of a diagram. They show whether a route or control is documented. They cannot prove live permissions, working software, recovery or speed.

## Summary

| Review | Test | Version | Result |
|---|---|---|---|
| RV-01 | AT-01 N01 normal route | v1, then v2 | Gap found (v1), Pass at design-review level (v2) |
| RV-02 | AT-02 E01 before correction | v2 | Pass at design-review level |
| RV-03 | AT-03 E01 after correction | v2 | Pass at design-review level |
| RV-04 | AT-05 safeguard K-03 (missing stub) | v1, then v2 | Gap found (v1), Pass at design-review level (v2) |

---

## RV-01 · N01 complete request (AT-01)

- **Version reviewed:** v1, repeated on v2
- **Actions:** Followed Q-241 from START through Steps 1, 2, the decision, Steps 5 to 9 and END on page 02 Design. Listed every status. Looked for where the K-01 read-back is recorded.
- **Expected:** Q-241 assigned; checklist passes; K-01 initials recorded before READY FOR DISPATCH; signed stub filed under Q-241; four statuses with who and when.
- **Observed on v1:** Q-241, the checklist, all four statuses with who/when (Status Words box), and the stub filed at Step 9 are all on the page. The K-01 read-back only appears in the red legend at the bottom. Step 2 itself does not tell the clerk to do it, so a clerk following the steps would skip it.
- **Result on v1:** **Gap found**
- **Fix:** Added a K-01 line to Step 2 (see Change 1).
- **Observed on v2:** Step 2 now ends with the K-01 read-back and initials, before the decision that leads to READY FOR DISPATCH.
- **Result on v2:** **Pass at design-review level**
- **Evidence location:** page 02 Design, Step 2 box and K-01 label; Status Words box; Step 9 box. Week 9 page 05 for the N01 data.

## RV-02 · E01 before correction (AT-02)

- **Version reviewed:** v2
- **Actions:** Followed Q-242 (CK-099, destination blank) through Steps 1 and 2 and the No path. Read the message to D-08. Checked page 02 for anything that depends on color.
- **Expected:** Blank destination stays blank; 2 issues recorded at once; AWAITING CLARIFICATION; no runner slip; plain-word message; readable in black and white.
- **Observed:** Step 1 copies fields as written. Step 2 says to write down every issue. The No path goes to Step 3 (AWAITING CLARIFICATION) and there is no arrow from Step 3 to a runner. Week 9 page 06 row 5 has the D-08 message naming both problems. Status words are written in capitals and every K label has text, so color is not needed to read it.
- **Result:** **Pass at design-review level**
- **Evidence location:** page 02 Design, Steps 1 to 3 and the decision; Week 9 page 06 rows 1 to 5.

## RV-03 · E01 after correction (AT-03)

- **Version reviewed:** v2
- **Actions:** Followed the correction from the requester box through Step 4, back to Step 2, then Step 5. Checked the Clarification History fields and the routing part.
- **Expected:** Same ID Q-242; entry 1 unchanged; entry 2 shows CK-099 to CK-042 and blank to East Records with source, who, when; routing part has no D-08.
- **Observed:** Step 4 adds the correction as a new history entry with old value, new value, source, who and when. The Register Record box lists those Clarification History columns. The arrow returns to Step 2 with the same request. Step 5 says contact stays at the desk. Week 9 page 06 rows 7 to 9 show Q-242 kept, entry 1 unchanged and D-08 at the desk.
- **Result:** **Pass at design-review level**
- **Evidence location:** page 02 Design, Step 4, Step 5 and Register Record box; Week 9 page 06 rows 6 to 9.

## RV-04 · Safeguard K-03, missing stub caught the same day (AT-05)

- **Version reviewed:** v1, repeated on v2
- **Actions:** Looked for where the end-of-day check happens, who does it, and where its result is written down.
- **Expected:** The design names the check, the owner (closing clerk), and a Status Log row for the check and each follow-up.
- **Observed on v1:** The K-03 label and legend describe the check, but the Status Words box says the Status Log only records status changes. There was nowhere to record that the check was done or what was followed up, so a reviewer could not tell afterward whether it happened.
- **Result on v1:** **Gap found**
- **Fix:** Added a K-03 line to the Status Words box (see Change 2).
- **Observed on v2:** The Status Words box now says each IN DELIVERY request with no stub filed gets an END-OF-DAY CHECK row and a logged follow-up.
- **Result on v2:** **Pass at design-review level.** Whether staff actually run it every day is **Not run** (needs a live trial).
- **Evidence location:** page 02 Design, Status Words box and K-03 label beside Step 7.

---

## Changes made (before and after)

**Change 1 · Step 2 desk checklist (page 02)**

Before (v1):
> 2. Desk checklist. All 5 fields filled? Reference in directory? Destination matches the directory and is accepting? Write down every issue found.

After (v2):
> 2. Desk checklist. All 5 fields filled? Reference in directory? Destination matches the directory and is accepting? Write down every issue found.
> **K-01:** read back reference and destination; clerk initials it.

Why: the safeguard was only in the legend, so the step a clerk actually follows did not include it. Repeated RV-01: now passes.

**Change 2 · Status Words box (page 02)**

Before (v1):
> Every change adds a row to the Status Log tab: request ID, new status, changed by, date and time.

After (v2):
> Every change adds a row to the Status Log tab: request ID, new status, changed by, date and time.
> **K-03:** at close, each IN DELIVERY with no stub filed gets an END-OF-DAY CHECK row and a logged follow-up.

Why: without a log row there is no evidence the check ran. Repeated RV-04: now passes.

---

## Remaining risk and unrun checks

- **Unrun check:** AT-04 part 2. Can the shared spreadsheet really limit the contact column to desk staff? **Not runnable yet.**
  - Owner: Iona Venn / service team
  - Next action: check the sharing settings on a copy of the register and take a screenshot before any trial.
- Also not runnable yet: AT-06 test restore from the daily backup (owner: service team), and whether staff keep up the K-01 and K-03 steps on busy days (needs a live trial).

## Recommendation

**Ready for transition planning, with one condition.** All four required reviews pass at design-review level on v2, and both gaps found were fixed and re-checked. Before a trial starts, the service team should confirm the register permission for the contact column (AT-04), because until then contact privacy depends only on the paper slip.
