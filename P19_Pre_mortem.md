# Swiftline pre-mortem (as the Chief Risk Officer)
 
Scenario: it is 1 October 2027 and Swiftline has missed RC-1 (backlog of 3,200 not cleared and/or 95% within 15 business days in all three regions). Early-warning date: end of March 2027. Sources: Case Pack Parts A and B only; ten reasons, most likely first.
 
| # | Reason it failed | Evidence in the files | Early-warning sign measurable by 31 March 2027 |
|---|---|---|---|
| 1 | The fast lane never delivers the time saving because auto-approval is prohibited | A2 ("automatically approve"), A5 KYC-1, kickoff lines 2-3 (Rajat "the real saving", Thomas "let's not get into it") | No written KYC-1 ruling from Thomas Reid by 5 Feb 2027; if still open on 28 Feb, red |
| 2 | RC-1 is missed because completions only equal inflow, so the backlog never falls without extra people | B1 (1,554 completions vs 1,550 new requests; backlog "stable but not falling"), A5 RC-1 | No temporary analysts contracted by 15 Feb; backlog on 31 Mar still 3,200 |
| 3 | Supervisors hold the brief's dates and the regulator loses trust when the dates move | Kickoff line 1 ("told the regulator's supervisors informally"), A5 RC-1 monthly report from April | No written statement of which dates were given to supervisors, checked with Thomas Reid, by 5 Feb |
| 4 | MRM does not start on 19 April because the package is not complete or the evaluation used a draft model | A4 (validators booked to 18 Apr), A5 MRP-3, kickoff line 8 ("please don't send me a draft") | Final-model evaluation not complete by 9 Apr 2027 |
| 5 | DocuSense TPRM-4 starts late, so evaluation, shadow run and the first go-live wait 10-12 weeks (14 in history) | Kickoff line 7, A5 TPRM-4, B3 (vendor onboarding took 14 weeks) | Contract unsigned and TPRM submission incomplete by 31 Mar 2027 |
| 6 | The one-platform design must be redone for DR-2: EU residency redesign cost 7 weeks last time | Kickoff lines 4-6, A5 DR-2, B3 (collateral extraction +7 weeks) | No signed architecture with three regional instances by 5 Feb; London and US hosting not ordered by 31 Mar |
| 7 | The sanctions and PEP licence lapses on 31 July because nobody owns the renewal | A4 and B4 (expires 31 Jul 2027; 6 weeks), kickoff line 15 ("I think it's summer") | No named owner by 31 Mar; renewal not requested by 19 Jun |
| 8 | Key people are missing when needed: Sanya Kapoor on sabbatical, Ben Walsh and Sophie Lane not yet joined, Farida Sheikh part-time | B2, kickoff line 10 | No named cover for India, UK/EU and US rules by 31 Mar |
| 9 | The budget runs out with no contingency while schedules overrun by a median 1.52x | Kickoff line 11, A4, B3 (actual/planned median 1.52) | Monthly forecast on 31 Mar more than 10% above plan, or no contingency decision by 5 Feb |
| 10 | The monthly progress report to the regulator is missed or inaccurate because it has no owner | A5 RC-1 ("monthly progress report... from April 2027"); not mentioned in A2 | No named report owner by 31 Mar; April report not drafted by 15 Apr |
 
Note: reasons 1, 2 and 4 would each have missed RC-1 alone. Reason 2 is covered by the 39-analyst surge (C4); reasons 1, 4, 5 and 6 are covered by the re-baselined dates (C3).
