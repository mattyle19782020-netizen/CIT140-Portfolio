# CIT 140 Week 10-11 · Part B: Acceptance tests AT-01 to AT-06

Design under test: marked copy `Le_Matthew_CIT140_Week10_Design.drawio`, page 02 Design (with Week 9 pages 03 to 06 for the register, Status Log and walkthrough data)
Test data comes from the Week 9 examples: N01 (Q-241, Tessa Rowe, mailbox T-14, CK-042, East Records) and E01 (Q-242, Daro Lin, mailbox D-08, CK-099, destination blank; corrected to CK-042, East Records).
Result words: Pass at design-review level / Gap found / Not run / Not runnable yet.

## Coverage

| Test | Example | Requirements | Safeguards |
|---|---|---|---|
| AT-01 | N01 normal route | AR-01, AR-02, AR-03, AR-04 | K-01 |
| AT-02 | E01 before correction | AR-02, AR-04, AR-06 | K-01 |
| AT-03 | E01 after correction | AR-01, AR-04, AR-05 | none (history rule) |
| AT-04 | N01 runner slip and register | AR-05 | K-02 |
| AT-05 | Missing stub | AR-03, AR-04 | K-03 |
| AT-06 | Register unavailable | AR-01, AR-04 | K-04 |

All six requirements (AR-01 to AR-06) and all four safeguards (K-01 to K-04) are covered at least once.

---

## AT-01 · N01 complete request reaches the keeper with proof

- **Linked IDs:** AR-01, AR-02, AR-03, AR-04, K-01
- **Setup and data:** Page 02 Design. N01 slip: Tessa Rowe, T-14, CK-042, East Records, summary filled in. Directory lists CK-042 under East Records, and East Records is accepting.
- **Actions:**
  1. Follow START to Step 1. Note the request ID assigned and the fields copied.
  2. Follow Step 2. Check that all five fields are checked and the reference is checked against the directory.
  3. At K-01, check that the destination read-back and the clerk's initials come before READY FOR DISPATCH.
  4. Follow Steps 5 to 9 to the END.
  5. List every status recorded along the way.
- **Expected result:** Q-241 is assigned. The checklist passes. K-01 initials are recorded before READY FOR DISPATCH. The keeper signs the stub, the stub returns to the desk, and Step 9 records the keeper's name and time. The Status Log shows RECEIVED, READY FOR DISPATCH, IN DELIVERY, RECEIVED BY KEEPER, each with who and when.
- **Pass / fail:** Pass if every item above can be pointed to on page 02. Fail if any status is missing a who/when, or if READY FOR DISPATCH can be reached without the K-01 check.

## AT-02 · E01 cannot be dispatched before correction

- **Linked IDs:** AR-02, AR-04, AR-06, K-01
- **Setup and data:** Page 02 Design. E01 slip: Daro Lin, D-08, reference CK-099, destination blank. CK-099 is not in the directory.
- **Actions:**
  1. Follow Step 1. Check whether the blank destination is recorded as blank or guessed.
  2. Follow Step 2. Count the issues the checklist records.
  3. At the decision "All checks pass?", follow the No path.
  4. Read the written next action sent to D-08.
  5. Print or view page 02 in black and white and read the route and status words.
- **Expected result:** The destination stays blank (not guessed). Step 2 records 2 issues at once (blank destination, CK-099 unknown). The status is AWAITING CLARIFICATION. No runner slip is made. The message to D-08 names both problems in plain words. The route and status words are readable without color.
- **Pass / fail:** Pass if Q-242 has no path to READY FOR DISPATCH while either issue is open, and the message is readable in black and white. Fail if any path lets Q-242 reach a runner, or if only one issue is reported.

## AT-03 · E01 after correction keeps its ID and its history

- **Linked IDs:** AR-01, AR-04, AR-05
- **Setup and data:** Continue from AT-02. Requester replies in writing: reference CK-042, destination East Records.
- **Actions:**
  1. Follow Step 4. Read the new Clarification History entry.
  2. Check that entry 1 (CK-099, blank destination) is unchanged.
  3. Follow the return to Step 2 and then Step 5.
  4. Read the routing part of the runner slip.
- **Expected result:** The request keeps ID Q-242. History entry 2 shows CK-099 to CK-042 and blank to East Records, with source, who and when. Entry 1 is still there. The checklist passes and the status becomes READY FOR DISPATCH. The routing part shows Q-242, CK-042, East Records, and not D-08.
- **Pass / fail:** Pass if the original values and the correction can both be found and the ID never changes. Fail if the correction overwrites the original values, a new ID is issued, or D-08 appears on the routing part.

## AT-04 · Runner never sees requester contact

- **Linked IDs:** AR-05, K-02
- **Setup and data:** N01 at Step 5. Two-part runner slip. Who Sees What table. Register sharing settings (copy of the register).
- **Actions:**
  1. At K-02, list every field on the routing part the runner carries.
  2. Compare it with the Who Sees What table.
  3. Check who can open the register's contact column.
- **Expected result:** The routing part shows only Q-241, CK-042 and East Records. The summary is sealed for the keeper. T-14 is not on anything the runner carries. Only desk staff can open the contact column.
- **Pass / fail:** Pass if T-14 does not appear on the routing part. Fail if any contact detail travels with the runner. The register permission part is **Not runnable yet**: it needs the service team to check the real sharing settings.

## AT-05 · A missing stub is caught the same day

- **Linked IDs:** AR-03, AR-04, K-03
- **Setup and data:** A test request (for example Q-243) set to IN DELIVERY with no signed stub filed by close of desk.
- **Actions:**
  1. At K-03, run the end-of-day check: filter the register for IN DELIVERY with no stub filed.
  2. Record what the clerk does with each request found.
  3. Read the Status Log for that day.
- **Expected result:** Q-243 appears on the end-of-day list. The clerk follows up with the runner and keeper the same day. The Status Log shows a dated end-of-day check row and a follow-up row for Q-243 with who and when.
- **Pass / fail:** Pass if the design shows where the check happens, who does it, and where the result is logged. Fail if an IN DELIVERY request with no stub could stay open with nobody assigned to notice it.

## AT-06 · Desk keeps working when the register is unavailable

- **Linked IDs:** AR-01, AR-04, K-04
- **Setup and data:** Register cannot be opened at the start of a shift. Yesterday's backup copy and printed open-request list exist.
- **Actions:**
  1. At K-04, find the printed open-request list.
  2. Look up the status of Q-242 by request ID on the printout.
  3. Record a status change on paper, then enter it into the register when it is back.
- **Expected result:** The desk can find Q-242 and its last status by ID from the printout. The paper change is entered later with who and when, and nothing is lost.
- **Pass / fail:** Pass at design-review level if the design names the backup, the printout, the owner and the fallback steps. Restoring the register from a backup is **Not runnable yet**: it needs a real test restore on a copy.
