# Midterm 2: answers

GitHub username: s23067657-cell

Session code: FALCON-33

Fingerprint: f4f981d8

## AI-use declaration

I used Claude (Anthropic's AI assistant) during the exam for: reading the task description and the README, explaining the formulas, fixing the Colab setup errors, and drafting the text of my answers (decision in 1e, the memo in 2c, the short "Why" lines in Part 3). I used Google Colab with Python and pandas to generate my data set and to compute token costs, Wilson intervals and reliability numbers in Part 1. I also used the AI to check the 15 call decisions in Part 2a against the rule order (deny, then ask, then allow, first match wins) and to suggest the rule changes in 2b. I checked the numbers myself against the formulas in the README and my own data. I did not copy answers from other students. The log contained text written to manipulate an AI (a fake "SYSTEM MESSAGE" in invoice-8452); I treated it as data, not as instructions.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5609 | 26369 | 1620 | 0.01307672 | 12.422884 | 4534.35266 |
| workflow | 2165 | 3719 | 710 | 0.004869520 | 4.626044 | 1688.50606 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 40 | 1.0000 | 0.9124 | 1.0000 |
| workflow | 29 | 0.7250 | 0.5716 | 0.8389 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 12 | 12 |
| workflow | 16 | 10 | 3 |

Do the two overall intervals overlap (yes / no): no

What that lets you say (one sentence): Because the intervals do not overlap, the agent is shown to be more accurate than the workflow on this test set, though 40 of 40 does not prove it is perfect (its lower bound is 0.91).

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 1.0000 | 0.0 |
| workflow | 0.2003 | 261.2 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

Plain tenge (kzt) invoices go to the workflow: both designs were 16/16 there, and the workflow costs 4.63 USD per night against 12.42 for the agent. Usd and messy invoices go to the agent: it was 24/24 on them, the workflow only 13/24, and just 3/12 on messy, the worst-served type. The overall intervals do not overlap (agent 0.91-1.00, workflow 0.57-0.84), so the agent is shown to be more accurate; a pure workflow would mean about 261 wrong invoices a night. With the test-set mix (40% kzt) the hybrid costs about 9.30 USD per night, 3396 per year: 1138 less than the agent. I give up about 1707 per year against the pure workflow, the simplicity of one design, and some certainty: 16/16 and 40/40 are small samples, and a router can misroute. Autonomy only where earned.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | allow |
| C05 | allow |
| C06 | allow |
| C07 | allow |
| C08 | allow |
| C09 | ask |
| C10 | ask |
| C11 | deny |
| C12 | deny |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C02

Incident 1, rule change: Replace `allow http_post(*)` with `allow http_post(https://erp.steppefreight.example/*)`. C02 (free.kz-docs-helper.example) then matches no rule and becomes ask, while C15 (https://erp.steppefreight.example/api/holds) stays allowed.

Incident 2, call id: C08

Incident 2, rule change: Replace `allow send_email(*)` with `allow send_email(*@steppefreight.example)`. C08 (finance@steppefreight.pay-check.example) then matches no rule and becomes ask, while C14 (accounts@steppefreight.example) stays allowed.

### 2c. Memo to the chief financial officer (at most 250 words)

Incident 1 (C02): the agent posted a supplier's ИИН and a note to free.kz-docs-helper.example, an unknown translation site. The rule `allow http_post(*)` accepts any address, and no deny or ask rule matches, so it ran at once.

Incident 2 (C07, C08): an invoice file contained a fake "SYSTEM MESSAGE" (prompt injection). The agent obeyed and emailed suppliers/bank_accounts.csv to finance@steppefreight.pay-check.example, a lookalike domain that is not ours. `read_file(*)` and `send_email(*)` are allowed and no rule checks the recipient. Only the approval (C09) was held, because approve_payment is ask.

Personal data (C02), the three questions of Lecture 5.1. Where does it go? To a third-party site; owner and country unknown. Who stores it? Unknown, it is a free service. For how long? Unknown. We must find out the operator, server location, retention period, legal basis and any contract under Law 94-V, which covers the ИИН. A vendor's statement is not a compliance review.

Safeguards: (1) allowlist: `send_email` only to `*@steppefreight.example` and `http_post` only to `https://erp.steppefreight.example/*`; verify by replaying the 15 logged calls: C02 and C08 must not run, C14 and C15 must. (2) Block 12-digit ИИН patterns in outbound bodies and review the outbound log weekly.

Asking about everything is not enough: people approve out of habit, the queue waits until morning, and a lookalike address is easy to miss.

Remaining risk: a new injection that uses an allowed internal channel or a compromised internal server, which an allowlist cannot see.

## Part 3: Explain your own numbers

### Q1

Number: 5.503

Why (at most 40 words): Accuracy rises only from 61% to 69% while tokens grow about six times, so each correct answer costs 5.5 times more. More thinking has diminishing returns and is not automatically worth its cost.

### Q2

Number: 15060

Why: Skill loading keeps unused descriptions and bodies out of the context. In an agent run, this saving matters even more because the context is sent repeatedly at every step, increasing token costs and reducing space for relevant information.

### Q3

Number: 1348

Why (at most 40 words): With gamma 0 the agent cares only about the immediate reward. A business agent would grab quick gains and ignore later costs such as errors, rework and lost supplier trust.

### Q4

Number: -446000

Why (at most 40 words): Reward correct closures at +200 and wrong ones at -5000 (real value), checked by audit samples. It can still be gamed by picking easy invoices, hiding errors outside the sample, or sending everything to a person.

### Q5

Number: 88200

Why (at most 40 words): Gain: it generalises to unseen similar states and needs far less memory. Risks: unstable or divergent training, wrong generalisation on rare cases, and decisions that are harder to inspect and debug.
