# CIT 140 Week 10-11 · Part A: Risk cards RG-01 to RG-04

Client: Iona Venn, service lead, Orison Keep archive
Design under review: Week 9 Approach A (improved register and paper handoff), marked copy `Le_Matthew_CIT140_Week10_Design.drawio`, page 02 Design
Rating scale: Low / Medium / High. Ratings are my explained judgments, not measured failure rates. No baseline data was supplied.

## Risk order (highest first)

| Rank | Card | Risk | Likelihood | Impact | Safeguard |
|---|---|---|---|---|---|
| 1 | RG-02 | Contact privacy | High | High | K-02 (prevention) |
| 2 | RG-03 | Handoff and history | Medium | High | K-03 (detection) |
| 3 | RG-01 | Routing and data quality | Medium | Medium | K-01 (prevention) |
| 4 | RG-04 | Continuity and recovery | Low | High | K-04 (recovery) |

How I ordered them: High beats Medium beats Low, and impact breaks ties. RG-02 is the only risk rated high on both. RG-04 is unlikely, but it would hit every open request at once, so it stays on the list.

Coverage across the four cards: prevention (K-01, K-02), detection (K-03), recovery (K-04).

---

## RG-01 · Routing and data quality

- **Source / requirement:** AR-01 (request ID and required fields), AR-02 (desk checks before dispatch). Week 9 page 07 assumption: the directory is current.
- **Cause:** A destination or archive reference is copied wrong at the desk (for example, two digits swapped), or the directory entry is out of date, and the checklist still passes it.
- **Possible failure:** The runner delivers the request to the wrong keeper. The keeper sends it back, and the request is delayed.
- **Affected people:** The requester (waits longer), the runner (extra trip), the wrong keeper (handles a request that is not theirs), and the desk clerk (has to re-route it).
- **Design location:** Step 1 (copy five fields), Step 2 (desk checklist), decision "All checks pass?" Marked **K-01** on page 02.
- **Likelihood: Medium.** The checklist catches blank fields and unknown references, but a busy clerk copying handwritten slips can still make a small copy error that looks valid. The checklist also trusts the directory.
- **Impact: Medium.** The request is delayed and redirected, and staff inside the archive see a request that was not meant for them. Nothing is lost, and the request keeps the same ID and history.
- **Safeguard (K-01):** A second check before READY FOR DISPATCH. The clerk reads the reference and destination back against the original slip and the directory, and initials the checklist line "Destination confirmed."
- **Owner:** Desk clerk. Iona owns keeping the directory current.
- **Trigger / action:** Every request, before the status changes to READY FOR DISPATCH. If the read-back does not match, the request goes to Step 3, AWAITING CLARIFICATION.
- **Evidence:** Clerk's initials on the checklist line, and the READY FOR DISPATCH row in the Status Log with who and when.
- **Remaining risk:** A stale directory entry would still pass both checks. Keepers must tell the desk when they stop accepting requests.

---

## RG-02 · Contact privacy

- **Source / requirement:** AR-05 (who sees what). Week 9 page 07 assumption: the shared spreadsheet can limit the contact column to the desk.
- **Cause:** The full slip, including the requester's contact details, travels with the runner, or runners and keepers can open the full register.
- **Possible failure:** A runner, keeper, or someone who finds a dropped slip sees the requester's phone number, mailbox, or address.
- **Affected people:** The requester (privacy exposed), and Iona and the archive (trust and responsibility for the leak).
- **Design location:** Step 5 (two-part runner slip), the Who Sees What table, and the register's contact column. Marked **K-02** on page 02.
- **Likelihood: High.** Today the whole slip goes with the runner every time, so exposure happens on every delivery unless the slip is split. The spreadsheet's sharing settings have also not been confirmed.
- **Impact: High.** Contact details cannot be taken back once seen, and a leak damages the requester's trust in the archive.
- **Safeguard (K-02):** The runner only gets the routing part of the slip (ID, reference, destination). The summary is sealed for the keeper. Contact stays in the register, and only desk staff can open the contact column.
- **Owner:** Desk clerk (tears and hands over only the routing part). Iona / service team (register sharing settings).
- **Trigger / action:** Every dispatch at Step 5. If a full slip is found outside the desk, the clerk logs it and tells Iona.
- **Evidence:** The routing part for N01 shows no contact details. A screenshot of the register's sharing settings shows the contact column limited to desk staff.
- **Remaining risk:** The register permission is still "to be confirmed." Until the service team checks it on a copy of the register, privacy depends only on the paper slip.

---

## RG-03 · Handoff and history

- **Source / requirement:** AR-03 (proof the keeper received the request), AR-04 (fixed status words and who/when log). Week 9 page 07 assumption: logs stay append-only.
- **Cause:** The keeper forgets to sign the stub, the runner loses the stub on the way back, or someone edits a Status Log row.
- **Possible failure:** A request stays IN DELIVERY with no proof it arrived. Nobody notices, and the requester never gets an answer.
- **Affected people:** The requester (request falls through the cracks), the desk clerk (cannot answer "where is my request?"), and the runner and keeper (no record of who had it last).
- **Design location:** Step 6 (IN DELIVERY), Step 7 (keeper signs stub), Step 8 (stub returned), Step 9 (RECEIVED BY KEEPER). Marked **K-03** on page 02.
- **Likelihood: Medium.** Paper stubs move by hand between people, and a missing signature is easy to miss on a busy day.
- **Impact: High.** Without the stub there is no proof of delivery, which is the main problem AR-03 was written to fix, and the request can be lost completely.
- **Safeguard (K-03):** An end-of-day check. The desk filters the register for any request still IN DELIVERY with no signed stub filed, and chases each one with the runner and keeper the same day.
- **Owner:** Desk clerk on the closing shift. Iona reviews repeat cases.
- **Trigger / action:** Daily at close of desk. Any open IN DELIVERY request is followed up and the result logged in the Status Log.
- **Evidence:** A dated end-of-day check line in the Status Log, plus a follow-up row for each chased request.
- **Remaining risk:** The Status Log is append-only by staff rule, not enforced by the spreadsheet. A protected tab has not been set up or tested.

---

## RG-04 · Continuity and recovery

- **Source / requirement:** AR-01 and AR-04 (the register holds every ID, status and history). Week 9 page 07: the register is one shared spreadsheet.
- **Cause:** The shared spreadsheet is deleted, corrupted, or unavailable (no network or account problem).
- **Possible failure:** The desk loses the status and history of every open request at once and cannot dispatch or answer status questions.
- **Affected people:** Every requester with an open request, the desk clerk, runners, keepers, and Iona.
- **Design location:** Register record (Main tab, Status Log, Clarification History). Marked **K-04** on page 02.
- **Likelihood: Low.** Spreadsheet services are usually reliable, and outages or accidental deletion are uncommon.
- **Impact: High.** The Week 9 design had no backup. Paper slips exist, but nothing ties them together, so every request's status would have to be rebuilt by hand.
- **Safeguard (K-04):** A daily backup copy of the register and a printed list of open requests at close of desk. If the register is unavailable, the desk keeps working on paper from the printed list and enters the changes when the register is back.
- **Owner:** Iona / service team (backup), desk clerk on the closing shift (printed list).
- **Trigger / action:** Daily backup and printout. The fallback starts when the register cannot be opened.
- **Evidence:** A dated backup file and the printed open-request list for that day.
- **Remaining risk:** Restoring from the backup has never been tried. A test restore on a copy is a future operational check, not runnable at design-review level.
