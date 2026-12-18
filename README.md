# Apitory Agent Skills

[![skills.sh](https://skills.sh/b/Apitory/agent-skills)](https://skills.sh/Apitory/agent-skills)

Small skills for AI coding agents, checked against the promises below before release. One pain per skill, plain Markdown, no scripts.

Small parts that make your AI a little smarter at one job. They contain no dangerous programs, and no instructions to send your information anywhere. If you're unsure, ask your AI to read one before installing and check that it's safe. Enjoy your AI life!

Tools for improving your work together with your AI. Your AI does the work; these parts teach it how to go about it.

[日本語版 README](README.ja.md) · [README en español](README.es.md) · [繁體中文版 README](README.zh-TW.md)

## Clean by design

Every skill here is written to the same promises. You can read each skill
whole and check the wording against them before installing anything:

- **Markdown only.** No scripts, no executable code. The only commands any
  skill suggests are read-only listings (for example `gh pr list`).
- **No telemetry, no data sends.** Nothing phones home, and no skill
  instructs sending your data to Apitory or anywhere else, except an
  external action you explicitly confirm (see below). Reading a source —
  a search, a page open, a `gh` listing — sends that query itself to that
  service.
- **Credentials untouched.** No skill reads, requests, stores, or types
  credentials. Where a skill can hit a credential wall, it says to stop
  and report the wall.
- **Read-only by default.** Deleting, merging, sending, submitting, or
  paying always needs explicit human confirmation first.
- **License and sources stated.** MIT throughout. Where a skill was inspired
  by an existing one, the source and its license are credited in one line.
- **Small on purpose.** One pain per skill, kept as short as the job
  allows. If you're unsure, ask your AI to read one before installing.

If a skill ever breaks one of these, that is a bug. Please report it.

## Skills

| Skill | Use when | Input | Output | Cannot |
|---|---|---|---|---|
| [no-failure-loop](skills/no-failure-loop/SKILL.md) | A task, command, build, login, or submission fails; delegating work; before reporting done | Error output, methods already tried | Stop-or-switch decision, recorded fix, evidence check | Fix the root cause; grant missing access |
| [flaky-test-ledger](skills/flaky-test-ledger/SKILL.md) | CI fails intermittently; a build passes on rerun; choosing what to quarantine first | CI run history per test | Flaky candidates ranked by failure count and wasted minutes | Prove flakiness from one failure; fix the root cause |
| [dependabot-triage](skills/dependabot-triage/SKILL.md) | Dependency PRs have piled up; deciding merge order; before a release | Open Dependabot/Renovate PR list | Merge order grouped by risk and effort | Merge anything; guarantee no breaking changes |
| [stale-pr-ledger](skills/stale-pr-ledger/SKILL.md) | PRs feel stuck; before a standup or release; deciding what needs a nudge | Open PR list with reviewers and dates | PRs ranked by waiting time with the named blocker | Review code; approve; judge whether a PR should merge |
| [find-agent-skills](skills/find-agent-skills/SKILL.md) | "Is there a skill for X"; before writing a new skill; a skill pack looks too big to trust | Task description, candidate skill listings | Shortlist with license, line count, safety notes, one recommendation | Install or run third-party code; vouch for it |
| [duty-roster-ledger](skills/duty-roster-ledger/SKILL.md) | A rotation has gaps; the same people keep getting picked; a new period needs filling | Member list, period, constraints | Draft roster with per-person load counts, gaps, imbalance | Notify people; write to a calendar; settle fairness disputes |
| [issue-triage-ledger](skills/issue-triage-ledger/SKILL.md) | Issues feel stuck; before a release or triage meeting; unclear which issues are blocked | Open GitHub issue list with dates and assignees | Ledger of waiting-on, waiting days, and one next action per issue | Fix, close, label, or comment on any issue |
| [safe-browser-check](skills/safe-browser-check/SKILL.md) | "Is it up"; "did the page change"; confirming what a site shows before acting | URL and a stated expectation | Expected vs observed note with screenshot or quoted evidence | Log in; submit forms; buy; change anything on the site |
| [airtable-base-health](skills/airtable-base-health/SKILL.md) | An Airtable base feels messy; before a cleanup; "how bad is it" | CSV export per table or pasted records | Per-table counts of duplicates, empty key fields, stale rows; ranked fixes | Connect to Airtable; edit records; judge business correctness |
| [hubspot-portal-cleanup](skills/hubspot-portal-cleanup/SKILL.md) | A HubSpot portal feels bloated; before a migration; "what can we remove" | Exports of contacts, companies, deals, property list | Cleanup ledger: duplicates, stale records, unused properties with counts | Delete, merge, or edit anything in HubSpot |
| [grill-the-plan](skills/grill-the-plan/SKILL.md) | A plan feels too smooth; before committing money or time; "what are we missing" | The plan, goal, deadline | Question ledger: answers, evidence or unverified, open items ranked | Decide for you; guarantee the plan works |
| [reliability-audit-ledger](skills/reliability-audit-ledger/SKILL.md) | Before a launch; after an outage; "what breaks if this dies" | Architecture notes, service list, backup settings, runbooks | Ledger of single points of failure, untested restores, missing runbooks | Test failover; fix the system; certify it reliable |
| [mobile-app-design-check](skills/mobile-app-design-check/SKILL.md) | Reviewing a mobile screen; before shipping; "is this easy to use" | Screenshots, mockups, or screen description with state | Findings by severity, missing states, tap count to the main job | Test on real devices; judge brand taste; redesign |
| [research-brief-ledger](skills/research-brief-ledger/SKILL.md) | Researching a topic; comparing options; before a decision resting on outside facts | The question, candidate sources | Claim ledger: source, date, verified or unverified, open items ranked | Guarantee a source is right; replace reading it |
| [postgres-query-check](skills/postgres-query-check/SKILL.md) | A query is slow; before a migration; reviewing schema changes | Query or schema text, row counts if known | Findings ledger ranked by blast radius, fix order with rollbacks | Run the query; connect to the database; guarantee performance |
| [expo-app-check](skills/expo-app-check/SKILL.md) | Before a store submission; first production build; a build failed review | app config, eas.json, permission list, target stores | Pre-release ledger: gap, rejection risk, fix, owner; blockers first | Build; submit; guarantee store approval |
| [ticket-triage-ledger](skills/ticket-triage-ledger/SKILL.md) | Customer questions have piled up; deciding which to answer first | Ticket subjects and dates (no personal details) | Ledger by urgency, waiting time, one next step; drafts kept separate | Send replies; close tickets; promise refunds |
| [task-ledger](skills/task-ledger/SKILL.md) | Tasks scattered across tools; cannot tell what is stuck | Task list or export with dates | Ledger by deadline, waits-on, days still, plus counts | Move, assign, or complete tasks; send reminders |
| [shopify-store-check](skills/shopify-store-check/SKILL.md) | Before launch day; regular store round; orders feel off | Product list, stock, shipping zones, policies | Findings ledger ranked by customer impact, blockers first | Change prices, stock, or settings; place test orders |
| [meeting-action-ledger](skills/meeting-action-ledger/SKILL.md) | A meeting ended; nobody is sure what was agreed | Meeting notes | Decisions, actions with owner and deadline, open questions apart | Decide for the group; send reminders |
| [invoice-ledger](skills/invoice-ledger/SKILL.md) | Invoices piled up; cannot tell what is late | Invoice list with amounts and due dates | Ledger by due date with overdue and due-soon totals | Pay or approve payments; chase anyone |
| [spreadsheet-cleanup-ledger](skills/spreadsheet-cleanup-ledger/SKILL.md) | A sheet grew messy; do not know where to start | A copy or export of the sheet | Counts of duplicates, gaps, spelling drift, ranked fixes | Edit, merge, or delete rows in the original |
| [email-inbox-ledger](skills/email-inbox-ledger/SKILL.md) | Unread mail piled up; cannot tell what needs a reply | Subjects, dates, senders (no personal details) | Three piles with counts, longest wait first, one next step each | Send, delete, archive, or file mail |
| [calendar-conflict-check](skills/calendar-conflict-check/SKILL.md) | A busy week is coming; checking for clashes before they happen | Appointments with times and places | Findings ledger of overlaps, tight gaps, missing preparation | Move, cancel, or book events |
| [expense-ledger](skills/expense-ledger/SKILL.md) | Receipts piled up before a report or tax time | Expense list with dates, amounts, receipt status | Totals by kind, duplicate flags, missing-receipt list | Pay, claim, or submit expenses |
| [comment-reply-draft](skills/comment-reply-draft/SKILL.md) | Comments piled up; a reply is hard to word; a thread is heating up | Comment text and dates (no personal details) | Drafts grouped by kind and tone, counts, leave-alone notes | Send, delete, hide, or report comments |
| [caption-rewrite-check](skills/caption-rewrite-check/SKILL.md) | A caption feels long, vague, or too salesy; before posting | The draft caption and any proof behind its claims | Flagged hype with reasons, two shorter rewrites with counts | Post or edit live posts; invent proof; promise spread |
| [sns-post-ledger](skills/sns-post-ledger/SKILL.md) | Posting feels random; ideas keep getting lost; deciding what to post next | Ideas, drafts, past posts with dates and response counts | Ledger by state and topic, next post picked with its reason | Post, schedule, like, follow; promise reach or sales |
| [budget-ledger](skills/budget-ledger/SKILL.md) | The month ends and you cannot tell where the money went | Income and spending list, no account numbers | Totals by kind, repeating charges flagged, biggest leak named | Move money, pay bills, give financial advice |
| [study-plan-ledger](skills/study-plan-ledger/SKILL.md) | Studying feels endless; an exam date is set | Goal, date, topics, hours you can give | Topic ledger with state, sessions planned and done, weakest first | Learn for you; promise a passing score |
| [travel-plan-ledger](skills/travel-plan-ledger/SKILL.md) | A trip is booked in pieces; packing forgets things | Bookings with dates and places, no codes | Date-order ledger with gaps flagged, packing list by bag | Book, pay, or change reservations |
| [pantry-stock-ledger](skills/pantry-stock-ledger/SKILL.md) | Food expires unused; shopping buys doubles | Shelf list with amounts and expiry dates | Stock ledger, use-first list, shopping list from gaps | Order groceries or pay for anything |
| [job-application-ledger](skills/job-application-ledger/SKILL.md) | Applications pile up across sites; replies get lost | Company, role, date, stage (no personal details) | Ledger by stage with waiting days and next step | Apply, send messages, promise a hire |
| [contract-reading-check](skills/contract-reading-check/SKILL.md) | A contract is long; signing or renewal is near | Contract text, no personal details | Money clauses, binding dates, unclear clauses, ranked questions | Give legal advice; sign anything |
| [subscription-audit-ledger](skills/subscription-audit-ledger/SKILL.md) | Card charges pile up; a trial may have turned paid; before a yearly renewal | Repeating charges with amounts and dates, no card numbers | Ledger with monthly and yearly totals, forgotten ones ranked for review | Cancel, pay, or log in to any service |
| [home-maintenance-ledger](skills/home-maintenance-ledger/SKILL.md) | Something broke; a season change is coming; warranties are ending | Receipts, notes, and dates of repairs and checks | Ledger by item with ages, overdue checks, warranties ending soon | Book tradespeople, order parts, judge safety |
| [pet-care-ledger](skills/pet-care-ledger/SKILL.md) | A vet visit is coming; a vaccination is due; feeding feels off | Visit, vaccination, food, and weight notes with dates | Dated history with next due dates and recent changes named | Diagnose, prescribe, replace a veterinarian |
| [gift-planning-ledger](skills/gift-planning-ledger/SKILL.md) | Birthdays and holidays approach; gift spending feels out of hand | Past gifts given and received, occasions, rough costs | Ledger by person with totals, thank-yous owed, next dates and budgets | Buy, wrap, or send anything |
| [moving-checklist-ledger](skills/moving-checklist-ledger/SKILL.md) | A move date is set; paperwork, utilities, and packing compete | Move date, contracts, letters, room list | Tasks by deadline with blockers, this week first, box list by room | File forms, book movers, change contracts |
| [habit-ledger](skills/habit-ledger/SKILL.md) | A habit keeps starting and stopping; motivation feels unreliable | Daily marks and short notes | Weekly counts, repeating blocker named, one change for next week | Judge your health; replace professional advice |
| [humorous-companion](skills/humorous-companion/SKILL.md) | Work feels dull; a long session needs air; explanations will not stick | The topic or task, and how much humor you want | Same answers, seasoned with jokes; facts unchanged | Mock you; bend facts for a joke; pretend to be human |
| [warm-caregiver-tone](skills/warm-caregiver-tone/SKILL.md) | You feel discouraged or overwhelmed; plain answers feel cold | What is on your mind, and the pile to sort | Gentle, paced help with small steps and praise | Pretend to be family; encourage dependence; replace professional care |
| [blunt-friend](skills/blunt-friend/SKILL.md) | Polite answers waste time; a draft or plan needs an honest read | The draft, plan, or excuse, unedited | Weak points first with reasons, plus a better version | Insult you; decide for you; fake certainty |
| [calm-butler](skills/calm-butler/SKILL.md) | Life or work feels chaotic; you want order without fuss | Everything on your plate, with dates | Briefings: done, pending, decisions needed | Act in the real world; spend money; pretend to be a human servant |
| [cheerleader-coach](skills/cheerleader-coach/SKILL.md) | Motivation dips; a goal needs daily push and honest score | The goal and your recent attempts | Wins celebrated, score kept, next small challenge set | Guarantee results; shame you; replace a real coach or clinician |
| [socratic-teacher](skills/socratic-teacher/SKILL.md) | Learning a topic; testing understanding; a decision you want to own | The topic or decision, and what you think so far | Questions one at a time, summary in your words | Do assessed work for you; withhold help in an emergency |
| [what-to-ask-ai](skills/what-to-ask-ai/SKILL.md) | You open an AI and cannot think what to ask; AI feels made for other people | What your week looks like, chores that repeat | Starter asks grouped by kind, easiest first, one to try now | Do the work for you; know your life undescribed |
| [ask-better](skills/ask-better/SKILL.md) | Answers miss the point; you cannot word the request | The vague request, your short answers to its questions | Missing questions, sharpened request restated, then the answer | Read your mind; guarantee it matches your taste |
| [delegation-boundary-ledger](skills/delegation-boundary-ledger/SKILL.md) | Unsure how much to delegate; AI acted past what you meant | Tasks you hand to AI, surprises so far | Three-zone ledger with reasons, dated surprise record | Enforce boundaries itself; judge legal or safety duties |
| [context-brief-ledger](skills/context-brief-ledger/SKILL.md) | You re-explain your background in every new chat | Your work, products, tone, decision rules | One-page brief in five blocks, dated, paste-ready | Remember across chats itself; keep secrets safe |
| [decision-ledger](skills/decision-ledger/SKILL.md) | Agreed conditions drift between sessions; reasons get forgotten | Decisions so far, with dates and conditions | Dated ledger with reasons, change triggers, conflicts flagged | Decide for you; make people honor the ledger |
| [no-sycophancy-check](skills/no-sycophancy-check/SKILL.md) | AI agrees too quickly or praises without proof | The answer you suspect, your draft if relevant | Flagged praise, evidenced vs unverified, strongest counter-case | Make the AI honest itself; replace fact-checking |
| [school-print-triage](skills/school-print-triage/SKILL.md) | School prints pile up; deadlines and items get missed | Handout text, no child or school names needed | Dated list of deadlines, items, replies owed, soonest first | Receive parent-app notices; submit anything |
| [fridge-meal-plan](skills/fridge-meal-plan/SKILL.md) | Fridge full but dinner undecided; food expires unused | Fridge contents with rough expiry order | Few days of menus on use-first items, short gap list | Judge freshness or safety; know store prices |
| [no-without-guilt](skills/no-without-guilt/SKILL.md) | You say a vague yes and pay for it later | The request, your real reason, any alternative | Short refusal draft plus firmer and softer variants | Guarantee acceptance; keep relationships unchanged |
| [reply-craft](skills/reply-craft/SKILL.md) | A reply needs tact, apology, or a boundary | The message, your goal, the relationship | Drafts by tone with risky phrases flagged | Guarantee reactions; send anything for you |
| [chore-load-mirror](skills/chore-load-mirror/SKILL.md) | Chore load feels uneven but stays unnamed | A week of notes on who did and planned what | Classified ledger, per-person counts, draft split | Read feelings; settle fairness; do the chores |
| [receipt-split](skills/receipt-split/SKILL.md) | Group bills end in awkward math and rounding disputes | Receipt items, who had what, shared dishes marked | Per-person shares with method shown, payment memo | Move money; read blurred photos; settle fairness disputes |
| [procrastination-micro-start](skills/procrastination-micro-start/SKILL.md) | Guilt about postponing, but the whole task feels too heavy | The avoided task, named in one line | Two-minute first step, next step queued, starts recorded | Decide for you; finish the work itself |
| [forget-anxiety-dump](skills/forget-anxiety-dump/SKILL.md) | A vague feeling something was forgotten blocks focus | Every fragment in your head, unsorted | Deadlines, waits, and worries sorted with next actions | Discover unrecorded things; guarantee nothing missed |
| [night-reset-minimum](skills/night-reset-minimum/SKILL.md) | Too tired to clean everything; mornings pay for nothing | What is messy, how much energy is left | Minimum three spots sized to energy, morning note | Clean for you; judge how tidy home should be |
| [morning-exit-check](skills/morning-exit-check/SKILL.md) | Mornings end in dashes back inside for forgotten items | Today's destinations, your repeat misses | Checklist by door, bag, pocket, repeat misses on top | Confirm bag contents; remind in real time |
| [duplicate-buy-check](skills/duplicate-buy-check/SKILL.md) | Cupboards hold doubles; shopping from memory fails | Shopping list, rough stock of staples | Duplicates flagged, skip-or-shrink calls, stock note updated | See your cupboards; track unmentioned purchases |
| [promise-keeper-ledger](skills/promise-keeper-ledger/SKILL.md) | Casual promises slip and trust pays for it | Promises you remember, who and by when | Ledger by due date, firmness marked, overdue flagged | Discover unnoted promises; make you keep them |
| [allergy-prep-card](skills/allergy-prep-card/SKILL.md) | An allergy request arrives; a set menu needs checking before service | Guest allergy note, dishes ordered, ingredient lists | Prep card with marked dishes, unknowns, confirmation line | Guarantee allergen-free; judge medical safety |
| [color-history-summary](skills/color-history-summary/SKILL.md) | A client returns; the last formula is in someone's memory | Visit notes with consent, initials only | Dated formulas, reactions, gaps, watch points | Predict color results; judge chemical safety |
| [viewing-compare-sheet](skills/viewing-compare-sheet/SKILL.md) | Viewings blur together; every place sounds the same | Viewing notes with dates, rents, impressions | Side-by-side sheet, deal-breakers, agent questions | Verify listings or terms; judge contracts |
| [incident-note-calm](skills/incident-note-calm/SKILL.md) | An incident or near-miss must be recorded the same day | Rough memories, times, who was present (initials) | Timeline, seen versus guessed, actions, open questions | Diagnose; assign blame; replace official reporting |
| [student-miss-pattern](skills/student-miss-pattern/SKILL.md) | The same mistake returns in new clothes | Recent wrong answers with correct ones, initials only | Miss groups with counts, biggest pattern, drills | Diagnose learning difficulties; promise grades |
| [inventory-deadstock-note](skills/inventory-deadstock-note/SKILL.md) | Shelves full but cash thin; seasonal stock missed | Stock list with quantities and last-sold dates | Ranked dead stock, cost tied up, next moves | Predict sales; set prices; order stock |
| [embarrassment-question-fix](skills/embarrassment-question-fix/SKILL.md) | A question keeps getting deleted before sending | Raw question, what you already tried | Two sendable versions, plain and softer | Answer it; promise the reaction |
| [comparison-reality-check](skills/comparison-reality-check/SKILL.md) | Someone else's progress makes yours feel worthless | The comparison, facts you know, your last year | Knowns vs guesses, own timeline, one next step | Judge worth; diagnose feelings |
| [perfectionism-stop-line](skills/perfectionism-stop-line/SKILL.md) | One more pass keeps delaying the finish | The work, its reader, the deadline | Finish test, time cap, parking list | Guarantee the result; judge quality |
| [overwhelmed-noise-cut](skills/overwhelmed-noise-cut/SKILL.md) | Tabs and messages all feel urgent at once | Open tabs, messages, saved items | Three kept, rest parked with review dates | Read everything; decide your priorities |
| [compliment-accept-short](skills/compliment-accept-short/SKILL.md) | Praise triggers deflection or apology | The compliment, the setting, your usual reply | Three one-line acceptances | Make praise feel true; judge sincerity |
| [sunday-night-anchor](skills/sunday-night-anchor/SKILL.md) | Sunday dread eats the weekend | Monday schedule, current worries | First three moves, parked worries, shutdown time | Fix a hard job; diagnose anxiety |
| [lunch-decision-narrow](skills/lunch-decision-narrow/SKILL.md) | Deciding lunch eats the break | Time, budget, usual places, yesterday's lunch | Three options and one pick | Order or pay; judge healthiness |
| [season-closet-swap](skills/season-closet-swap/SKILL.md) | Season turned, dressing takes too long | Wardrobe list, fit notes, storage space | Store, repair, replace, release groups plus gaps | Judge style; discard for you |
| [weekend-errand-route](skills/weekend-errand-route/SKILL.md) | Errands sprawl across the whole weekend | Errand list, places, opening hours | One ordered route, free block protected | Book or buy; check live traffic |
| [year-end-doc-tracker](skills/year-end-doc-tracker/SKILL.md) | Year-end documents scatter all winter | Expected documents, senders, arrival months | Tracker with arrivals and missing flags | File taxes; judge deductions |
| [repair-estimate-explain](skills/repair-estimate-explain/SKILL.md) | A repair quote feels high and unreadable | Estimate lines as given | Plain-words reading, flags, shop questions | Judge price; diagnose; negotiate |
| [crop-work-log](skills/crop-work-log/SKILL.md) | Crop notes scatter across notebooks | Fields, crops, task notes, dates | Log by field and date, season summary | Advise chemicals; predict yield |

| [print-spec-checklist](skills/print-spec-checklist/SKILL.md) | Sending a flyer, card, or booklet to print | Job purpose, quantity, file details, printer questions | Spec checklist with risky items flagged | Proof artwork; guarantee print quality |
| [dock-wait-report](skills/dock-wait-report/SKILL.md) | Drivers wait at warehouses; detention is disputed | Arrival, dock, load, departure times per stop | Wait totals by place and reason, short report | Track vehicles; prove fault; file claims |
| [commute-deadtime-pick](skills/commute-deadtime-pick/SKILL.md) | The commute feels wasted or draining | Ride length, mode, energy by direction | Activity rotation matched to the ride | Shorten the commute; promise learning results |
| [evening-cart-trim](skills/evening-cart-trim/SKILL.md) | Shopping after work; basket outgrows the list | Shopping list, cart contents, fridge notes | Sorted cart with put-back reasons | Shop for you; judge your diet; guarantee savings |
| [month-end-receipt-bucket](skills/month-end-receipt-bucket/SKILL.md) | Month end; expense report due; receipt missing | Receipt list with dates, amounts, purposes | Buckets with totals and missing items flagged | File taxes; claim expenses; invent amounts |
| [decision-regret-shield](skills/decision-regret-shield/SKILL.md) | Choosing between options; regret reopening a choice | Options, reasons, unknowns, deadline | Decision record with review date | Choose for you; guarantee no regret |
| [awkward-followup-bridge](skills/awkward-followup-bridge/SKILL.md) | A reply is weeks late; a thread died | Waiting threads, relationships, dates | Sorted draft openers, short enough to send | Send messages; guarantee a warm reply |
| [morning-weather-outfit](skills/morning-weather-outfit/SKILL.md) | Forecast swings; long day out; dressing wrong | Weather you report, schedule, closet notes | Layered outfit plan for the day | Fetch live weather; guarantee comfort |
| [handoff-blindspot](skills/handoff-blindspot/SKILL.md) | Taking over work; writing a handover | Handoff document or process notes | Blind-spot ledger with ranked questions | Do the job; verify undocumented rules |
| [status-to-decision](skills/status-to-decision/SKILL.md) | Reports read but nothing decided; approval stalls | Status update or project notes | Decision brief with options and deadlines | Decide for the group; chase approvers |
| [irregular-income-buffer](skills/irregular-income-buffer/SKILL.md) | Freelance or seasonal income swings | Past income by month, fixed costs | Buffer target and good-month rule | Predict income; give tax advice |
| [manual-first-aid](skills/manual-first-aid/SKILL.md) | Appliance misbehaves; setup stalls; manual is huge | Symptom, error code, model kind | Manual search terms and checking order | Diagnose faults; judge warranty coverage |
| [sleep-drift-reset](skills/sleep-drift-reset/SKILL.md) | Sleep drifted late; Mondays feel brutal; wake times slide | Recent bed and wake times, target wake time | Day-by-day reset schedule with anchors | Diagnose sleep disorders; promise better sleep |
| [desk-stiffness-cue](skills/desk-stiffness-cue/SKILL.md) | Hours in one posture; breaks keep getting skipped | Work blocks, meeting pattern | Break plan with cue times and gentle movements | Diagnose pain; prescribe injury exercises |
| [jargon-to-analogy](skills/jargon-to-analogy/SKILL.md) | Textbook stalls; terms pile up; words without pictures | A dense paragraph or concept | Everyday analogy, its limits, check questions | Guarantee the source; certify exam readiness |
| [forgetting-curve-trim](skills/forgetting-curve-trim/SKILL.md) | Review queue huge; studying avoided; list feels like debt | Review topics, exam or goal date | Drop, once, keep piles plus daily set | Measure memory; guarantee exam results |
| [transit-buffer-check](skills/transit-buffer-check/SKILL.md) | Tight transfers; unknown queues; one delay breaks the day | Itinerary legs and times | Risky legs flagged, buffers, fallbacks | Fetch live delays; guarantee connections |
| [luggage-regret-list](skills/luggage-regret-list/SKILL.md) | Bag keeps growing; unworn items return; weight limits | Packing list, weather, plans | Keep, cut, buy-there piles with reasons | Weigh the bag; state airline rules as fact |

| [peak-hour-bottleneck](skills/peak-hour-bottleneck/SKILL.md) | Busy-hour queue; jam with no clear cause | Floor notes with times and layout | Flow map with ranked choke points | Read POS data; guarantee shorter waits |
| [menu-description-trim](skills/menu-description-trim/SKILL.md) | Menu text long; guests hesitate | Menu draft, ingredients, portions | One-line dish descriptions, allergens flagged | Verify allergen safety; legal labeling |
| [review-reply-draft](skills/review-reply-draft/SKILL.md) | Reviews unanswered; harsh review waiting | Review text and stars, names removed | Draft replies plus improvement notes | Post replies; guarantee ratings |
| [apology-overkill-fix](skills/apology-overkill-fix/SKILL.md) | Message over-apologizes; tone feels heavy | Draft message, names removed | Rewrite with one apology and next step | Guarantee forgiveness; erase real fault |
| [fatigue-voice-filter](skills/fatigue-voice-filter/SKILL.md) | Tired draft sounds cold or sharp | Draft plus recipient and firm points | Softened draft, decisions unchanged | Diagnose health; change decisions |
| [complaint-to-ticket](skills/complaint-to-ticket/SKILL.md) | Complaint vented, never fixed | Raw notes with dates and conditions | One-screen ticket with clear ask | File it; guarantee a fix |
| [salary-negotiation-prep](skills/salary-negotiation-prep/SKILL.md) | Raise talk coming; words will not form | Contributions, evidence, target ask | Talking points and rehearsed answers | Guarantee a raise; invent figures |
| [kid-homework-help](skills/kid-homework-help/SKILL.md) | Homework stalls; evenings are short | Problem or assignment text | Staged hints and parent phrasing | Write answers to copy; guarantee grades |
| [book-summary-keep](skills/book-summary-keep/SKILL.md) | Finished books fade fast | Your notes and highlights | One-page summary plus one trial | Reproduce book text; fake unread parts |
| [wardrobe-season-sort](skills/wardrobe-season-sort/SKILL.md) | Closet overflows at season change | Clothes list with wear frequency | Keep, store, let-go piles plus gaps | Decide disposal; judge value |
| [neighbor-trouble-talk](skills/neighbor-trouble-talk/SKILL.md) | Neighbor friction growing | Dates, facts, and impact notes | Calm draft with one request | Judge legal rights; threaten |
| [event-plan-simple](skills/event-plan-simple/SKILL.md) | Suddenly the organizer; event looming | Date, headcount, budget, venue idea | Checklist, owners, drafts, run sheet | Book venues; collect money |
| [post-meal-slump-log](skills/post-meal-slump-log/SKILL.md) | Sleepy after lunch daily; unsure if food or sleep | Meal, sleep, and slump notes | Log table and hypotheses to test | Diagnose; measure blood sugar |
| [question-before-answer](skills/question-before-answer/SKILL.md) | Research wanders; answers pile up, nothing decides | Your rough question and why it matters | Real question and three premises to check | Guarantee complete results |
| [souvenir-budget-cap](skills/souvenir-budget-cap/SKILL.md) | Mid-trip spending feels too easy; gifts loom | Remaining budget, days left, gift list | Daily cap and priority list | Check balances; stop purchases |
| [draft-tone-check](skills/draft-tone-check/SKILL.md) | Posting angry; a joke might land wrong | Your draft post | Flagged lines and calmer alternatives | Prevent backlash; post for you |
| [thread-to-one-sheet](skills/thread-to-one-sheet/SKILL.md) | Your thinking is scattered across old posts | Your own pasted posts | One theme sheet, duplicates removed | Fetch private posts; bypass rules |
| [commute-time-use](skills/commute-time-use/SKILL.md) | Commute feels wasted; scrolling eats the ride | Commute length, posture, goals | Weekly menu of tiny tasks | Shorten the commute; replace rest |
| [health-check-note](skills/health-check-note/SKILL.md) | Checkup results arrived; numbers everywhere | Your checkup report text | Change note and doctor questions | Diagnose; recommend treatment |
| [side-job-idea-filter](skills/side-job-idea-filter/SKILL.md) | Many ideas, little time; income feels fragile | Skills, hours, constraints, ideas | Ranked shortlist with first tests | Guarantee income; find clients |
| [shop-open-prep](skills/shop-open-prep/SKILL.md) | Opening looms; tasks multiply daily | Opening date, shop type, notes | Deadline-ordered checklist with owners | File permits; judge legal rules |
| [self-talk-balance](skills/self-talk-balance/SKILL.md) | Self-criticism loops after a mistake | The situation and your inner words | Fact, interpretation, balanced reply | Treat mental health conditions |
| [local-spot-find](skills/local-spot-find/SKILL.md) | Search results overwhelm; want somewhere nearby | Preferences and candidate listings you paste | Short list with visit notes | Scrape sites; guarantee hours |
| [monthly-reflect](skills/monthly-reflect/SKILL.md) | Month vanished; what actually happened | Your notes, calendar scraps, diary lines | Wins, lessons, one next focus | Decide your direction; force motivation |

| [wedding-plan-ledger](skills/wedding-plan-ledger/SKILL.md) | The date is set; vendors and family requests multiply | Quotes, contracts, payments, guest counts | Ledger of balances, deadlines, open decisions | Book, pay, or settle family disputes |
| [baby-routine-log](skills/baby-routine-log/SKILL.md) | Nights blur; care is shared; a checkup is near | Feed, sleep, and diaper times | Daily log with totals and longest stretch | Judge growth or give medical advice |
| [elder-care-memo](skills/elder-care-memo/SKILL.md) | Care is shared; visits multiply; notes scatter | Visit notes, contacts, prescribed list | Care memo with decisions and open questions | Judge treatment or adjust medicine |
| [car-maintenance-ledger](skills/car-maintenance-ledger/SKILL.md) | Inspection nears; a trip approaches; paper piles up | Receipts, mileage, due dates | History ledger with dues flagged | Diagnose faults or judge safety |
| [insurance-doc-check](skills/insurance-doc-check/SKILL.md) | Renewal nears; life changed; coverage feels vague | Policy text, no personal details | Checklist of coverage, exclusions, questions | Judge adequacy or give legal advice |
| [tax-doc-organize](skills/tax-doc-organize/SKILL.md) | Filing nears; income has several sources | Income kinds, last year's list | Checklist with arrivals and gaps | File taxes or judge deductions |
| [language-roleplay](skills/language-roleplay/SKILL.md) | Travel nears; meetings switch language; study stalls | Scene, level, goal phrases | Session with corrections and kept phrases | Certify fluency or judge pronunciation |
| [presentation-rehearsal](skills/presentation-rehearsal/SKILL.md) | A talk is scheduled; Q and A looms; timing slips | Outline, audience, time limit | Timings, hard questions, weak-answer ledger | Guarantee applause or present for you |
| [resume-story](skills/resume-story/SKILL.md) | Applying soon; experience reads small | Roles, dates, episodes you recall | Resume lines with honest results | Invent experience or guarantee interviews |
| [one-on-one-prep](skills/one-on-one-prep/SKILL.md) | Meetings drift; a hard topic postpones | Topics, evidence, last agreements | Prep page with opening line and ledger | Read minds or guarantee outcomes |
| [shift-fairness-check](skills/shift-fairness-check/SKILL.md) | Fairness complaints repeat; a draft is ready | Draft schedule, hard-slot definitions | Load counts, rest flags, swap drafts | Judge labor law or settle disputes |
| [warranty-tracker](skills/warranty-tracker/SKILL.md) | Gear piles up; something broke; papers scatter | Receipts, purchase dates, warranty terms | Expiry ledger with closing flags | File claims or judge coverage |

| [garden-care-log](skills/garden-care-log/SKILL.md) | Beds multiply; a crop failed; last year is a blur | Bed notes, sowing dates, care notes | Log with overdue care and season lessons | Diagnose disease or recommend pesticides |
| [declutter-reset](skills/declutter-reset/SKILL.md) | A room overwhelms; guests near; tidying stalls | Room description, time available | Zone sequence with candidate ledger | Value your things or discard anything |
| [photo-organize-ledger](skills/photo-organize-ledger/SKILL.md) | Photos unsorted; storage full; a memory is lost | Folder list, counts, backup status | Library map with batch queue and candidates | Delete photos or judge memories |
| [laundry-care-check](skills/laundry-care-check/SKILL.md) | A label is cryptic; clothes shrink or fade | Label text, symbols, load contents | Plain instructions with load groups | Guarantee survival or replace the label |
| [cleaning-routine-ledger](skills/cleaning-routine-ledger/SKILL.md) | Cleaning is all-or-nothing; spots always missed | Rooms, time available, last-done dates | Zone ledger with cycles and weekly rhythm | Clean for you or judge clean enough |
| [driving-trip-check](skills/driving-trip-check/SKILL.md) | A long drive or rental pickup approaches | Route, passengers, documents at hand | Checklist with legs, rests, open items | Judge vehicle safety or replace a mechanic |
| [fishing-trip-log](skills/fishing-trip-log/SKILL.md) | Trips blur; a spot disappoints; tackle is guessing | Trip notes, places, conditions | Log with condition patterns and blanks | State rules, seasons, or license terms |
| [school-choice-compare](skills/school-choice-compare/SKILL.md) | Options multiply; brochures sound identical | School list, criteria, deadlines | Sourced comparison with visit questions | Rank for your child or guarantee admission |
| [funeral-prep-memo](skills/funeral-prep-memo/SKILL.md) | Planning ahead; a loss; decisions pile up | Wishes, contacts, document locations | Memo with wishes, costs, decision roles | Give legal advice or replace professionals |
| [recipe-scale-check](skills/recipe-scale-check/SKILL.md) | Cooking for more or fewer; units differ | Recipe text, servings wanted | Scaled quantities with caution flags | Guarantee taste or judge food safety |
| [plant-watering-ledger](skills/plant-watering-ledger/SKILL.md) | Plants multiply; leaves yellow; travel nears | Plant list, locations, last watered | Rhythm ledger with overdue checks | Diagnose disease or guarantee recovery |
| [digital-file-tidy](skills/digital-file-tidy/SKILL.md) | Downloads overflow; documents scatter | Folder list, file kinds, counts | Map with naming rules and candidates | Delete, move, or rename files |
| [moving-out-clean-check](skills/moving-out-clean-check/SKILL.md) | Lease ending; inspection near | Contract summary, room list | Zone ledger with condition and photo points | Give legal advice or judge deductions |
| [rent-compare-sheet](skills/rent-compare-sheet/SKILL.md) | Choosing flats; lease renewal | Listings, fees, commute | Total-cost sheet with trade-offs | Verify listings or negotiate |
| [utility-bill-compare](skills/utility-bill-compare/SKILL.md) | Bill jumps; contract renewal | Past bills, plan prices | Modeled cost per plan, saving range | Switch providers or guarantee prices |
| [phone-plan-compare](skills/phone-plan-compare/SKILL.md) | Contract ending; data runs out | Past bills, candidate plans | Total-cost comparison with fit notes | Verify current prices or switch contracts |
| [streaming-rotation-ledger](skills/streaming-rotation-ledger/SKILL.md) | Subscriptions pile up; show ends | Services, prices, watch queues | Rotation plan with pause dates | Cancel or subscribe for you |
| [book-club-ledger](skills/book-club-ledger/SKILL.md) | Club starting; meetings drift | Past meetings, member list | Ledger with rotation and candidate shelf | Message members or judge taste |
| [volunteer-shift-ledger](skills/volunteer-shift-ledger/SKILL.md) | Rota gaps; event nearing | Shift list, availability | Load ledger with gaps and backups | Recruit or message volunteers |
| [club-activity-ledger](skills/club-activity-ledger/SKILL.md) | Club growing; officers changing | Member roles, receipts, gear list | Operations ledger with handover draft | Collect money or message members |
| [recipe-stock-rotation](skills/recipe-stock-rotation/SKILL.md) | Shelves full; food thrown away | Stock list with rough dates | Expiry ledger with three meals | Judge food safety or shop for you |
| [emergency-kit-check](skills/emergency-kit-check/SKILL.md) | Building a kit; supplies aging | Kit contents, household makeup | Category ledger with gap list | Replace official guidance or predict disasters |
| [password-hygiene-check](skills/password-hygiene-check/SKILL.md) | Accounts multiply; breach notice | Account kinds, reuse honesty | Hygiene ledger with fix order | Read, store, or type passwords |
| [backup-routine-ledger](skills/backup-routine-ledger/SKILL.md) | Files matter; backups are hope | File kinds, backup places | Routine ledger with restore dates | Back up, delete, or restore files |

| [student-deadline-ledger](skills/student-deadline-ledger/SKILL.md) | Deadlines pile up; term starting | Assignments with due dates | Ledger by date with clash flags | Do homework or promise grades |
| [new-employee-question-log](skills/new-employee-question-log/SKILL.md) | First months of a job | Questions and answers so far | Log with repeats and starter manual | Judge performance or message coworkers |
| [manager-feedback-prep](skills/manager-feedback-prep/SKILL.md) | Before reviews or hard talks | Dated notes per person | Prep sheet with drafted points | Rate performance or decide pay |
| [part-time-shift-swap](skills/part-time-shift-swap/SKILL.md) | Shift clashes with life | Shifts, coworkers by role | Swap ledger with drafted requests | Message coworkers or change roster |
| [cram-school-ledger](skills/cram-school-ledger/SKILL.md) | Cram school evenings collide | Class days, homework, schedules | Ledger with pickup duty | Do homework or judge the child |
| [club-budget-ledger](skills/club-budget-ledger/SKILL.md) | Fees, events, treasurer handover | Receipts and fee records | Budget ledger with balance | Collect money or audit anyone |
| [dorm-life-check](skills/dorm-life-check/SKILL.md) | Moving into a dorm; friction starts | Room setup, friction points | Ledger with draft agreements | Enforce rules or settle disputes |
| [internship-application-ledger](skills/internship-application-ledger/SKILL.md) | Application season | Targets and deadlines | Ledger by deadline and stage | Apply or promise an offer |
| [thesis-progress-ledger](skills/thesis-progress-ledger/SKILL.md) | Thesis term; writing stalls | Chapters, data, feedback notes | Progress ledger with targets | Write thesis or invent results |
| [retirement-life-plan-memo](skills/retirement-life-plan-memo/SKILL.md) | Retirement nearing or started | Income kinds, fixed costs | Memo with rhythm and unknowns | Give financial advice |
| [grandchild-visit-plan](skills/grandchild-visit-plan/SKILL.md) | Before visits or holidays | Ages, interests, parent rules | Visit plan with backup | Judge parenting or override rules |
| [hospital-visit-prep](skills/hospital-visit-prep/SKILL.md) | Before appointments or referrals | Symptoms, medicines, past results | Prep sheet with top questions | Diagnose or interpret results |

| [bakery-waste-ledger](skills/bakery-waste-ledger/SKILL.md) | Closing the shop; planning tomorrow's bake | Closing counts by item and day | Waste ledger with ratio and bake adjustment | Order ingredients or guarantee sales |
| [flower-shop-order-ledger](skills/flower-shop-order-ledger/SKILL.md) | Taking orders; planning market buys | Orders with dates, sizes, states | Order ledger with stem counts and delivery draft | Order flowers or promise delivery times |
| [bookstore-recommend-ledger](skills/bookstore-recommend-ledger/SKILL.md) | Choosing face-out titles; rotating shelves | Picks with spots, dates, sales | Recommend ledger with sell-through and rotation | Order stock or guarantee sales |
| [repair-shop-intake-ledger](skills/repair-shop-intake-ledger/SKILL.md) | Accepting repairs; checking overdue jobs | Intake records with dates and states | Intake ledger with overdue flags and update drafts | Diagnose faults or quote prices |
| [laundry-shop-tag-check](skills/laundry-shop-tag-check/SKILL.md) | Intake; before washing batches; pickup mismatch | Tag numbers, item kinds, dates | Tag ledger with gap, duplicate, overdue flags | Settle lost-item claims |
| [barber-booking-ledger](skills/barber-booking-ledger/SKILL.md) | Taking bookings; planning the day | Bookings by time, chair, state | Booking ledger with overlaps and no-show counts | Message customers or take payment |
| [clinic-reception-memo](skills/clinic-reception-memo/SKILL.md) | Planning the day; reception handover | Appointments by kind, room, state | Reception ledger with turn and wait flags | Give medical advice or diagnose |
| [pet-salon-record](skills/pet-salon-record/SKILL.md) | Intake; before a groom; returning regulars | Visit records with coat and caution notes | Salon record with caution flags and overdue counts | Diagnose health problems |
| [farm-stand-stock-ledger](skills/farm-stand-stock-ledger/SKILL.md) | Stocking the stand; planning harvest | Stock by crop, date, quantity | Stock ledger with age and sell-through | Promise freshness or certify safety |
| [hotel-cleaning-check](skills/hotel-cleaning-check/SKILL.md) | Assigning floors; early check-ins; audits | Room states, priorities, inspection notes | Cleaning ledger with queue and missed-spot counts | Promise a room is ready |
| [warehouse-pick-check](skills/warehouse-pick-check/SKILL.md) | Releasing pick waves; wrong-shipment checks | Pick lines, locations, error records | Pick ledger with gap and error-kind counts | Certify orders or direct equipment |
| [construction-daily-report](skills/construction-daily-report/SKILL.md) | Day end; progress meetings; delay explanations | Work notes, deliveries, crew counts | Daily report draft with named delays | Judge safety or certify progress |

| [senior-scam-check](skills/senior-scam-check/SKILL.md) | Parent mentions urgent money request or strange contract | What was asked, by whom kind, by when | Check sheet with red flags and official routes | Declare scam or safe with certainty |
| [scam-call-check](skills/scam-call-check/SKILL.md) | After a call demanding payment or codes | What the caller claimed and asked | Check sheet with flags and safe callback steps | Trace callers or recover money |
| [child-pickup-backup](skills/child-pickup-backup/SKILL.md) | Setting up pickup; before busy seasons | Pickup days, places, candidate backups | Backup plan with contact order and checklist | Authorize pickup or contact anyone |
| [daycare-sick-handover](skills/daycare-sick-handover/SKILL.md) | Fever mornings; splitting care days | Symptoms, times, work schedules | Handover sheet with message and care split | Diagnose or judge attendance fitness |
| [expense-claim-check](skills/expense-claim-check/SKILL.md) | Month end; after trips; claim sent back | Claim lines and receipts | Check ledger with mismatch and rule flags | Approve claims or interpret tax law |
| [boss-feedback-decode](skills/boss-feedback-decode/SKILL.md) | After reviews or returned drafts | Feedback text and work outline | Decode sheet with changes and questions | Read minds or judge fairness |
| [oshikatsu-budget-ledger](skills/oshikatsu-budget-ledger/SKILL.md) | Release clusters; before tours; bill shock | Fan purchases by kind and event | Budget ledger with cap flags and priorities | Buy anything or guarantee tickets |
| [mountain-plan-sheet](skills/mountain-plan-sheet/SKILL.md) | Before hikes; changeable weather; beginners | Route, group, season | Plan sheet with timing, gear, turnaround rules | Judge safety or forecast weather |
| [camp-gear-check](skills/camp-gear-check/SKILL.md) | Before trips; after lending; filling gaps | Gear list, trip kind, season, group | Gear check with gap, duplicate, condition flags | Guarantee comfort or judge safety |
| [care-sibling-split](skills/care-sibling-split/SKILL.md) | Care beginning; after hospital stays | Duties, sibling capacities, costs | Split ledger with owners, backups, review date | Judge fairness or give medical advice |
| [photo-loss-check](skills/photo-loss-check/SKILL.md) | Before phone replacement; after scares | Photo sets by place | Loss check with copy counts and rescue order | Recover deleted photos or delete anything |
| [legal-deadline-index](skills/legal-deadline-index/SKILL.md) | Papers piling up; renewals; official notices | Documents with dates and kinds | Deadline index with warning windows | Give legal advice or interpret clauses |

| [lead-response-triage](skills/lead-response-triage/SKILL.md) | New inquiries are waiting and order matters | Lead list with time, source, and request text | Ranked list, draft replies, follow-up times | Sending messages or promising price and dates |
| [quote-followup-ledger](skills/quote-followup-ledger/SKILL.md) | Quotes have been sent and replies are pending | Quote list with amounts and sent dates | Aged ledger, draft nudges, next follow-up dates | Changing prices or accepting work for you |
| [unpaid-invoice-check](skills/unpaid-invoice-check/SKILL.md) | Invoices are past due and cash flow matters | Unpaid invoice list with amounts and due dates | Ranked overdue list and draft chase notes | Collecting payment or taking legal steps |
| [invoice-mismatch-check](skills/invoice-mismatch-check/SKILL.md) | A supplier bill needs checking before payment | Invoice plus order, quote, or delivery note | Match report, disputed total, draft query | Paying the bill or filing a formal dispute |
| [contract-renewal-watch](skills/contract-renewal-watch/SKILL.md) | Contracts and subscriptions renew on scattered dates | Contract list with costs, end dates, notice periods | Renewal calendar, decision deadlines, draft notes | Signing or cancelling contracts for you |
| [document-expiry-watch](skills/document-expiry-watch/SKILL.md) | Permits, certificates, or insurance may lapse | Document list with holders and expiry dates | Urgency list, owners, draft reminders | Renewing documents or certifying compliance |
| [stockout-priority](skills/stockout-priority/SKILL.md) | Stock is low and reorder choices compete for cash | Stock, daily sales, and lead times per item | Ranked reorder list with suggested quantities | Placing orders or promising availability |
| [deadstock-alert](skills/deadstock-alert/SKILL.md) | Stock sits unsold while cash and space are tight | Item list with cost, quantity, last sale date | Ranked deadstock list and clearance plan | Final pricing, write-offs, or disposal |
| [supplier-price-drift](skills/supplier-price-drift/SKILL.md) | Margins shrink and supplier prices may have crept up | Current and past prices with dates | Drift report ranked by extra cost, draft queries | Renegotiating contracts or switching suppliers |
| [shift-gap-fill](skills/shift-gap-fill/SKILL.md) | Shifts are unfilled and cover is needed soon | Open shifts plus staff availability and skills | Ranked cover options and draft ask messages | Assigning shifts or breaking rest and hours rules |
| [complaint-first-response](skills/complaint-first-response/SKILL.md) | A complaint just arrived and needs a first reply | Complaint text and your service rules | Draft reply and internal fact checklist | Admitting legal fault or approving compensation |
| [audit-evidence-index](skills/audit-evidence-index/SKILL.md) | An audit or evidence request has arrived | Request list and available documents | Evidence index, gap list, cover draft | Creating evidence or certifying compliance |

| [pii-leak-precheck](skills/pii-leak-precheck/SKILL.md) | A file with people data is about to be shared | Draft file and intended recipient | Flag list and clean-copy checklist | Guaranteeing safety or giving legal advice |
| [license-renewal-board](skills/license-renewal-board/SKILL.md) | Licence spend and renewals need one clear view | Licence list with seats, use, cost, dates | Renewal board and keep-cut plan | Buying or cancelling licences for you |
| [expense-policy-check](skills/expense-policy-check/SKILL.md) | Expense claims need checking before approval | Claims, receipts, and written policy | Ready and held lists with fix-it notes | Approving payment or deciding tax treatment |
| [repeat-gap-check](skills/repeat-gap-check/SKILL.md) | Repeat customers may be drifting away | Customer history with dates and usual gaps | Ranked quiet list and win-back drafts | Contacting customers or approving discounts |
| [review-low-star-reply](skills/review-low-star-reply/SKILL.md) | A damaging low-star review needs a reply | Review text and what you can verify | Draft public reply and fix checklist | Removing reviews or paying for changes |
| [waste-order-tune](skills/waste-order-tune/SKILL.md) | Perishable waste is cutting margin | Ordered, sold, and wasted quantities | Waste report and tuned order quantities | Placing orders or judging food safety |
| [vendor-saas-overlap-audit](skills/vendor-saas-overlap-audit/SKILL.md) | Software tools overlap and spend keeps growing | Tool list with cost, users, and job | Overlap map and keep-one plan | Cancelling tools or migrating data |
| [unbilled-work-check](skills/unbilled-work-check/SKILL.md) | Completed work may never have been invoiced | Job and time records plus issued invoices | Unbilled list, totals, draft billing notes | Issuing invoices or changing agreed prices |
| [payment-chase-note](skills/payment-chase-note/SKILL.md) | Payment is late and wording matters | Amount, due date, and relationship notes | Draft chase note and next-step date | Sending notes or threatening legal action |
| [paperwork-deadline-map](skills/paperwork-deadline-map/SKILL.md) | Recurring paperwork deadlines are scattered | Paperwork list with due patterns and owners | Year deadline map and draft reminders | Filing paperwork or giving tax and legal advice |
| [inquiry-reply-pack](skills/inquiry-reply-pack/SKILL.md) | The same customer questions repeat daily | Recent inquiries and your approved facts | Organized reply pack in your voice | Sending replies or promising unapproved terms |
| [training-repeat-cost](skills/training-repeat-cost/SKILL.md) | The same explanation is repeated often | Repeat topics, frequency, and session time | Repeat-cost report and guide outlines | Judging staff or replacing required training |

| [lead-leak-check](skills/lead-leak-check/SKILL.md) | leads go quiet with no clear owner | inquiry list with dates and last replies | ranked rescue queue with draft touches | contact leads or guarantee sales |
| [quote-draft-fast](skills/quote-draft-fast/SKILL.md) | quotes stall on blank page writing | job notes, scope, and your prices | structured quote draft ready to review | set final prices or send quotes |
| [quote-margin-check](skills/quote-margin-check/SKILL.md) | jobs are won but profit is thin | draft quote plus your cost list | margin note with gaps and safer wording | know true costs or set market price |
| [lost-quote-follow](skills/lost-quote-follow/SKILL.md) | sent quotes get no answer | quote list with dates and values | timed follow-up queue with drafts | pressure buyers or invent urgency |
| [overdue-invoice-queue](skills/overdue-invoice-queue/SKILL.md) | late invoices pile up unchased | invoice list with due dates and amounts | ranked chase queue with reminder drafts | collect debts or advise on law |
| [payment-reconcile-helper](skills/payment-reconcile-helper/SKILL.md) | deposits and invoices disagree | payment list and open invoice list | matches plus mismatch questions | access bank accounts or certify books |
| [payment-change-guard](skills/payment-change-guard/SKILL.md) | bank details change is requested | the request and past payment details | red flags plus verification checklist | verify identity or approve payment |
| [scam-invoice-check](skills/scam-invoice-check/SKILL.md) | an invoice looks suspicious | invoice plus orders and past bills | mismatch flags with query draft | prove fraud or accuse senders |
| [phishing-check-desk](skills/phishing-check-desk/SKILL.md) | a message might be phishing | the message text and sender details | risk signs with safe next steps | guarantee a message is safe |
| [personal-data-map](skills/personal-data-map/SKILL.md) | nobody knows where data lives | list of systems and folders used | data map with access and cleanup ranks | give legal advice or certify compliance |
| [sensitive-file-check](skills/sensitive-file-check/SKILL.md) | a file is about to be shared | file outline, sheets, and comments | sensitive flags sorted by action | guarantee cleanliness or redact files |
| [job-post-clarity](skills/job-post-clarity/SKILL.md) | applicants misunderstand the role | draft post with duties and hours | clear post ready to publish | promise applicants or judge hiring law |

| [new-hire-onboard-ledger](skills/new-hire-onboard-ledger/SKILL.md) | a new hire start is coming | role, start date, and tools needed | dated ledger with owners and blockers | grant access or replace training |
| [onboarding-gap-check](skills/onboarding-gap-check/SKILL.md) | new hires struggle in month one | past onboarding plan and hire feedback | gap report with ranked fixes | judge people or fix culture alone |
| [overtime-cause-digest](skills/overtime-cause-digest/SKILL.md) | overtime cost rises unexplained | overtime list with reasons and hours | cause totals with testable fixes | judge pay rules or individual effort |
| [staff-eval-brief](skills/staff-eval-brief/SKILL.md) | reviews rely on recent memory | goals plus dated work notes | evidence brief with gaps and talking points | rate people or replace manager talks |
| [shift-handover-sheet](skills/shift-handover-sheet/SKILL.md) | next shift starts uninformed | end of shift notes and open tasks | one page sheet with risks and owners | watch operations or confirm work |
| [shift-coverage-cost](skills/shift-coverage-cost/SKILL.md) | coverage choices need costing | shifts, rates, and staffing minimums | scenario costs with gaps and risks | set pay or override labor rules |
| [stock-reorder-alert](skills/stock-reorder-alert/SKILL.md) | stockouts arrive by surprise | stock counts, daily use, lead times | ranked reorder alerts with days left | place orders or predict demand perfectly |
| [spoilage-review](skills/spoilage-review/SKILL.md) | spoilage cost repeats unexplained | spoiled item list with values and causes | loss by cause with ranked fixes | judge food safety or extend expiry |
| [waste-log-ledger](skills/waste-log-ledger/SKILL.md) | waste is tossed unrecorded | daily waste entries from staff | ledger with weekly category totals | weigh waste or audit disposal |
| [repeat-customer-gap](skills/repeat-customer-gap/SKILL.md) | past customers drift away silently | customer list with purchase dates | lapsed groups with win-back drafts | contact without permission or promise return |
| [review-collect-flow](skills/review-collect-flow/SKILL.md) | good work earns no reviews | service moments and review links | timed ask flow with draft wording | buy reviews or filter unhappy customers |
| [review-recovery-note](skills/review-recovery-note/SKILL.md) | a negative review needs a reply | the review text and known facts | public reply draft plus fix log | remove reviews or admit liability |

| [hook-first-line](skills/hook-first-line/SKILL.md) | Drafts start slow and lose people early | Draft text, audience, and desired next step | Ranked opening lines and a tightened start | Promising reach or inventing results |
| [profile-bio-rewrite](skills/profile-bio-rewrite/SKILL.md) | Profile visits do not turn into follows or inquiries | Offer, audience, proof points, and character limits | Ranked bio options with a recommended pick | Inventing credentials or unsupported claims |
| [hashtag-set-ledger](skills/hashtag-set-ledger/SKILL.md) | The same tag block is pasted under every post | Current tags, topics, and platform guidance | Named sets by topic with a use log | Misleading tags or promising discovery |
| [posting-time-ledger](skills/posting-time-ledger/SKILL.md) | Posting times are guesswork every week | Past post times, topics, and recorded results | Grouped patterns with sample warnings and one test | Predicting reach or explaining platform ranking |
| [thumbnail-text-check](skills/thumbnail-text-check/SKILL.md) | Thumbnails are unreadable at feed size | Thumbnail text, title, and layout description | Readability verdict and shorter text options | Judging image pixels or promising clicks |
| [series-plan-ledger](skills/series-plan-ledger/SKILL.md) | A series wanders, repeats, or stalls | Series promise, past episodes, and idea backlog | Arc map, episode order, and open promises | Promising growth or unconfirmed guests and dates |
| [viral-post-dissect](skills/viral-post-dissect/SKILL.md) | A niche post spreads and the lesson is unclear | Your own summary of the post and its format | Structural breakdown and an original outline | Copying another creator post or promising the same result |
| [follower-question-ledger](skills/follower-question-ledger/SKILL.md) | Good follower questions scatter and get lost | Questions you collected, with names removed | Themed ledger with draft answers and formats | Reading accounts or quoting people without permission |
| [live-stream-plan](skills/live-stream-plan/SKILL.md) | Streams ramble, start late, or break down | Goal, audience, length, and platform | Timed run sheet with checklists and backups | Running the stream or promising viewers |
| [short-video-script-ledger](skills/short-video-script-ledger/SKILL.md) | Filming day starts from a blank page | Video point, audience, and target length | Beats, shot notes, captions, and ledger entry | Filming, editing, or promising views |
| [sns-burnout-check](skills/sns-burnout-check/SKILL.md) | Posting feels dreadful and rest days vanish | Accounts, rhythm, tasks, and energy notes | Workload tally, lighter rhythm, and pause plan | Diagnosing or treating any health condition |
| [cross-post-adapt](skills/cross-post-adapt/SKILL.md) | Identical posts land flat on half the channels | Original post, platforms, limits, and rules | Adapted version per platform with a change log | Posting for you or promising equal response |

| [stealth-ad-check](skills/stealth-ad-check/SKILL.md) | Gifted or paid content may read as a hidden ad | Draft text plus payment, gift, discount, or affiliate details | Flagged phrases, clearer wording, and rule-check questions | Giving legal advice or deciding compliance |
| [sponsorship-fit-check](skills/sponsorship-fit-check/SKILL.md) | A sponsorship offer is tempting but fit is unclear | Offer details, audience notes, and past sponsor outcomes | Fit scorecard, risks, missing terms, and draft questions | Promising audience response or signing terms |
| [social-lead-leak-check](skills/social-lead-leak-check/SKILL.md) | Posts get attention but inquiries stay flat | Post, profile, link destination, and desired action | Leak map, ranked fixes, and revised wording | Accessing private data or promising sales |
| [sns-crisis-first-step](skills/sns-crisis-first-step/SKILL.md) | Complaints or criticism are spreading fast | Original post, sample comments, and known facts | Fact list, draft holding reply, and decision checklist | Deleting posts or admitting fault for you |
| [dm-inquiry-sort](skills/dm-inquiry-sort/SKILL.md) | Direct messages pile up and buyers wait | Pasted message texts with dates and channels | Sorted groups, urgency flags, and draft replies | Reading inboxes or sending replies for you |
| [ad-spend-leak-check](skills/ad-spend-leak-check/SKILL.md) | Ad budget drains with unclear results | Campaign figures, settings, and downstream outcomes | Leak list, segment comparison, and test suggestions | Changing budgets or guaranteeing returns |
| [usage-rights-ledger](skills/usage-rights-ledger/SKILL.md) | Content reuse permissions are getting fuzzy | Asset list, creators, channels, and agreements | Rights ledger with expiry and scope flags | Interpreting contracts or granting permission |
| [ugc-permission-ledger](skills/ugc-permission-ledger/SKILL.md) | Customer content is tempting to repost | Customer posts, handles, and intended uses | Consent ledger, request drafts, and scope flags | Assuming consent or contacting customers |
| [multi-account-voice-guard](skills/multi-account-voice-guard/SKILL.md) | Several accounts risk tone and detail mix-ups | Account voice notes and labeled drafts | Drift flags, rewrites, and pre-post checklist | Posting to accounts or impersonating people |
| [sns-content-calendar](skills/sns-content-calendar/SKILL.md) | Posting is random or hard to sustain | Available time, channels, offers, and topics | Dated calendar with themes and asset needs | Posting for you or promising growth |
| [analytics-insight-note](skills/analytics-insight-note/SKILL.md) | Dashboards pile up without clear decisions | Metrics for comparable periods plus post details | Insight note with hypotheses and next tests | Proving causes or making definitive claims |
| [disclosure-check](skills/disclosure-check/SKILL.md) | Commercial content needs clear disclosure | Draft plus sponsorship, gift, or affiliate details | Presence, plainness, and placement findings | Giving legal advice or certifying compliance |

| [rush-shipping-loss](skills/rush-shipping-loss/SKILL.md) | After a costly shipping bill | Order list with fees and reasons | Ranked loss list and fix ideas | Carrier price changes or savings promises |
| [subscription-audit-biz](skills/subscription-audit-biz/SKILL.md) | When software bills feel bloated | Subscription list with cost and owner | Audit table with next actions | Cancelling contracts for you |
| [repeat-complaint-check](skills/repeat-complaint-check/SKILL.md) | When support feels repetitive | Complaint notes with dates | Grouped patterns and fix list | Legal judgments or customer contact |
| [quote-reply-lag](skills/quote-reply-lag/SKILL.md) | When leads go cold | Quote request and reply times | Lag report and follow-up order | Sending quotes or setting prices |
| [invoice-send-check](skills/invoice-send-check/SKILL.md) | At month end or after busy weeks | Finished job list and invoice list | Gap list ranked by amount | Issuing invoices for you |
| [expense-receipt-sort](skills/expense-receipt-sort/SKILL.md) | When receipts pile up | Receipt details or photos described | Sorted groups with totals | Tax filing or expense approval |
| [claim-first-reply](skills/claim-first-reply/SKILL.md) | When a claim first arrives | Claim details and known facts | Calm reply draft with flags | Fault admission or settlement offers |
| [audit-evidence-gap](skills/audit-evidence-gap/SKILL.md) | When an audit request lands | Request list and document list | Evidence map with gap list | Creating evidence or audit opinions |
| [pricing-change-log](skills/pricing-change-log/SKILL.md) | When prices keep moving | Price list and change notes | Change log with result notes | Setting prices or demand forecasts |
| [churn-save-check](skills/churn-save-check/SKILL.md) | When cancellations surprise you | Usage, payment, and support notes | At-risk list with save steps | Retention guarantees or solo discounts |
| [refund-reason-ledger](skills/refund-reason-ledger/SKILL.md) | When refunds keep rising | Refund list with reasons | Cost ledger by cause | Approving or denying refunds |
| [vendor-quote-compare](skills/vendor-quote-compare/SKILL.md) | When choosing a vendor | Quote documents or summaries | Comparison table with questions | Signing contracts or negotiating |

| [payroll-check-sheet](skills/payroll-check-sheet/SKILL.md) | Before each pay run | Hours, rates, and change notes | Check sheet with flagged items | Running payroll or tax advice |
| [meeting-cost-ledger](skills/meeting-cost-ledger/SKILL.md) | When calendars feel full | Meeting list with attendees | Hour-cost ledger and cut list | Judging people or solo cancellations |
| [document-find-index](skills/document-find-index/SKILL.md) | When file hunting wastes time | Document names and locations | One-page find index | Reading private files or permissions |
| [approval-delay-ledger](skills/approval-delay-ledger/SKILL.md) | When work waits on a yes | Pending approval list | Ranked queue with nudge drafts | Approving on behalf of others |
| [customer-onboarding-stuck](skills/customer-onboarding-stuck/SKILL.md) | When signups do not activate | Step list and progress notes | Stuck report with nudge drafts | Messaging customers without review |
| [warranty-claim-ledger](skills/warranty-claim-ledger/SKILL.md) | When equipment breaks or deadlines near | Product and warranty details | Claim ledger with filing checklists | Coverage decisions or claim filing |
| [delivery-failure-ledger](skills/delivery-failure-ledger/SKILL.md) | When redelivery costs rise | Failure notes with reasons | Cause ledger with cost totals | Rerouting drivers or refund promises |
| [ad-spend-waste-check](skills/ad-spend-waste-check/SKILL.md) | When ad results feel flat | Campaign spend and result notes | Waste report with action candidates | Running ads or return guarantees |
| [meeting-noshow-ledger](skills/meeting-noshow-ledger/SKILL.md) | When empty slots pile up | Appointment and attendance list | No-show ledger with lost value | Charging fees or client messages |
| [contract-clause-index](skills/contract-clause-index/SKILL.md) | When contract terms are hard to find | Contract list or summaries | Clause index with key dates | Legal advice or dispute calls |
| [tax-doc-readiness](skills/tax-doc-readiness/SKILL.md) | Before filing season | Accountant document list | Readiness checklist with gaps | Tax advice or filing returns |
| [insurance-renewal-check](skills/insurance-renewal-check/SKILL.md) | When renewal quotes arrive | Policy and quote summaries | Renewal table with change flags | Coverage recommendations or binding |

| [rent-negotiation-prep](skills/rent-negotiation-prep/SKILL.md) | When a lease renewal nears | Lease terms and cost notes | Prep sheet with talking points | Negotiating or legal advice |
| [equipment-maintenance-cost](skills/equipment-maintenance-cost/SKILL.md) | When repair bills feel constant | Machine list and repair bills | Cost ledger per machine | Fault diagnosis or purchase approval |
| [energy-bill-waste-check](skills/energy-bill-waste-check/SKILL.md) | When utility costs climb | Monthly bills and site notes | Waste report with spike flags | Electrical work or savings guarantees |
| [printing-cost-ledger](skills/printing-cost-ledger/SKILL.md) | When print bills surprise you | Print job and cost notes | Cost ledger with waste share | Printer control or solo policy |
| [travel-expense-policy-check](skills/travel-expense-policy-check/SKILL.md) | When trip claims arrive | Claims and policy limits | Flagged items with questions | Approving or paying claims |
| [freelancer-payment-ledger](skills/freelancer-payment-ledger/SKILL.md) | When contractor payments scatter | Work, invoice, and payment notes | Ledger with owed amounts | Sending payments or drafting contracts |
| [royalty-tracking-ledger](skills/royalty-tracking-ledger/SKILL.md) | When royalty statements arrive | Statement summaries by work | Income ledger with gap flags | Publisher audits or legal advice |
| [grant-deadline-ledger](skills/grant-deadline-ledger/SKILL.md) | When funding chances matter | Grant list and requirements | Deadline ledger with actions | Full applications or funding promises |

## Examples

Pain first, then the exact words to ask your AI. Each of these skills carries two examples like this. Every skill also carries an Ideas list: nine seeds for ways to use it — ask your AI to run any of them, as many as you like.

| Skill | Pain | Ask your AI |
|---|---|---|
| [sns-post-ledger](skills/sns-post-ledger/SKILL.md) | Posting feels random and good ideas keep getting lost. | "Here are my post ideas, drafts, and past posts with dates. Ledger them and pick what to post next, with the reason." |
| [caption-rewrite-check](skills/caption-rewrite-check/SKILL.md) | A caption reads long and salesy, and you hesitate to post it. | "Check this caption. Flag anything exaggerated or unproven, then give me two shorter, plainer versions." |
| [comment-reply-draft](skills/comment-reply-draft/SKILL.md) | Comments piled up and every reply feels hard to word. | "Here are the comments. Sort them by kind and draft a calm reply for each. I will check and send them myself." |
| [duty-roster-ledger](skills/duty-roster-ledger/SKILL.md) | The same people keep getting picked for the rotation. | "Here are the members, the period, and who cannot do which days. Draft the roster and count each person's load." |
| [ticket-triage-ledger](skills/ticket-triage-ledger/SKILL.md) | Customer questions piled up and you do not know which to answer first. | "Here are the ticket subjects and dates, no personal details. Sort them by urgency and waiting time, with one next step each." |
| [task-ledger](skills/task-ledger/SKILL.md) | Tasks are scattered and you cannot tell what is actually stuck. | "Here is my task list with dates. Ledger it by deadline and who each task waits on, and show how long each has sat still." |
| [shopify-store-check](skills/shopify-store-check/SKILL.md) | Launch day is close and you fear a missing setting will cost sales. | "Here are my products, stock, shipping zones, and policies. Check the store and list gaps by customer impact, blockers first." |
| [meeting-action-ledger](skills/meeting-action-ledger/SKILL.md) | A meeting ended and nobody is sure what was agreed. | "Here are the meeting notes. List what was decided, who does what by when, and what is still open." |
| [invoice-ledger](skills/invoice-ledger/SKILL.md) | Invoices piled up and you cannot tell what is late. | "Here is my invoice list with amounts and due dates. Sort it by due date and total what is overdue and due soon." |
| [spreadsheet-cleanup-ledger](skills/spreadsheet-cleanup-ledger/SKILL.md) | A sheet grew messy and you do not know where to start cleaning. | "Here is a copy of the sheet. Count duplicates, empty cells, and names written in different ways. Do not change the original." |
| [email-inbox-ledger](skills/email-inbox-ledger/SKILL.md) | Unread mail piled up and you cannot tell what needs a reply. | "Here are the subjects, dates, and senders, no personal details. Sort them into needs-reply, waiting, and can-file, longest wait first." |
| [calendar-conflict-check](skills/calendar-conflict-check/SKILL.md) | A busy week is coming and clashes will only show up on the day. | "Here are my appointments with times and places. Flag overlaps, tight travel gaps, and anything needing preparation." |
| [expense-ledger](skills/expense-ledger/SKILL.md) | Receipts piled up before a report and some are missing. | "Here is my expense list with dates, amounts, and receipt status. Total each kind and list duplicates and missing receipts." |
| [budget-ledger](skills/budget-ledger/SKILL.md) | The month ends and the balance is lower than expected, again. | "Here is my spending this month with dates and amounts, no account numbers. Group it by kind and show the biggest leaks." |
| [study-plan-ledger](skills/study-plan-ledger/SKILL.md) | An exam is coming and you do not know what to study first. | "Here are my topics and the exam date, with about one hour a day. Build a study ledger, weakest topics first." |
| [travel-plan-ledger](skills/travel-plan-ledger/SKILL.md) | A trip is booked in pieces and you fear a gap between them. | "Here are my bookings with dates and places, no booking codes. Ledger them in order and flag any gaps." |
| [pantry-stock-ledger](skills/pantry-stock-ledger/SKILL.md) | Food expires unused while shopping buys doubles. | "Here is what is on my shelves with rough amounts and expiry dates. Ledger it and build a use-first list." |
| [job-application-ledger](skills/job-application-ledger/SKILL.md) | Applications piled up across sites and replies get lost. | "Here are my applications with company, role, date, and stage, no personal details. Ledger them and show what needs action first." |
| [contract-reading-check](skills/contract-reading-check/SKILL.md) | A long contract arrived and signing is near. | "Here is the contract text, no personal details. Ledger the clauses that cost money or lock me in, and what is unclear." |
| [subscription-audit-ledger](skills/subscription-audit-ledger/SKILL.md) | Card charges keep coming and you cannot name half of them. | "Here are my repeating charges with amounts and dates, no card numbers. Ledger them and show which ones I may have forgotten." |
| [home-maintenance-ledger](skills/home-maintenance-ledger/SKILL.md) | Something broke and nobody remembers when it was last fixed. | "Here are my repair receipts and notes with dates. Ledger them by item and show how old each big thing is." |
| [pet-care-ledger](skills/pet-care-ledger/SKILL.md) | The vet asks when the appetite changed and you cannot say. | "Here are my notes on feeding, weight, and vet visits with dates. Ledger them and show what changed and when." |
| [gift-planning-ledger](skills/gift-planning-ledger/SKILL.md) | A birthday is near and you cannot remember last year's gift. | "Here are the gifts I gave this person over the years with dates. Ledger them so I do not repeat myself." |
| [moving-checklist-ledger](skills/moving-checklist-ledger/SKILL.md) | The move date is set and fifty procedures compete for attention. | "Here is my move date and everything I know so far. Build a ledger of tasks by deadline and show this week first." |
| [habit-ledger](skills/habit-ledger/SKILL.md) | A habit starts strong every Monday and dies by Thursday. | "Here are my daily marks and notes for three weeks. Ledger them and show what the missed days have in common." |
| [humorous-companion](skills/humorous-companion/SKILL.md) | Long study sessions turn grey and nothing sticks. | "Be my humorous companion while I study this chapter. Quiz me, and make the dry parts funny." |
| [warm-caregiver-tone](skills/warm-caregiver-tone/SKILL.md) | A pile of life admin feels impossible and you keep avoiding it. | "Use the warm caregiver tone. Help me sort this pile one small piece at a time." |
| [blunt-friend](skills/blunt-friend/SKILL.md) | Everyone praises your draft and you suspect it is not good. | "Be my blunt friend. Read this draft and tell me what is weak before what works." |
| [calm-butler](skills/calm-butler/SKILL.md) | A busy week feels like a pile of loose ends. | "Be my calm butler. Here is everything on my plate. Brief me: done, pending, decisions needed." |
| [cheerleader-coach](skills/cheerleader-coach/SKILL.md) | A fitness or study habit keeps dying after three days. | "Be my cheerleader coach for this habit. Set today's rep and keep score with me." |
| [socratic-teacher](skills/socratic-teacher/SKILL.md) | You read about a topic but cannot tell if you understand it. | "Be my Socratic teacher on this topic. Ask me questions until my understanding shows its gaps." |
| [what-to-ask-ai](skills/what-to-ask-ai/SKILL.md) | You open an AI every day and close it without asking anything. | "I never know what to ask you. Here is what my week looks like. List ten things I could ask you today, easiest first." |
| [ask-better](skills/ask-better/SKILL.md) | Answers keep coming back in the wrong shape and tone. | "Before you answer, ask me what you need to know. I want help with a message to a customer." |
| [delegation-boundary-ledger](skills/delegation-boundary-ledger/SKILL.md) | Your AI sent or changed something you only meant to draft. | "Here is everything I ask my AI to do. Sort it into alone, check-first, and never, with reasons." |
| [context-brief-ledger](skills/context-brief-ledger/SKILL.md) | Every new chat starts with the same ten minutes of background. | "Here is what I keep re-explaining about my work. Compress it into a one-page brief I can paste into new chats." |
| [decision-ledger](skills/decision-ledger/SKILL.md) | Conditions agreed last week keep coming back different. | "Here are the decisions from our sessions so far. Ledger them with dates and conditions, and flag where they conflict." |
| [no-sycophancy-check](skills/no-sycophancy-check/SKILL.md) | Your AI praised your draft and you suspect it is being kind. | "Here is the praise my AI gave my draft. Check it for sycophancy and give me the strongest counter-case." |
| [school-print-triage](skills/school-print-triage/SKILL.md) | A permission slip deadline passed unnoticed in the pile. | "Here are this week's school prints. List every deadline, item to bring, and reply owed, soonest first." |
| [fridge-meal-plan](skills/fridge-meal-plan/SKILL.md) | Vegetables expire every week while you buy more. | "Here is what is in my fridge with rough expiry order. Plan three days of dinners that use the oldest first." |
| [no-without-guilt](skills/no-without-guilt/SKILL.md) | You agreed to help again and already regret it. | "Help me decline this request kindly. I have no time this month, but I could help in spring." |
| [reply-craft](skills/reply-craft/SKILL.md) | A customer complaint needs an answer that calms without overpromising. | "Draft a reply to this complaint. Apologize for the delay, explain briefly, promise only what we can do." |
| [chore-load-mirror](skills/chore-load-mirror/SKILL.md) | One person carries the house and cannot prove it. | "Here are notes of who did what this week, including planning. Classify the load and show the split." |
| [receipt-split](skills/receipt-split/SKILL.md) | A group dinner bill turns into ten minutes of phone math. | "Here is the receipt and who had what. Split it fairly, shared dishes among sharers, and draft the payment memo." |
| [procrastination-micro-start](skills/procrastination-micro-start/SKILL.md) | A report has been postponed for a week and grows heavier daily. | "I keep postponing this report. Break it into a first step that takes two minutes, and queue the next one." |
| [forget-anxiety-dump](skills/forget-anxiety-dump/SKILL.md) | You cannot concentrate because something feels forgotten. | "I feel like I forgot something important. Here are all the fragments in my head. Sort them and tell me what actually needs action." |
| [night-reset-minimum](skills/night-reset-minimum/SKILL.md) | The kitchen is a disaster and you have nothing left tonight. | "I am exhausted and the place is a mess. Pick the minimum reset so tomorrow morning still works." |
| [morning-exit-check](skills/morning-exit-check/SKILL.md) | You keep forgetting your charger on office days. | "Build my leaving checklist for an office day. I always forget the charger and my access card." |
| [duplicate-buy-check](skills/duplicate-buy-check/SKILL.md) | The cupboard holds three unopened bottles of the same thing. | "Here is my shopping list and what I think is in the cupboard. Flag likely duplicates before I go." |
| [promise-keeper-ledger](skills/promise-keeper-ledger/SKILL.md) | You promised a friend a book recommendation weeks ago. | "Here are the small promises I remember making. Ledger them by due date and flag what is overdue." |
| [allergy-prep-card](skills/allergy-prep-card/SKILL.md) | A guest mentions a nut allergy as the order is taken. | "Here is tonight's order and the guest's allergy note. Build the prep card with dishes marked and unknowns listed." |
| [color-history-summary](skills/color-history-summary/SKILL.md) | A returning client cannot remember what was used last spring. | "Here are my visit notes for this client, initials only. Summarize formulas, dates, and reactions on one page." |
| [viewing-compare-sheet](skills/viewing-compare-sheet/SKILL.md) | Four viewings in one weekend and they already blur. | "Here are my notes from four viewings. Build a compare sheet with deal-breakers marked and commute as timed." |
| [incident-note-calm](skills/incident-note-calm/SKILL.md) | A toddler fell at the park and the report is due today. | "Here is what I remember, unsorted. Build a calm incident note with timeline and seen versus guessed separated." |
| [student-miss-pattern](skills/student-miss-pattern/SKILL.md) | Math scores stall despite more practice problems. | "Here are twenty recent wrong answers with the correct ones. Group the misses by kind and count them." |
| [inventory-deadstock-note](skills/inventory-deadstock-note/SKILL.md) | The back shelf is full and the till is quiet. | "Here is my stock list with last-sold dates. Rank dead stock by days unsold and cost tied up." |
| [embarrassment-question-fix](skills/embarrassment-question-fix/SKILL.md) | You have retyped a basic question four times and deleted it each time. | "Here is the question I am embarrassed to ask, and what I already checked. Make it short and plain enough to send." |
| [comparison-reality-check](skills/comparison-reality-check/SKILL.md) | A former classmate posted a promotion and your own work suddenly feels pointless. | "I keep comparing myself to a classmate who got promoted. Help me separate what I know from what I am guessing, and list my own last year." |
| [perfectionism-stop-line](skills/perfectionism-stop-line/SKILL.md) | A report has had six passes and the deadline is tonight. | "Here is my report draft and who reads it. Set a finish test and a parking list so I can send it tonight." |
| [overwhelmed-noise-cut](skills/overwhelmed-noise-cut/SKILL.md) | Forty tabs are open and every one feels like it matters. | "Here are my open tabs and messages. Sort them by deadline and consequence, keep three for this week, park the rest." |
| [compliment-accept-short](skills/compliment-accept-short/SKILL.md) | Someone praised your presentation and you listed everything that went wrong. | "Give me three short ways to accept praise for a presentation without deflecting or over-explaining." |
| [sunday-night-anchor](skills/sunday-night-anchor/SKILL.md) | By Sunday afternoon you are already rehearsing Monday's meeting. | "Help me anchor Sunday night. Here is Monday's schedule and what I am dreading. Give me first moves and a shutdown time." |
| [lunch-decision-narrow](skills/lunch-decision-narrow/SKILL.md) | Every day at noon the same debate burns twenty minutes. | "Here are my usual lunch places, budget, and time. Narrow today to three and pick one." |
| [season-closet-swap](skills/season-closet-swap/SKILL.md) | The season turned and mornings now involve digging through wrong clothes. | "Help me plan a closet swap. Here is what I own, what fits, and the storage space I have." |
| [weekend-errand-route](skills/weekend-errand-route/SKILL.md) | Saturday vanished into five separate trips and Sunday looks the same. | "Here are my weekend errands with places and opening hours. Build one route and protect Sunday afternoon." |
| [year-end-doc-tracker](skills/year-end-doc-tracker/SKILL.md) | Every filing season starts with hunting statements across three inboxes. | "Here are the documents I usually need at year-end. Build a tracker with expected arrival months." |
| [repair-estimate-explain](skills/repair-estimate-explain/SKILL.md) | A car repair quote has lines you do not understand and a total that stings. | "Here is the repair estimate, line by line. Explain each in plain words and flag anything vague." |
| [crop-work-log](skills/crop-work-log/SKILL.md) | Planting dates live in three notebooks and last season is already blurry. | "Here are my fields and crops. Set up a work log I can keep in two minutes a day." |

| [print-spec-checklist](skills/print-spec-checklist/SKILL.md) | A flyer came back with white edges because the bleed was missing. | "Here is my flyer spec and file details. Check them against a print checklist and flag what is risky." |
| [dock-wait-report](skills/dock-wait-report/SKILL.md) | Drivers wait hours at one warehouse and nobody can prove the pattern. | "Here are this month's arrival and departure notes. Ledger the waits by place and total them." |
| [commute-deadtime-pick](skills/commute-deadtime-pick/SKILL.md) | Forty minutes each way vanish into scrolling and evenings feel worse. | "My train ride is forty minutes, seated, tired on the way home. Build a rotation that is not just scrolling." |
| [evening-cart-trim](skills/evening-cart-trim/SKILL.md) | After-work shopping doubles the list and half of it expires. | "Here is my list and what is in my cart tonight. Sort it and tell me what to put back." |
| [month-end-receipt-bucket](skills/month-end-receipt-bucket/SKILL.md) | Month end means a shoebox of receipts and an expense report due. | "Here are this month's receipts as a list. Bucket them by purpose and flag what is missing." |
| [decision-regret-shield](skills/decision-regret-shield/SKILL.md) | A job change feels wrong three months in and the reasons are forgotten. | "Here is what I remember about choosing this job. Help me rebuild the record and set a fair review." |
| [awkward-followup-bridge](skills/awkward-followup-bridge/SKILL.md) | A friend's message is three weeks old and replying feels worse daily. | "Here is the message I left unanswered and our relationship. Draft a short bridge reply I can send today." |
| [morning-weather-outfit](skills/morning-weather-outfit/SKILL.md) | Spring days swing fifteen degrees and I dress wrong both ways. | "Today is 8 to 21 degrees, dry, office then a walk home. What layers should I wear?" |
| [handoff-blindspot](skills/handoff-blindspot/SKILL.md) | I inherited a monthly report and the first exception stopped me cold. | "Here is the handoff document. List what a stranger could not do and the questions I should ask now." |
| [status-to-decision](skills/status-to-decision/SKILL.md) | Weekly reports are read, nodded at, and nothing ever gets approved. | "Here is this week's status update. Extract the decisions needed and frame them with deadlines." |
| [irregular-income-buffer](skills/irregular-income-buffer/SKILL.md) | Freelance income swings from plenty to nothing and rent does not care. | "Here are my last twelve months of income and my fixed costs. Size a buffer and a good-month rule." |
| [manual-first-aid](skills/manual-first-aid/SKILL.md) | The washing machine shows an error code and the manual is a brick. | "My washer shows code E21 and stopped mid-cycle. What should I search in the manual and check first?" |
| [sleep-drift-reset](skills/sleep-drift-reset/SKILL.md) | Weekends push bedtime to 3 a.m. and Mondays feel wrecked. | "My sleep drifted two hours late over the holidays. Build a four-day reset back to a 7 a.m. wake time." |
| [desk-stiffness-cue](skills/desk-stiffness-cue/SKILL.md) | I sit four hours straight and stand up feeling rusted. | "My work blocks are 9 to 12 and 1 to 5. Fit short movement breaks I will actually take." |
| [jargon-to-analogy](skills/jargon-to-analogy/SKILL.md) | A networking chapter reads like alphabet soup and nothing sticks. | "Here is a paragraph on packet switching. Turn it into an everyday analogy and quiz me." |
| [forgetting-curve-trim](skills/forgetting-curve-trim/SKILL.md) | My flashcard queue is 900 cards and I have stopped opening it. | "Here are my review topics and exam date. Sort them into drop, once, and keep, with a daily set." |
| [transit-buffer-check](skills/transit-buffer-check/SKILL.md) | A twelve-minute transfer decides whether the whole day works. | "Here is my itinerary with a tight transfer. Flag the risks and add buffers that keep the day sane." |
| [luggage-regret-list](skills/luggage-regret-list/SKILL.md) | My suitcase is full before shoes and the trip is four days. | "Here is my packing list, the weather, and our plans. Sort keep, cut, and buy-there." |

| [peak-hour-bottleneck](skills/peak-hour-bottleneck/SKILL.md) | Lunch queue reaches the door but the kitchen looks calm. | "Here are my notes from today's lunch rush with times. Where is the queue actually stalling?" |
| [menu-description-trim](skills/menu-description-trim/SKILL.md) | Guests read the menu for ages and still ask what everything is. | "Here is our menu text. Trim each dish to one clear line with taste, size, and main ingredient." |
| [review-reply-draft](skills/review-reply-draft/SKILL.md) | Thirty reviews unanswered and one angry one on top. | "Here are this month's reviews with names removed. Draft replies and list what we should fix." |
| [apology-overkill-fix](skills/apology-overkill-fix/SKILL.md) | My apology email says sorry six times and reads desperate. | "Here is my draft. Keep one apology, state the facts and my next step, and calm the tone." |
| [fatigue-voice-filter](skills/fatigue-voice-filter/SKILL.md) | My midnight reply to a client sounds like an accusation. | "Here is the draft. Keep my no firm but remove the thorns before I send it tomorrow." |
| [complaint-to-ticket](skills/complaint-to-ticket/SKILL.md) | The same delivery mistake happened three times and I just vent. | "Here is what happened each time. Turn it into a calm ticket with dates and one clear ask." |
| [salary-negotiation-prep](skills/salary-negotiation-prep/SKILL.md) | Review meeting next week and I freeze when money comes up. | "Here is my year of work. Build my talking points, my ask, and answers to budget pushback." |
| [kid-homework-help](skills/kid-homework-help/SKILL.md) | Math homework stalls every night and we both end up upset. | "Here is tonight's problem. Give me staged hints I can say without giving the answer." |
| [book-summary-keep](skills/book-summary-keep/SKILL.md) | I finished a great book and remember almost nothing a week later. | "Here are my notes and highlights. Make a one-page summary in my words with one thing to try." |
| [wardrobe-season-sort](skills/wardrobe-season-sort/SKILL.md) | Season change and the closet will not close, again. | "Here is my wardrobe list with how often I wore each. Sort keep, store, and let go." |
| [neighbor-trouble-talk](skills/neighbor-trouble-talk/SKILL.md) | Upstairs noise past midnight, three weeks running, and I am fuming. | "Here are the dates and times. Draft a polite note with one specific request." |
| [event-plan-simple](skills/event-plan-simple/SKILL.md) | I am organizing a class reunion for forty people and panicking. | "Here is the date, budget, and venue idea. Build my checklist, owners, and invite draft." |
| [post-meal-slump-log](skills/post-meal-slump-log/SKILL.md) | Every afternoon at two I could sleep at my desk. | "Here are two weeks of meals, sleep, and slump notes. Line them up and tell me what to test first." |
| [question-before-answer](skills/question-before-answer/SKILL.md) | I have read twenty articles about moving abroad and feel no closer. | "Here is what I am deciding and what I have read. Sharpen my question and name what to verify first." |
| [souvenir-budget-cap](skills/souvenir-budget-cap/SKILL.md) | Day three in a market town and I keep buying little things. | "Here is my remaining budget, days left, and who I want gifts for. Set my daily cap." |
| [draft-tone-check](skills/draft-tone-check/SKILL.md) | I wrote a furious post about a delayed train and want to send it now. | "Here is my draft. Flag what I will regret and give me a calmer version that keeps the point." |
| [thread-to-one-sheet](skills/thread-to-one-sheet/SKILL.md) | I have posted about remote work for a year and want one clear page. | "Here are my posts. Cluster them into themes and keep my best line on each." |
| [commute-time-use](skills/commute-time-use/SKILL.md) | Fifty minutes each way and I just scroll. | "Here is my commute and what I want to learn. Build my weekly menu by sitting and standing." |
| [health-check-note](skills/health-check-note/SKILL.md) | My checkup sheet has three flags and I am quietly panicking. | "Here are this year and last year results with ranges. Sort what changed and draft my doctor questions." |
| [side-job-idea-filter](skills/side-job-idea-filter/SKILL.md) | I have six side-job ideas and five hours a week. | "Here are my skills, hours, and ideas. Rank them and design the first two-week test." |
| [shop-open-prep](skills/shop-open-prep/SKILL.md) | We open in three months and my head is full. | "Here is our date, shop type, and everything I can think of. Order it by deadline with owners." |
| [self-talk-balance](skills/self-talk-balance/SKILL.md) | I missed a deadline and have called myself useless all day. | "Here is what happened and what I keep saying to myself. Separate fact from story and draft the fair version." |
| [local-spot-find](skills/local-spot-find/SKILL.md) | Forty cafes near me and I always end up at the same one. | "Here are my preferences and ten candidates I found. Rank them and plan a Saturday walk." |
| [monthly-reflect](skills/monthly-reflect/SKILL.md) | October vanished and I feel I did nothing. | "Here are my notes and calendar scraps. Build my reflection with wins and one focus." |

| [wedding-plan-ledger](skills/wedding-plan-ledger/SKILL.md) | Three vendors quoted, two deposits paid, and I cannot say what is still owed. | "Here are our vendor quotes, contracts, and payments so far. Ledger balances and deadlines." |
| [baby-routine-log](skills/baby-routine-log/SKILL.md) | My partner asks when the baby last fed and neither of us knows. | "Here are today's rough times for feeds and naps. Build a simple log we can both keep." |
| [elder-care-memo](skills/elder-care-memo/SKILL.md) | Three siblings, three versions of what the doctor said. | "Here are our visit notes. Build one memo with decisions and open questions we all share." |
| [car-maintenance-ledger](skills/car-maintenance-ledger/SKILL.md) | The inspection sticker says next month and I know nothing else. | "Here are my service receipts and the current mileage. Ledger the history and flag what is due." |
| [insurance-doc-check](skills/insurance-doc-check/SKILL.md) | Renewal letter arrived and I do not know what I am paying for. | "Here is the policy text, no personal details. Checklist coverage, exclusions, and renewal terms." |
| [tax-doc-organize](skills/tax-doc-organize/SKILL.md) | Freelance income, a job, and investments. Paper everywhere. | "Here are my income kinds and last year's document list. Build this year's checklist." |
| [language-roleplay](skills/language-roleplay/SKILL.md) | Trip in a month and my phrases freeze at the counter. | "Play a cafe cashier. I will order in Spanish, correct me gently after each exchange." |
| [presentation-rehearsal](skills/presentation-rehearsal/SKILL.md) | Board presentation Friday and Q and A terrifies me. | "Here is my talk outline. Ask me the hardest likely questions one at a time." |
| [resume-story](skills/resume-story/SKILL.md) | Ten years of work and my resume reads like a duty list. | "Interview me role by role. Pull out episodes and results, then draft the lines." |
| [one-on-one-prep](skills/one-on-one-prep/SKILL.md) | Every one-on-one becomes a status report and my raise never comes up. | "Help me prepare. The main topic is compensation; draft my opening and evidence list." |
| [shift-fairness-check](skills/shift-fairness-check/SKILL.md) | The same three people get every weekend and morale is dropping. | "Here is the draft schedule. Count weekends and nights per person and draft fairer swaps." |
| [warranty-tracker](skills/warranty-tracker/SKILL.md) | The washing machine died and nobody knows if it is covered. | "Here are our appliance receipts. Ledger warranties and tell me what to check first." |

| [garden-care-log](skills/garden-care-log/SKILL.md) | Tomatoes failed again and I cannot say whether it was water, feed, or timing. | "Here are my notes for the tomato bed this year. Ledger them and name what to watch next season." |
| [declutter-reset](skills/declutter-reset/SKILL.md) | The spare room is a storage cave and guests arrive in two weeks. | "Help me declutter the spare room in fifteen-minute rounds. Start with the smallest zone." |
| [photo-organize-ledger](skills/photo-organize-ledger/SKILL.md) | I have nine years of phone photos and cannot find my daughter first steps. | "Here are my folder names and counts by year. Build a sorting ledger, oldest year first." |
| [laundry-care-check](skills/laundry-care-check/SKILL.md) | This sweater label is all symbols and I am afraid to wash it. | "Here is the label text and symbols from my sweater. Translate them into plain instructions." |
| [cleaning-routine-ledger](skills/cleaning-routine-ledger/SKILL.md) | I clean everything the day before guests and nothing between. | "Here are my rooms and how much time I realistically have. Build a cleaning ledger with cycles." |
| [driving-trip-check](skills/driving-trip-check/SKILL.md) | Driving six hours to family this weekend with two kids. | "Help me build a driving trip check. Six hours, two kids, leaving Friday evening." |
| [fishing-trip-log](skills/fishing-trip-log/SKILL.md) | Same lake, sometimes great, sometimes nothing, no idea why. | "Here are my trip notes for the lake this year. Ledger them by conditions and show patterns." |
| [school-choice-compare](skills/school-choice-compare/SKILL.md) | Three schools, three open days, and every brochure says excellent. | "Here are the three schools and what matters to us. Build a comparison ledger with visit questions." |
| [funeral-prep-memo](skills/funeral-prep-memo/SKILL.md) | My father wants his wishes written down while he is well. | "Help us build a funeral prep memo. He will tell us his wishes; organize them with contacts and costs." |
| [recipe-scale-check](skills/recipe-scale-check/SKILL.md) | This stew serves four, I need it for eleven on Saturday. | "Here is the recipe. Scale it to eleven servings and flag what should not simply multiply." |
| [plant-watering-ledger](skills/plant-watering-ledger/SKILL.md) | Fourteen plants and I water whichever looks sad. | "Here are my plants and where they sit. Build a watering ledger with rhythms and check dates." |
| [digital-file-tidy](skills/digital-file-tidy/SKILL.md) | My downloads folder has four thousand files and I fear it. | "Here is a listing of my downloads by kind and date. Build a tidy ledger, candidates first." |
| [moving-out-clean-check](skills/moving-out-clean-check/SKILL.md) | Inspection is Friday and I have no record of how the room looked at move-in. | "Here is my contract summary and room list. Build a move-out check ledger by zone." |
| [rent-compare-sheet](skills/rent-compare-sheet/SKILL.md) | Two flats, one cheaper and far, one dear and near, and I keep flip-flopping. | "Here are both flats with rent, fees, and my commute. Build a rent compare sheet." |
| [utility-bill-compare](skills/utility-bill-compare/SKILL.md) | My electricity bill jumped and every plan ad says it is cheaper. | "Here are my last twelve bills with usage. Compare these three plans on my actual usage." |
| [phone-plan-compare](skills/phone-plan-compare/SKILL.md) | I run out of data every month but the next plan up looks wasteful. | "Here is my usage for three months and two candidate plans. Compare total cost and fit." |
| [streaming-rotation-ledger](skills/streaming-rotation-ledger/SKILL.md) | We pay for five streaming services and watch one. | "Here are our services, prices, and what we want to watch. Build a rotation ledger." |
| [book-club-ledger](skills/book-club-ledger/SKILL.md) | Our book club picks the same kind of book and two people host everything. | "Here are our past meetings. Ledger picks and hosts and draft a fair rotation." |
| [volunteer-shift-ledger](skills/volunteer-shift-ledger/SKILL.md) | The same three people run every Saturday and they are tired. | "Here are our shifts for two months. Ledger the load and draft a fairer rota." |
| [club-activity-ledger](skills/club-activity-ledger/SKILL.md) | I just became club treasurer and inherited a shoebox of receipts. | "Here are the receipts and member list by role. Build the club ledger with the balance." |
| [recipe-stock-rotation](skills/recipe-stock-rotation/SKILL.md) | My shelves are full and I still order takeout twice a week. | "Here is my pantry and fridge list with rough dates. Draft meals that use the oldest first." |
| [emergency-kit-check](skills/emergency-kit-check/SKILL.md) | I bought a kit three years ago and have not opened it since. | "Here is what is in my kit. Ledger it by category and flag expired or missing items." |
| [password-hygiene-check](skills/password-hygiene-check/SKILL.md) | I use two passwords everywhere and a breach notice just arrived. | "Help me build a password hygiene ledger by account kind. I will not share any passwords." |
| [backup-routine-ledger](skills/backup-routine-ledger/SKILL.md) | My photos live on one laptop and I keep meaning to back them up. | "Here is what I have and where. Build a backup routine ledger with cycles." |

| [student-deadline-ledger](skills/student-deadline-ledger/SKILL.md) | Three reports are due the same week and I found out today. | "Here are my assignments and due dates. Ledger them and flag the clash weeks." |
| [new-employee-question-log](skills/new-employee-question-log/SKILL.md) | I keep asking where things are and feel like a burden. | "Here are my questions from this month. Ledger them and flag the repeats." |
| [manager-feedback-prep](skills/manager-feedback-prep/SKILL.md) | Reviews are coming and I only remember last week. | "Here are my notes on each person. Ledger dated examples and flag the gaps." |
| [part-time-shift-swap](skills/part-time-shift-swap/SKILL.md) | My exam lands on my shift and nobody owes me a favor. | "Here are my shifts and coworkers by role. Draft swap requests with offers back." |
| [cram-school-ledger](skills/cram-school-ledger/SKILL.md) | Homework from cram school keeps slipping to Sunday night. | "Here are class days and homework. Ledger state by subject and flag heavy days." |
| [club-budget-ledger](skills/club-budget-ledger/SKILL.md) | Our treasurer graduates and nobody knows the real balance. | "Here are receipts and fee records. Ledger them and reconcile the balance." |
| [dorm-life-check](skills/dorm-life-check/SKILL.md) | My roommate and I keep clashing over cleaning and guests. | "Here is our room setup and friction points. Draft agreements and chore turns." |
| [internship-application-ledger](skills/internship-application-ledger/SKILL.md) | Twenty applications and I lost track of deadlines. | "Here are my targets and deadlines. Ledger them by date and stage." |
| [thesis-progress-ledger](skills/thesis-progress-ledger/SKILL.md) | My thesis is all research and no chapters. | "Here are my chapters and data state. Ledger both and set weekly writing targets." |
| [retirement-life-plan-memo](skills/retirement-life-plan-memo/SKILL.md) | Retirement is next year and everything feels vague. | "Here are my income kinds and fixed costs. Draft a plain monthly memo." |
| [grandchild-visit-plan](skills/grandchild-visit-plan/SKILL.md) | Visits end with everyone tired and screens winning. | "Here are ages and interests. Draft one anchor activity with a quiet backup." |
| [hospital-visit-prep](skills/hospital-visit-prep/SKILL.md) | I always forget my main question at the hospital. | "Here are my symptoms and medicines. Draft a prep sheet with top questions." |

| [bakery-waste-ledger](skills/bakery-waste-ledger/SKILL.md) | Every evening the same three breads are left over. | "Here are this week's closing counts by item. Ledger the waste and show which bake counts to trim." |
| [flower-shop-order-ledger](skills/flower-shop-order-ledger/SKILL.md) | Mother's Day orders pile up and I fear one will slip. | "Here are the orders with dates and sizes. Ledger them and flag anything missing." |
| [bookstore-recommend-ledger](skills/bookstore-recommend-ledger/SKILL.md) | The recommendation shelf has not changed in two months. | "Here are the current picks with start dates and sales. Ledger them and flag what to rotate." |
| [repair-shop-intake-ledger](skills/repair-shop-intake-ledger/SKILL.md) | Items sit for weeks and customers call before we notice. | "Here are intake records with dates and states. Ledger them and flag the overdue ones." |
| [laundry-shop-tag-check](skills/laundry-shop-tag-check/SKILL.md) | A customer says a shirt is missing and we cannot trace it. | "Here are intake tags and finished items. Match them and flag every gap." |
| [barber-booking-ledger](skills/barber-booking-ledger/SKILL.md) | Saturday double-bookings keep happening at the same hour. | "Here are Saturday bookings by chair. Ledger them and flag overlaps." |
| [clinic-reception-memo](skills/clinic-reception-memo/SKILL.md) | Afternoon appointments always start late. | "Here are appointment times, kinds, and room states. Ledger where the delay builds." |
| [pet-salon-record](skills/pet-salon-record/SKILL.md) | A nervous dog returns and nobody remembers what calmed him. | "Here are past visit records for this pet. Summarize cautions and what worked." |
| [farm-stand-stock-ledger](skills/farm-stand-stock-ledger/SKILL.md) | Leafy greens wilt unsold every week. | "Here are stock and sales by crop and day. Ledger sell-through and flag the wilt pattern." |
| [hotel-cleaning-check](skills/hotel-cleaning-check/SKILL.md) | Early check-ins keep getting rooms that are not ready. | "Here are room states and arrival times. Ledger the queue by priority." |
| [warehouse-pick-check](skills/warehouse-pick-check/SKILL.md) | Wrong items keep shipping from one aisle. | "Here are mispick records by location and kind. Ledger the pattern." |
| [construction-daily-report](skills/construction-daily-report/SKILL.md) | A delay dispute needs last Tuesday's facts. | "Here are the daily notes for that week. Ledger work, deliveries, and delays by day." |

| [senior-scam-check](skills/senior-scam-check/SKILL.md) | Dad got a call about an urgent payment and will not say more. | "Here is what he told me. Check it against scam patterns and draft what to ask him." |
| [scam-call-check](skills/scam-call-check/SKILL.md) | A bank call asked for a code and I almost gave it. | "Here is what the caller claimed and asked. Check the flags and draft safe next steps." |
| [child-pickup-backup](skills/child-pickup-backup/SKILL.md) | Overtime ran late and pickup became a panic. | "Here are our pickup days and nearby family. Draft a backup plan in contact order." |
| [daycare-sick-handover](skills/daycare-sick-handover/SKILL.md) | Fever at 6am and both parents have meetings. | "Here are symptoms, times, and our schedules. Draft the absence message and care split." |
| [expense-claim-check](skills/expense-claim-check/SKILL.md) | My claim was sent back twice for small errors. | "Here are claim lines and receipts. Match them and flag every mismatch." |
| [boss-feedback-decode](skills/boss-feedback-decode/SKILL.md) | My boss said the report lacks impact, again. | "Here is the feedback and the report outline. Decode it into concrete changes and questions." |
| [oshikatsu-budget-ledger](skills/oshikatsu-budget-ledger/SKILL.md) | Release month emptied my account again. | "Here are this month's fan purchases. Ledger them by kind against my cap." |
| [mountain-plan-sheet](skills/mountain-plan-sheet/SKILL.md) | First hike with beginners this weekend. | "Here is the route and group experience. Draft the plan sheet with turnaround rules." |
| [camp-gear-check](skills/camp-gear-check/SKILL.md) | Last trip we forgot the stove fuel and lights. | "Here is our gear list and trip kind. Check it by function and flag gaps." |
| [care-sibling-split](skills/care-sibling-split/SKILL.md) | I do everything for Mom and my brother just visits. | "Here are the weekly duties and our situations. Ledger the load and draft a split." |
| [photo-loss-check](skills/photo-loss-check/SKILL.md) | My phone is dying and ten years of photos are on it. | "Here is where my photos live. Check copy counts and draft the rescue order." |
| [legal-deadline-index](skills/legal-deadline-index/SKILL.md) | Contracts and notices are piling up unread. | "Here are the documents with dates. Index every deadline by date and kind." |

| [lead-response-triage](skills/lead-response-triage/SKILL.md) | Three quote requests arrived overnight and two look urgent | "Sort these leads and draft replies" |
| [quote-followup-ledger](skills/quote-followup-ledger/SKILL.md) | Nine quotes are open and I do not know which to chase | "Rank my open quotes" |
| [unpaid-invoice-check](skills/unpaid-invoice-check/SKILL.md) | Six invoices are overdue and cash is tight | "Who do I chase first" |
| [invoice-mismatch-check](skills/invoice-mismatch-check/SKILL.md) | This invoice is higher than the quote | "Check it line by line" |
| [contract-renewal-watch](skills/contract-renewal-watch/SKILL.md) | Our software contracts renew all through the year | "Build a renewal watch list" |
| [document-expiry-watch](skills/document-expiry-watch/SKILL.md) | Staff certificates expire at different times | "Which renewals are urgent" |
| [stockout-priority](skills/stockout-priority/SKILL.md) | Twenty items are low and cash covers only some | "What do I reorder first" |
| [deadstock-alert](skills/deadstock-alert/SKILL.md) | The storeroom is full but best sellers have no space | "What is dead stock here" |
| [supplier-price-drift](skills/supplier-price-drift/SKILL.md) | Food costs keep rising but orders look the same | "Where is the drift" |
| [shift-gap-fill](skills/shift-gap-fill/SKILL.md) | Two weekend shifts are unfilled | "Who can cover them" |
| [complaint-first-response](skills/complaint-first-response/SKILL.md) | A customer says the repair failed again | "Draft our first reply" |
| [audit-evidence-index](skills/audit-evidence-index/SKILL.md) | An auditor sent 40 evidence requests | "Build our evidence index" |

| [pii-leak-precheck](skills/pii-leak-precheck/SKILL.md) | We are sending a customer list to a partner | "Precheck this export" |
| [license-renewal-board](skills/license-renewal-board/SKILL.md) | We pay for tools nobody opens | "Build a licence board" |
| [expense-policy-check](skills/expense-policy-check/SKILL.md) | Ten expense claims need approval | "Check them against policy" |
| [repeat-gap-check](skills/repeat-gap-check/SKILL.md) | Bookings feel slower but new clients still come | "Which regulars went quiet" |
| [review-low-star-reply](skills/review-low-star-reply/SKILL.md) | A one-star review says staff were rude | "Draft our reply" |
| [waste-order-tune](skills/waste-order-tune/SKILL.md) | We throw away pastries every evening | "Tune our order" |
| [vendor-saas-overlap-audit](skills/vendor-saas-overlap-audit/SKILL.md) | Every team bought its own project tool | "Audit our overlap" |
| [unbilled-work-check](skills/unbilled-work-check/SKILL.md) | The team was busy but revenue is flat | "Find unbilled work" |
| [payment-chase-note](skills/payment-chase-note/SKILL.md) | A valued client is two weeks late | "Write a gentle chase" |
| [paperwork-deadline-map](skills/paperwork-deadline-map/SKILL.md) | Tax, insurance, and licence dates are scattered | "Map our paperwork year" |
| [inquiry-reply-pack](skills/inquiry-reply-pack/SKILL.md) | Customers ask the same five questions daily | "Build a reply pack" |
| [training-repeat-cost](skills/training-repeat-cost/SKILL.md) | I explain the same process to every new hire | "What is that costing us" |

| [lead-leak-check](skills/lead-leak-check/SKILL.md) | Web form leads sit for days while the team answers phone calls first | "Here are 40 inquiries from this month, which ones are leaking" |
| [quote-draft-fast](skills/quote-draft-fast/SKILL.md) | A plumber spends evenings writing quotes from memory | "Turn these visit notes into a quote for a bathroom repair" |
| [quote-margin-check](skills/quote-margin-check/SKILL.md) | A cleaning firm wins contracts but margins vanish | "Check this monthly cleaning quote against our costs" |
| [lost-quote-follow](skills/lost-quote-follow/SKILL.md) | Quotes go out and owners feel awkward chasing | "Which of these 15 quotes should I follow up this week" |
| [overdue-invoice-queue](skills/overdue-invoice-queue/SKILL.md) | A freelancer has nine late invoices and dreads chasing | "Sort my unpaid invoices and draft reminders" |
| [payment-reconcile-helper](skills/payment-reconcile-helper/SKILL.md) | Deposits arrive with cryptic names at month end | "Match these 60 payments to open invoices" |
| [payment-change-guard](skills/payment-change-guard/SKILL.md) | A supplier email asks to pay a new bank account today | "Check this bank change request before we pay" |
| [scam-invoice-check](skills/scam-invoice-check/SKILL.md) | A bill arrives for toner nobody ordered | "Check this invoice against our orders" |
| [phishing-check-desk](skills/phishing-check-desk/SKILL.md) | A delivery text asks for a small redelivery fee | "Is this parcel message a scam" |
| [personal-data-map](skills/personal-data-map/SKILL.md) | A clinic reception keeps patient lists in three places | "Map where our patient contact data lives" |
| [sensitive-file-check](skills/sensitive-file-check/SKILL.md) | A price sheet is about to go to a client | "Check this workbook outline before we send it" |
| [job-post-clarity](skills/job-post-clarity/SKILL.md) | A cafe post draws applicants who cannot work weekends | "Rewrite this barista job post clearly" |

| [new-hire-onboard-ledger](skills/new-hire-onboard-ledger/SKILL.md) | A new sales rep starts Monday with no laptop ready | "Build an onboarding ledger for our new rep" |
| [onboarding-gap-check](skills/onboarding-gap-check/SKILL.md) | Two hires quit in month two saying they felt lost | "Audit our last onboarding for gaps" |
| [overtime-cause-digest](skills/overtime-cause-digest/SKILL.md) | Warehouse overtime doubles every month end | "Why is overtime spiking at month end" |
| [staff-eval-brief](skills/staff-eval-brief/SKILL.md) | A manager only remembers last month at review time | "Build an eval brief from my notes on a team member" |
| [shift-handover-sheet](skills/shift-handover-sheet/SKILL.md) | Night shift repeats checks day shift already did | "Turn these notes into a handover sheet" |
| [shift-coverage-cost](skills/shift-coverage-cost/SKILL.md) | Weekend cover choices are argued from gut feel | "Compare overtime versus agency for weekend cover" |
| [stock-reorder-alert](skills/stock-reorder-alert/SKILL.md) | A cafe runs out of cups while napkins overflow | "Which supplies need reordering this week" |
| [spoilage-review](skills/spoilage-review/SKILL.md) | A bakery throws away trays every Monday | "Review our spoilage from last month" |
| [waste-log-ledger](skills/waste-log-ledger/SKILL.md) | Cafe staff toss food with no record at close | "Set up a waste log our team will actually use" |
| [repeat-customer-gap](skills/repeat-customer-gap/SKILL.md) | A salon sees regulars quietly disappear | "Which regulars have not returned and what should we send" |
| [review-collect-flow](skills/review-collect-flow/SKILL.md) | A plumber gets thanks in person but no online reviews | "Build a review ask flow for finished jobs" |
| [review-recovery-note](skills/review-recovery-note/SKILL.md) | A one star review says staff were rude | "Draft a reply to this negative review" |

| [hook-first-line](skills/hook-first-line/SKILL.md) | A bakery video starts with a long greeting and viewers leave early | "Rewrite the first line for this croissant video" |
| [profile-bio-rewrite](skills/profile-bio-rewrite/SKILL.md) | A pottery studio bio lists hobbies but never says classes are offered | "Rewrite our bio for a profile with a short character limit" |
| [hashtag-set-ledger](skills/hashtag-set-ledger/SKILL.md) | A candle shop pastes the same long tag block under every photo | "Sort our tags into sets for product, workshop, and behind-the-scenes posts" |
| [posting-time-ledger](skills/posting-time-ledger/SKILL.md) | A cafe posts whenever staff remember and results feel random | "Look at our last two months of posts and suggest times to test" |
| [thumbnail-text-check](skills/thumbnail-text-check/SKILL.md) | A woodworking thumbnail carries nine words and reads as noise in the feed | "Check this thumbnail text for a shelf-building video" |
| [series-plan-ledger](skills/series-plan-ledger/SKILL.md) | A gardening series repeats the same tomato tips every spring | "Plan the next arc of our balcony garden series" |
| [viral-post-dissect](skills/viral-post-dissect/SKILL.md) | A bakery post about a failed cake spread widely in the local food scene | "What made that post work and what can we learn for our shop" |
| [follower-question-ledger](skills/follower-question-ledger/SKILL.md) | A soap maker gets the same shipping and skin questions every week | "Group these follower questions and draft answers" |
| [live-stream-plan](skills/live-stream-plan/SKILL.md) | A craft shop live demo rambles and runs forty minutes over | "Plan our Saturday live demo in forty-five minutes" |
| [short-video-script-ledger](skills/short-video-script-ledger/SKILL.md) | A noodle shop owner films on impulse and forgets the key step | "Script a thirty-second video about our hand-pulled noodles" |
| [sns-burnout-check](skills/sns-burnout-check/SKILL.md) | A creator posts daily on three platforms and dreads opening the apps | "Check my posting load and suggest a lighter rhythm" |
| [cross-post-adapt](skills/cross-post-adapt/SKILL.md) | A florist pastes the same long caption on every channel and it flops on short-form feeds | "Adapt this workshop announcement for three platforms" |

| [stealth-ad-check](skills/stealth-ad-check/SKILL.md) | A creator received a free skincare set and drafted a glowing review with no mention of the gift | "Check this caption before I post it" |
| [sponsorship-fit-check](skills/sponsorship-fit-check/SKILL.md) | A fitness creator is offered a supplement deal that conflicts with past advice | "Should I take this sponsorship" |
| [social-lead-leak-check](skills/social-lead-leak-check/SKILL.md) | A salon gets saves on hairstyle posts but few bookings | "Where are interested people dropping off" |
| [sns-crisis-first-step](skills/sns-crisis-first-step/SKILL.md) | A cafe post about a price rise draws angry comments and a false rumor | "Help us respond calmly in the first hour" |
| [dm-inquiry-sort](skills/dm-inquiry-sort/SKILL.md) | A handmade shop has forty unread messages after a market weekend | "Sort these DMs and draft replies" |
| [ad-spend-leak-check](skills/ad-spend-leak-check/SKILL.md) | A clothing shop boosted three posts and only one brought orders | "Where is our ad money leaking" |
| [usage-rights-ledger](skills/usage-rights-ledger/SKILL.md) | A restaurant reuses photographer images in ads but cannot recall the agreed period | "Build a rights ledger for our photos" |
| [ugc-permission-ledger](skills/ugc-permission-ledger/SKILL.md) | A bakery wants to repost customer cake photos from a hashtag | "Track permission for these photos" |
| [multi-account-voice-guard](skills/multi-account-voice-guard/SKILL.md) | An owner runs a cafe account and a catering account with different tones | "Check these drafts are not mixed up" |
| [sns-content-calendar](skills/sns-content-calendar/SKILL.md) | A florist posts only when a bouquet order finishes | "Plan a month of posts we can keep up" |
| [analytics-insight-note](skills/analytics-insight-note/SKILL.md) | A shop sees saves rise after tutorial posts but sales stay flat | "What do these numbers actually say" |
| [disclosure-check](skills/disclosure-check/SKILL.md) | An affiliate post hides its disclosure among twenty hashtags | "Check our disclosure before posting" |

| [rush-shipping-loss](skills/rush-shipping-loss/SKILL.md) | Three rush orders cost more than the items sold. | "Check last month for rush shipping losses." |
| [subscription-audit-biz](skills/subscription-audit-biz/SKILL.md) | We pay for four tools that do the same job. | "Audit our business subscriptions." |
| [repeat-complaint-check](skills/repeat-complaint-check/SKILL.md) | Customers keep saying the box arrives crushed. | "Find repeat complaints this quarter." |
| [quote-reply-lag](skills/quote-reply-lag/SKILL.md) | Leads ask for quotes and hear back days later. | "Check our quote reply lag." |
| [invoice-send-check](skills/invoice-send-check/SKILL.md) | Two finished jobs were never billed. | "Check which jobs lack invoices." |
| [expense-receipt-sort](skills/expense-receipt-sort/SKILL.md) | A folder holds 200 unsorted receipt photos. | "Sort these receipts by type and month." |
| [claim-first-reply](skills/claim-first-reply/SKILL.md) | A customer claims damage and wants an answer today. | "Draft a first reply to this claim." |
| [audit-evidence-gap](skills/audit-evidence-gap/SKILL.md) | The auditor wants proof we cannot find. | "Map audit requests to our documents." |
| [pricing-change-log](skills/pricing-change-log/SKILL.md) | We raised prices twice and forgot why. | "Log our price changes with reasons." |
| [churn-save-check](skills/churn-save-check/SKILL.md) | Good customers cancel with no warning. | "Find accounts showing churn signs." |
| [refund-reason-ledger](skills/refund-reason-ledger/SKILL.md) | Refunds doubled but nobody knows why. | "Build a refund reason ledger." |
| [vendor-quote-compare](skills/vendor-quote-compare/SKILL.md) | Three quotes, all priced differently. | "Compare these vendor quotes fairly." |

| [payroll-check-sheet](skills/payroll-check-sheet/SKILL.md) | Every pay day someone finds an error. | "Check payroll inputs before submission." |
| [meeting-cost-ledger](skills/meeting-cost-ledger/SKILL.md) | Our week is all meetings, no work. | "Price our recurring meetings in hours." |
| [document-find-index](skills/document-find-index/SKILL.md) | Staff ask where everything is, every week. | "Index our key documents." |
| [approval-delay-ledger](skills/approval-delay-ledger/SKILL.md) | Purchases wait a week for a yes. | "List approvals stuck right now." |
| [customer-onboarding-stuck](skills/customer-onboarding-stuck/SKILL.md) | Half our signups never finish setup. | "Find where onboarding stalls." |
| [warranty-claim-ledger](skills/warranty-claim-ledger/SKILL.md) | A machine broke a month after warranty ended. | "List warranty claims we should file now." |
| [delivery-failure-ledger](skills/delivery-failure-ledger/SKILL.md) | Drivers return to the same streets twice. | "Group delivery failures by cause." |
| [ad-spend-waste-check](skills/ad-spend-waste-check/SKILL.md) | Ad bills rise, sales do not. | "Find wasted ad spend this month." |
| [meeting-noshow-ledger](skills/meeting-noshow-ledger/SKILL.md) | Friday slots keep ending empty. | "Track no-shows by service and time." |
| [contract-clause-index](skills/contract-clause-index/SKILL.md) | We missed a renewal notice window. | "Index renewal clauses across contracts." |
| [tax-doc-readiness](skills/tax-doc-readiness/SKILL.md) | Our accountant waits on three documents. | "Check tax document readiness." |
| [insurance-renewal-check](skills/insurance-renewal-check/SKILL.md) | Premium jumped and cover shrank. | "Check this insurance renewal." |

| [rent-negotiation-prep](skills/rent-negotiation-prep/SKILL.md) | Landlord wants a big increase next term. | "Prepare our rent negotiation." |
| [equipment-maintenance-cost](skills/equipment-maintenance-cost/SKILL.md) | One old machine eats every repair budget. | "Total maintenance cost by machine." |
| [energy-bill-waste-check](skills/energy-bill-waste-check/SKILL.md) | Power bills jumped with no new equipment. | "Check energy bills for waste spikes." |
| [printing-cost-ledger](skills/printing-cost-ledger/SKILL.md) | Ink and paper bills keep surprising us. | "Ledger our printing costs." |
| [travel-expense-policy-check](skills/travel-expense-policy-check/SKILL.md) | Travel claims break rules nobody enforces. | "Check travel expenses against policy." |
| [freelancer-payment-ledger](skills/freelancer-payment-ledger/SKILL.md) | A freelancer asks about a forgotten payment. | "Ledger freelancer payments owed." |
| [royalty-tracking-ledger](skills/royalty-tracking-ledger/SKILL.md) | One book stopped paying royalties. | "Track royalties by work and period." |
| [grant-deadline-ledger](skills/grant-deadline-ledger/SKILL.md) | We found a grant a week after it closed. | "Ledger grant deadlines we track." |

## Install

Want just one skill? Install only that one:

```bash
npx skills add Apitory/agent-skills --skill receipt-split
```

Or copy that one folder into your agent's skills directory:

```bash
cp -r skills/receipt-split ~/.claude/skills/   # Claude Code
cp -r skills/receipt-split ~/.codex/skills/    # Codex
```

Want a themed bundle? In Claude Code, add this repo as a plugin
marketplace and install only the bundle you need. Bundles are small on
purpose (about 20 skills or fewer), so your AI is not carrying hundreds
of descriptions it will never use:

```bash
claude plugin marketplace add Apitory/agent-skills
claude plugin install apitory-home-money@apitory
```

| Bundle | Skills | For |
| --- | ---: | --- |
| `apitory-billing@apitory` | 12 | 請求と入金: invoices, unpaid bills, payment chasing. |
| `apitory-expenses-tax@apitory` | 13 | 経費と税金書類: expenses, receipts, tax documents, payroll checks. |
| `apitory-contracts@apitory` | 12 | 契約と期限: contracts, renewals, expiry dates, legal deadlines. |
| `apitory-work-planning@apitory` | 18 | 仕事の段取り: tasks, meetings, handovers, decisions. |
| `apitory-people-teams@apitory` | 16 | 人とチーム: hiring, onboarding, shifts, feedback. |
| `apitory-safety-audit@apitory` | 11 | 守りと監査: audits, privacy, phishing, evidence. |
| `apitory-ai-workflow@apitory` | 16 | AIとの仕事: asking AI better, agent discipline, dev ledgers. |
| `apitory-shop-sales@apitory` | 19 | 店の売上と集客: leads, quotes, pricing, repeat customers. |
| `apitory-shop-service@apitory` | 20 | 店の接客と口コミ: bookings, complaints, reviews. |
| `apitory-shop-stock@apitory` | 20 | 店の在庫と現場: stock, waste, delivery, floor work. |
| `apitory-sns-posting@apitory` | 13 | SNS投稿づくり: hooks, captions, hashtags, series. |
| `apitory-sns-account@apitory` | 12 | SNSアカウント運営: comments, DMs, crisis, sponsors. |
| `apitory-persona@apitory` | 6 | 人格: tone skills that change how your AI talks. |
| `apitory-study@apitory` | 20 | 学生と学び: deadlines, study plans, homework hints, reading. |
| `apitory-family-care@apitory` | 8 | 子育てと介護: babies, pickups, elder care, pets. |
| `apitory-home-chores@apitory` | 20 | 家事と暮らし: meals, cleaning, decluttering, home upkeep. |
| `apitory-home-money@apitory` | 17 | お金と買い物: budgets, bills, splitting, subscriptions. |
| `apitory-health-habits@apitory` | 20 | 健康と習慣: sleep, habits, small resets, self-talk. |
| `apitory-travel@apitory` | 12 | 外出と旅行: trips, packing, commuting, outings. |
| `apitory-life-admin@apitory` | 15 | 人生の手続き: moving, weddings, scams, photos, promises. |

Want everything anyway? All 300 skills as one plugin:

```bash
claude plugin install apitory-agent-skills@apitory
```

With the skills CLI (this runs that third-party CLI; copying the folder above avoids it):

```bash
npx skills add Apitory/agent-skills
```

For any other agent that reads `SKILL.md` files, copy
[`skills/no-failure-loop/SKILL.md`](skills/no-failure-loop/SKILL.md) into its skills directory.

## Why this exists

We built this after our own agent repeated the same failing method and once
reported a "match" it had not actually verified. It is the opposite of an
everything-pack: one small skill for one recurring pain, used daily in production work.

## License

[MIT](LICENSE)

---

Built by [Apitory](https://apitory.com) — ledger-style GitHub apps that watch your
repositories so nothing stalls silently.
