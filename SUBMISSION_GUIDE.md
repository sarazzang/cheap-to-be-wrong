# Cheap to Be Wrong
### Proposal triage and outcome ledger · submission guide for Track B

Mangrove Grantmaking 50x hackathon, Track B (Evaluate).
Prototype file: `index.html`. One file, no build step, no network calls, no tracking.
Demo: `cheap_to_be_wrong_demo.mp4`, 4 minutes 19 seconds, 1440 × 900, subtitles burned in, voiceover read by the author.

Version 4.3, 12 Dec 2026. v4 answered the review of v3 (41.5/100). v4.1 fixed four things a
review of v4 found. v4.2 comes from checking v4.1 against its own video: one stale number on the
stop-log form, three sentences in this guide and the form text that no longer matched the file,
and a video that never showed the link from the ledger back into the next triage. Section 2 lists
them. v4.3 is a readability pass on the page and changes no rule, number or sentence: section 2
says what moved. The video was recorded again from the v4.3 file.

---

## 1. The event

| Item | Detail |
| --- | --- |
| Submissions close | Dec 13, 3:00 PM ET / Dec 14, 05:00 KST |
| Peer reviews close | Dec 15, 3:00 PM ET / Dec 16, 05:00 KST |
| Results expected | Dec 19, 3:00 PM ET / Dec 20, 05:00 KST |
| Tracks | A Launch, B Evaluate, C Distribute, D Wildcard |
| Judging | 65% likely to solve the problem, 25% serious neglected issue, 10% clear presentation |
| Hand in | The prototype, a short video, the form text and the AI disclosure |

These lines are the author's notes from the hackathon page. The v3 notes recorded a 3 to 5 minute
window for the voiceover. This cut is 4:19 with the author's voice. The page was not re-read
today: check the length rule, and how the form takes the video, before submitting.

---

## 2. What the reviews found, and what the file does

### What the v3 review found, and what v4 did

| Finding in v3 | v4 |
| --- | --- |
| The claim sheet forced all three fields, so every applicant scored 3 of 3 and the triage could not discriminate. | Artifact and stop rule can be left blank. The sheet is **submitted to the triage queue**; a reviewer answers the three questions; only then is a ledger entry created. A filled field is not a yes. |
| "A verified row moves the application up" was not in the code. | Implemented. A verified row puts the applicant first in its track and grants 60% up front without a note. An unanswered silent stop holds the next application. An answered one queues last at 30%. |
| The printed rules overlapped (PUB-06 fit both "hold" and "long-horizon"). | One ordered rule, printed exactly as the code runs it. |
| "Luthien passed all three" in the form text, the script and the page. The file had it at two of three. | Says two of three everywhere, computed from the data. |
| The ledger said of Luthien: "the log was filed inside 30 days. The unspent balance returned to the funder." Neither happened. | Luthien is **Claim refuted** with a "Public post-mortem" tag. The row says this ledger did not exist then, no stop-log was filed under these rules and no balance moved. "Stopped" now means an actual stop. |
| "five months later" for Luthien's post-mortem. | "About sixteen months after the proposal was posted." |
| Refund was award minus self-reported spend, so it counted money never paid. | Refund is **paid out minus spent**. The form refuses a spend above what was paid out. Held money is shown as never having left the funder. Spend is labelled self-reported. |
| The stop-log rendered on the entry card but not in the ledger. | It renders in the ledger detail too, with the amounts. |
| The 30-day rule was never computed. | The log takes a stop date. A log more than 30 days after it is recorded as late and the row gets the silent-stop flag. |
| The 14-day answer was a sentence. | It is a form. One answer per flag, inside 14 days, shown beside the flag. Past the window the page says so. |
| 60% up front unlocked by any 20 characters. Monthly draw paid 83% with no review. | Both are **requests**. The reviewer ticks acceptance in the queue or the schedule is 30/70. The draw is six payments of 12.5% with 25% held, matching the six-month window. |
| Silent stop had two different penalties on two tabs. | One rule, stated the same way on the triage tab and the ledger. |
| "18 checks" in one box and "about 20" in another; "$24,300" and "3 disagreements" typed in by hand. | One function. 20 checks, $24,300 and the disagreement count are all computed. |
| "1 of 5 claims held" on one tab, 2 of 5 on another. | Claims held: 2 of 5. Verified (claim held and all three checks): 1 of 5. Both are labelled. |
| "5.4%" claimed, "5%" on screen. | The page prints 5.4%. |
| Rows said "checked 11 Dec" while the text said 12 Dec. | 12 Dec throughout. |
| Ledger counts mixed in the invented rows. | Public rows are counted on their own. Invented rows are shown as "not counted". |
| PUB-03's stop rule was coded yes from later updates. | Coded no, and still no. The stored copy of the proposal has no stop rule; pre-registration appears in updates. **Check this against the live page before submitting** (section 11). |
| PUB-05: "final report … 24,000 samples". | The Manifund final report says 66,600 trials; the arXiv abstract says 24,000 samples. The row gives both. |
| Embargoed rows kept the real entry id in the page markup. | Masked rows use the masked id throughout. |
| "The check is cheap. That is the whole argument." above a finding that it is not cheap on small grants. | Heading removed. |
| "Verifier", fictional reader names, "2 readers" without qualification. | "Reader". No invented reader names. The cost line says "not billed and not timed". |
| The script never said the codes were hindsight or that the pool does not exist. | It says both. |
| No evidence from anyone but the author. | Still none. v4 adds a **blind mode** on the triage tab and the pilot tab so an outside person can answer, timed, without seeing the author's answers, and the page reports agreement and minutes. Nobody has used it yet. |

### What the v4 review found, and what v4.1 does

| Finding in v4 | v4.1 |
| --- | --- |
| Funder view changed the CSV export too, so the switch that shows an embargoed row on screen also turned the public file into a named one. | The screen and the export are now separate functions. **Export public CSV** masks an embargoed row whether the switch is on or off, there is no funder export button, and the label says public. The test run exported once with the switch off and once with it on: the two files are byte for byte identical, and the masked row carries the masked id, the type, the status, an amount band and a quarter, with no name, funder, title, exact amount or date. |
| The public detail printed the exact day the embargo lifts. | The public row, the public detail and the file give the **quarter**. The file does not carry the lift date at all. |
| A stop on a monthly draw settled against the first payment only. A draw stopped in month four returned money that had already been paid and understated what was cancelled. | The stop-log asks **how many monthly payments went out**, or the paid-out total on the other schedules. Refund = paid out − spent; cancellation = agreement − paid out. A spend above the paid-out figure is refused with the figure named. The form shows both numbers before the log is filed, and the ledger detail repeats them. |
| The blind note said the Manifund pages are live, without saying what that means for a result. | It now says the page hides the author's answers and **cannot hide the Manifund page**: the linked proposal pages carry post-grant updates, comments and a funding bar, so a coder who follows a link can read how the grant turned out, and nothing here shows the coder did not look. The recorded-session panel repeats it. |
| PUB-03's 4 Jul date was printed as a payment date. | It is printed as the **signed agreement date**, with "no payment date shown". The page shows no payment date for PUB-03, so the row gives none, and the CSV has a separate `signed` column. PUB-03's stop rule stays **No**. |

### What the check of v4.1 found, and what v4.2 does

| Finding in v4.1 | v4.2 |
| --- | --- |
| On the stop-log form, changing the payment count to 3 left the line "5 of six payments not made" on screen, and the video showed it. | The line follows the count: 3 paid, 3 not made. |
| The form text said a draw stopped in month four "returns the fourth payment's unspent part". The page computes paid out minus spent across every payment made. | The sentence now says what the page does. |
| This guide said the script states that the pool does not exist. The v4.1 script did not. | The script has the line: no outside reader, no pool, no funder, one person. |
| The video spent about 95 seconds on refunds and the embargo and none on the record link, which section 10 calls the one part that is not ordinary. | Two lines and about 19 seconds show it on the live queue: a verified row moves an applicant ahead of a higher-scored one, and an unanswered silent stop holds another. The embargo part is shorter. |
| The payment count and the paid-out figure are typed in by the person filing the log, and the page did not say so. | The form and the filed log say the figures are as entered, and that a real ledger would take them from the funder's payment record. The page also says it cannot move the clock, so a later month is entered by hand. |
| A stopped entry still read "not yet paid". The export called invented rows "illustrative". The track badge read "Standard 30/70" on an entry paid by monthly draw. | "never paid, cancelled"; "invented"; "Standard track". |
| "About 440 words" against 375 counted. "no title and no date" against a row that carries a quarter. | The script is 394 words. The line says "no exact amount or date". |

v4.2 was driven again in Chromium on 12 Dec 2026: the claim sheet to ledger flow, the draw stop
and its refusal case, the masked row and its detail, the public export with the funder-view
switch off and on (the two files are identical), the silent stop and the held re-application.
No console errors and no page errors.

### What v4.3 changes

The page was hard to read: small grey type, labels in capitals, and a long blind-session notice
above the figures on two tabs. v4.3 changes the presentation only.

| Before | v4.3 |
| --- | --- |
| Body text at 11 to 13 px in grey, labels in tracked capitals. | Larger type, darker text, labels in sentence case. |
| The author's three answers on each proposal were three small dots. | Each answer is a label that reads Yes or No. |
| "Why these answers" was open on all seven proposals. | It opens on a click. |
| The blind-session box and its notice came before the figures on the triage and pilot tabs. | The box is one line with an Open button until a session runs or is recorded. It is still the first thing on the tab. |
| On the pilot tab the caveat and the settings bar came before the four tiles. | The tiles come first, then the caveat, the findings and the settings bar. |
| The five ledger rules were always open under the owner note. | They open on a click. The note that the pool does not exist stays visible. |

Check: the text of all four tabs was read out of v4.2 and v4.3 in Chromium and compared. The
differences are the Yes and No labels, the Open and Close controls, the one summary line above
the five rules, and the order of the blocks on the pilot tab. The scripted checks listed above
were run again on v4.3 and gave the same output as on v4.2. The video is a recording of the
v4.3 file, timed to the author's voiceover. The first line of the script gained one sentence
that says what was built; no other line changed.

---

## 3. Submission form text

**Title:** Cheap to Be Wrong: proposal triage and an outcome ledger for AI safety grantmakers

**Track:** B (Evaluate)

**One line:** Three questions on a proposal before the money moves, and a ledger row the next review looks up.

**Description:**

> Track B asks how a grantmaker tells promising proposals from the rest. This prototype does not judge how good an idea is. It asks something narrower before the money moves: could anyone later tell whether this grant worked? Then it keeps the answer where the next reviewer will find it.
>
> It is one HTML file with four screens that hand work to each other.
>
> 1. **Claim sheet.** The applicant writes one claim, an artifact address and a stop rule. Any of them can be left blank, and filling one in is not a yes.
> 2. **Proposal triage.** A reviewer answers three yes or no questions about what was written: a claim that could turn out false, something a stranger can open in six months, a stop rule. The answers set the track: standard 30/70, long-horizon 50/50, or back for revision. The applicant's ledger record sets the terms: a verified row moves them to the front and allows 60% up front, and an unanswered silent stop holds the application.
> 3. **Verification pilot.** Three outcome questions on five public Manifund grants.
> 4. **Outcome ledger.** Delivery and claim are separate fields. A stop returns only what was paid out and not spent, counted against every payment made so far; payments not yet made are cancelled, not returned. Those figures are typed in by whoever files the stop-log. An embargo masks the row, the public detail and the public CSV export; the funder-view switch changes the screen only.
>
> **What I ran and what it showed.** I coded the three questions for seven public Manifund proposals after their outcomes were known. The triage differs from the donors on three of seven. It does not sort the outcomes: claims held on 2 of 4 standard-track grants and 0 of 1 held, while the donors' own funding ratio gives 2 of 3 and 0 of 2. None of the seven wrote a stop rule, so on this sample the triage comes down to one question. Luthien passed two of three and was later refuted by its own author. I read the five scored grants twice: 13 of 15 answers match, and the two columns are not independent. One grant verified, three partial, one refuted.
>
> **What does not exist.** No outside reader, no pool, no funder, no paid check. The $486 per check is an estimate. It is 5.4% of a $10,000 grant, and a 2% set-aside only breaks even at $24,300 per grant. The page has a blind mode so a second person can code the proposals or read the grants, timed, without seeing my answers. It hides my answers, not the Manifund page: the linked pages are live and carry later updates, so it cannot show that an outside reader arrived without knowing the outcome. Nobody has used it yet.
>
> Seven public records link to their Manifund pages. Invented rows are labelled and are in no public count.

**AI disclosure (paste into the form):**

> Built with AI assistants. They wrote the code, the page copy, the submission guide and the demo subtitles, and they reviewed the earlier versions; this version is a rebuild from the last review. I set the direction, chose the seven public proposals, did the readings and decided what to keep. The seven public records come from Manifund pages anyone can open, read on 12 Dec 2026. The triage answers were written after the outcomes were known. The two answer columns on the five scored grants are both mine and are not independent. Checking time and cost are estimates; nobody was paid or timed. No outside reader, verification pool or funder exists. The invented rows and the four invented queue applicants are labelled and are in no public count. The demo video was recorded from this file running in headless Chromium, with burned-in subtitles. The voice is mine, recorded line by line; an AI assistant cut it at the pauses, levelled it and timed the scenes to it.

If an outside person uses the blind mode before you submit, replace "Nobody has used it yet"
with what the page reports (name or role, how many answers matched, minutes), and add one
sentence to the disclosure saying who they are and that they saw only the proposal pages. Do not
describe the session as blind to the Manifund page: the page cannot control that.

---

## 4. What is real, what is invented, what is estimated

**Re-opened on 12 Dec 2026 and consistent with the page data**

| Row | What was confirmed on the page |
| --- | --- |
| PUB-01 Inspect Evals | Posted 29 Sep 2025. $50,000 of $50,000, six donors, donations dated Oct 2025. UK AISI staff statements inside the proposal; one says CAISI built its Cybench implementation on the public fork. No closing report. |
| PUB-02 Sparse Concept Anchoring | $76,621 of $76,621, one donation on 13 Jul 2026. The December update answers the question yes for a small transformer. No outside user reported. |
| PUB-04 Luthien | $170,470 of a $500,000 goal, six donations, the last in Oct 2025. Final report and post-mortem; the quoted sentence about API-level interventions; itemised spend of about $164,000; no named outside organisation; no mention of money returned. |
| PUB-05 Wiser Human | $10,030 of a $65,000 goal, donations in Apr 2025. Final report: 10 models, 66,600 trials. arXiv 2510.05192 abstract: 10 frontier LLMs, 24,000 samples. |
| PUB-06 Shutdown evaluations | $80,000 of $80,000, one $80K donation dated 17 Jul 2026, no updates or comments, "drafted with AI assistance". |
| PUB-07 Compassion Bench | $0 of a $5,000 minimum, closed unfunded. 8,000+ monthly downloads is the applicant's own figure. |

**On the page from the author's reading, not re-confirmed**

- The day of payment for PUB-01 (29 Oct), PUB-04 (14 Oct) and PUB-05 (24 Apr). The page views that were re-opened show the month.
- **PUB-03: 4 Jul 2026 is the signed agreement date the page shows, not a payment date.** No payment date is visible, so the row gives none and the CSV leaves `paid` empty for PUB-03. An earlier version printed 4 Jul as the payment day; that was wrong.
- PUB-03's final numbers (0.77 points, 1,070 questions, $3,246 against a $3,634 cap, $8,800 withdrawn). The copy that could be re-opened dates from October and predates them. The 21 Aug erratum was confirmed. PUB-03's stop rule stays coded **no**: the proposal text sets no trigger, and pre-registration first appears in a later update.
- The donor name on PUB-06.
- GitHub star and fork counts, and "launched Nov 2024" for Inspect Evals.

**Invented.** Three rows prefixed `ILL` (Larch Fund, Nine Elms Trust) and four queue applicants on
the triage tab. They show cases the public sample does not contain: a clean pass, a stop with a
log, a silent stop, a returning applicant. They are labelled and are in no public count.

**Estimated.** Reading time per artifact type (2 to 3.5 hours per reader) and therefore cost.
Left out: recruiting and training readers, pool operations, disputes, escrow, legal review, the
applicant's time. A real budget is higher than $486 per check.

**Sample.** Seven Manifund proposals picked by hand. The triage answers and the outcome
readings were written by the same person, after the outcomes were known.

---

## 5. The numbers on the page

| Number | Value | Where it comes from |
| --- | --- | --- |
| Proposals coded | 7 (6 funded, 1 closed unfunded) | public rows |
| Tracks | 5 standard, 2 held, 0 long-horizon | the rule in section 6 |
| Triage differs from donors | 3 of 7 (PUB-05, PUB-06, PUB-07) | computed |
| Yes per question | claim 6/7, artifact 5/7, stop rule 0/7 | author's answers |
| Scored grants | 5 (PUB-01 to PUB-05) | |
| Verified | 1 of 5 | claim held and all three checks |
| Claims held | 2 of 5 (PUB-01, PUB-02) | |
| Partial / claim refuted | 3 / 1 | |
| Outside use confirmed | 1 of 5 | statements inside the proposal, so pre-grant |
| Pass A against pass B | 13 of 15 (87%); question answered 3 of 5 | one reader, not independent |
| Claims held by track | standard 2 of 4, held 0 of 1 | |
| Claims held by funding ratio | fully funded 2 of 3, below goal 0 of 2 | |
| Estimated check cost | mean $486; $2,430 for five; 0.8% of $317,121 | 2 × hours by type × $90 |
| Small-grant cost | 5.4% on PUB-03 and PUB-05 | |
| Set-aside | 2% of $500,000 = $10,000 = 20 checks; break-even $24,300 per grant | |
| Draw settlement | 12.5% a payment, 25% held | six payments; a stop settles against the payments made |

---

## 6. The rule

Three questions about the proposal text: one falsifiable claim, a six-month artifact, a stop
rule. Then, in this order:

1. Unanswered silent stop on record: hold.
2. No falsifiable claim: hold.
3. Claim and artifact: standard, 30% up front and 70% on the check. A missing stop rule goes back as a revise note.
4. Claim and stop rule, no artifact: long-horizon, 50/50, read at month 18, no binary check.
5. Claim alone: hold.

The record changes the terms. Verified row: first in its track, 60% up front without a
cash-flow review. Answered silent stop, for 12 months: after first-time applicants, 30% up
front only. Anything else: normal terms.

What the back-test shows: the rule runs on real proposal text and produces a decision. What it
does not show: that the decision predicts anything. On these seven it does not sort the
outcomes, and the donors' funding ratio does at least as well.

---

## 7. Stops, flags, embargo

- **Refund** = paid out minus spent. What counts as paid out is the money actually sent: on a monthly draw, the payments made, not the first one. The stop-log asks for the number of payments or the paid-out total, refuses a spend above it, and shows the refund and the cancelled balance before filing. Money never paid never left the funder. The payment count, the paid-out figure and the spend are all typed in by whoever files the log; a real ledger would take what was paid from the funder's payment record, and nothing in the prototype can enforce a refund.
- **Stop-log** inside 30 days of the stop: stop date, trigger, spend, what was kept, what not to repeat, evidence link. The next application keeps normal terms.
- **No log, or a late log:** silent-stop flag for 12 months. Unanswered, it holds the next application under that name.
- **Answer:** one, inside 14 days, shown beside the flag. Neither is removed.
- **Embargo:** the public row, the public detail and the export show a masked id, the artifact type, the status, an amount band and a quarter. The detail gives the quarter the embargo lifts in, not the day. **The export is always the public file:** the funder-view switch changes the screen only and there is no funder export button. Funder view is a switch on the page, not an access control, and which funders should see an embargoed name is unsolved.
- **Blind mode:** hides the author's answers, the outcomes and the donors' decisions on this page, and times each item. It does not hide the Manifund page behind each link: those pages are live and carry post-grant updates, comments and a funding bar. So a session shows agreement and minutes; it cannot show the coder was blind to the result.

---

## 8. Script, 4 minutes 19 seconds

410 words in 23 lines, read by the author. The video carries the same sentences as burned-in
subtitles, and each scene was timed to the recording of its line. The pace is about 100 words a
minute. The screen recording is scripted; the voice was recorded line by line on a phone, cut at
the pauses, levelled and placed at the times below.

Click path, in order: triage tab (rule, back-test, finding) → live queue: K. Brandt, R. Osei,
V. Achterberg → claim sheet, "Fill with an example", payment request "Monthly draw", Submit →
triage tab, three answers on the new card, accept the draw, Fund and register → claim sheet, the
entry card, "Stop early · file a stop-log", 3 payments, spend 2000, trigger, what was kept, file →
"Open in ledger", the stopped row, Details → claim sheet, "Fill with an example", applicant
Northwind Lab, public record "12 month embargo", Submit → triage tab, three answers, register →
ledger, the masked row, Details, Funder view on, Export public CSV, the downloaded file → pilot
tab: tiles, PUB-03, the finding → ledger, the owner box → blind panel on the pilot tab, then the
one on the triage tab.

| Time | Line |
| --- | --- |
| 0:00 | Track B asks how a grantmaker tells promising proposals apart. I did not build a way to judge ideas. What I built is the part that can be checked: the record that decides the terms. |
| 0:18 | A reviewer answers three questions about the proposal: a falsifiable claim, something openable at six months, a stop rule. |
| 0:29 | Seven public proposals, coded after I knew how they turned out. The page says so. |
| 0:36 | It disagrees with the donors three times of seven, and it does not sort the outcomes better than they did. |
| 0:46 | The record decides the terms. This applicant has a verified row, so the application moves ahead of one the reviewer scored higher. |
| 1:00 | This one has a silent stop that was never answered. It is held, whatever the proposal says. |
| 1:09 | The applicant fills the claim sheet: claim, artifact, stop rule. Filling a field is not a yes. |
| 1:19 | Payment is a request: a monthly draw, six payments, the last quarter held for the check. |
| 1:28 | The sheet goes to the reviewer's queue. Nothing reaches the ledger until the reviewer answers. |
| 1:37 | Claim: yes. Artifact: yes. Stop rule: yes. The reviewer accepts the draw and registers it. |
| 1:49 | Now suppose the work stops after three payments. The stop-log asks how many went out. |
| 1:58 | 4,500 paid, 2,000 spent, so 2,500 goes back. The 7,500 never paid is cancelled, not returned. |
| 2:13 | Those figures are typed in by whoever files the log. A real ledger would take them from the funder's payment record. |
| 2:25 | The same numbers sit in the public ledger. |
| 2:30 | A second applicant asks for a 12 month embargo, and the reviewer registers it the same way. |
| 2:39 | In the ledger it is one row: a band, a quarter, a type, a status. |
| 2:47 | Funder view shows the full row on this screen. The export does not follow it: the public CSV stays masked. |
| 3:00 | No name, no funder, no title, no exact amount or date. The switch changes the screen, not the file. |
| 3:12 | Five public grants, three outcome questions. One verified, three partial, one refuted by its author. |
| 3:24 | Both answer columns are mine. 13 of 15 is not agreement between two readers. |
| 3:35 | A check is estimated at $486; nobody has been paid or timed. On a $10,000 grant that is 5.4%. |
| 3:53 | No outside reader, no pool and no funder exist yet. Everything here was run by one person. |
| 4:04 | The blind mode hides my answers, not the Manifund page. That is the next step: the first number that would not be mine. |

If someone has used the blind mode by the time you submit, change the last line to say what
happened: who, how many answers matched, how many minutes. Do not say they were blind to the
page.

---

## 9. The next experiments

1. **Blind triage coding, on a frozen copy.** A mechanical sample rule (for example every Manifund project marked complete in a date range, in posting order), rules frozen, one outside person coding from a saved copy of the proposal text so the live updates cannot leak the outcome. Report the track against the outcome even if it shows nothing. The page's blind mode does this for the seven; a real test needs fifteen to twenty proposals nobody has coded.
2. **Blind outcome reading, timed.** Two outside readers on the same grants. This replaces 13 of 15 with agreement between people and $486 with measured minutes.
3. **A prospective test.** Code proposals whose outcomes nobody knows and read them six months later. Nothing shorter can show the triage predicts.
4. **One funder, one round.** Agree the stop-log window, the refund rule and who sees embargoed names before the round opens.

---

## 10. Judging criteria, mapped

**65%, likely to solve the problem.** What works in the file: a proposal goes from the claim
sheet to a reviewer's three answers to a ledger entry; the applicant's record changes the next
application's track, position and terms; a stop computes a refund from what was paid out, and on
a draw from the payments actually made; a silent stop can be answered once; an embargo masks the
row, the detail, the export and the file a reader downloads; a second person can be recorded,
timed, with the page stating what it cannot hide. What does not exist: anyone but the author. The
back-test is hindsight on seven proposals and does not sort the outcomes. The page prints that.

**25%, serious and neglected.** Coefficient Giving, GiveWell and Manifund all publish some form
of outcome or look-back, and all seven records here come from Manifund's own pages. The claim
made here is narrow: nobody asks, before funding, whether a proposal can be checked at all, and
nobody carries the applicant's last outcome into the next decision in a form a reviewer can
use. The three questions resemble ordinary milestone practice. The part that is not ordinary is
the link from the ledger row back into the next triage.

**10%, clarity.** Four screens in the order the work moves. Each tab prints the rule it runs.
The counts in the tiles and the findings are computed from the data in the file. Public, invented,
pending and unfunded rows are marked at the row and in the export, and a masked row stays masked
in the file whatever the screen shows.

---

## 11. Before you submit

1. **PUB-03 stop rule.** Open the proposal text on the live page. If the original proposal (not an update) contains a stop rule or canary, set `stop:1` again in the PUB-03 row of `index.html` and change "none of the seven wrote a stop rule" in the description and the script.
2. **PUB-03 signed date.** The page is printed as "agreement signed 4 Jul 2026, no payment date shown". If the live page does show a payment date, add it to `awardedOn` for that row.
3. **Pass A and pass B.** Both columns were changed together on PUB-04 after a review of the previous version. That is what the v2, v3 and v4 files show. If your process was different, correct the sentence. Do not describe the columns as independent.
4. **Try to get one outside person.** Send them `index.html`. They open the triage tab, type their name, start a blind session and export the JSON. You load it with "Choose File" on your copy. Do the same on the pilot tab if they have another half hour. Then update the three places listed in sections 3 and 8, and keep the caveat about the Manifund page.
5. Open `index.html` in Chrome and Safari. Click "Reset coding and demo entries", then walk the click path in section 8 once. With Funder view on, press Export public CSV and open the file: the masked row must stay masked.
6. Check the video length rule on the hackathon page, and whether the form wants a spoken voiceover. This cut is 4:19 with burned-in subtitles and the author's voice.
7. Paste the title, one line, description and AI disclosure from section 3.
8. Submit before Dec 14, 05:00 KST.

---

## 12. Korean quick checklist (사라 님용)

- **낼 것:** `index.html` + 새 영상 `cheap_to_be_wrong_demo.mp4`(4분 19초, 자막 burn-in, 본인 목소리) + 3번 섹션의 폼 문구와 AI 고지. 이전 영상들은 자막과 화면이 지금 파일과 안 맞아 못 씁니다.
- **v4.3에서 고친 것:** 화면만 정리했습니다. 글자를 키우고 진하게, 세 답변은 Yes/No 라벨로, "Why these answers"와 원장의 다섯 규칙은 눌러야 펼쳐지게, 블라인드 상자는 한 줄로 접고, 검증 탭은 숫자 타일을 맨 위로. 규칙·숫자·문장은 바꾸지 않았고 v4.2와 화면 글자를 전부 대조했습니다.
- **v4.2에서 고친 것:**
  1. stop-log 폼에서 지급 횟수를 바꾸면 "남은 회차" 숫자도 같이 바뀝니다(3회 지급이면 3회 미지급).
  2. 설명문의 환수 문장을 실제 계산(누적 지급 − 지출, 미지급분은 취소)대로 고쳤습니다.
  3. 지급 횟수·지급액·지출이 모두 로그를 내는 사람이 입력한 값이라는 점을 폼과 기록에 적었습니다.
  4. 영상에 이력 연동 장면을 넣었습니다: verified 이력이 있는 신청자가 점수 높은 신청자보다 앞서고, 미답변 silent stop은 보류됩니다.
  5. 대본에 "외부 판독자·풀·펀더 없음, 전부 한 사람이 돌린 것" 줄을 넣었습니다.
  6. 트랙 배지 "Standard 30/70" → "Standard track", 내보내기 `illustrative` → `invented`, 중단된 항목의 "not yet paid" → "never paid, cancelled".
- **v4.1에서 고친 것 넷(그대로 유지):** 공개 CSV는 Funder view와 무관하게 항상 마스킹 / 공개 상세의 해제일은 분기만 / 월별 지급 중단은 실제 지급 회차 기준 정산 / PUB-03의 7월 4일은 계약 서명일로 표기.
- **화면 숫자:** 7건 코딩, 불일치 3건, 채점 5건 중 verified 1·partial 3·refuted 1, claim held 2/5, 외부 사용 1/5, 두 열 13/15(87%), 평균 추정 검증비 $486(0.8%), $10,000 과제 5.4%, 손익분기 $24,300, 2% 적립으로 20건.
- **말하면 안 되는 것:** "독립 검증자 2명", "측정된 비용", "풀이 운영한다", "triage가 결과를 예측한다", "외부인은 결과를 몰랐다". 다 사실이 아닙니다.
- **제출 전 직접 확인할 것:** 11번 섹션 1~4번, 그리고 폼이 음성 내레이션을 요구하는지. 요구하면 8번 섹션 문장을 영상 위에 읽으면 됩니다.
