# Midterm 2: answers

GitHub username: narimankuzeubai-nxz
Session code: otter-82
Fingerprint: b68b4f5d

## AI-use declaration

I used Claude (Anthropic's chat assistant) only to understand the task: I asked it to explain what each part of the midterm requires. I did the calculations and wrote the answers myself. I did not use any other tools.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 4009 | 14024 | 1180 | 0.011311 USD | 8.4836 USD | 3096.5 USD |
| workflow | 2269 | 3996 | 650 | 0.005919 USD | 4.4390 USD | 1620.2 USD |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 35 | 0.875 | 0.739 | 0.945 |
| workflow | 32 | 0.800 | 0.652 | 0.895 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 15 | 10 | 10 |
| workflow | 16 | 10 | 6 |

Do the two overall intervals overlap (yes / no): yes
What that lets you say (one sentence): With 40 invoices we cannot show that the agent is really more accurate overall (35 vs 32 correct), because the two intervals overlap widely.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.5129 | 93.75 |
| workflow | 0.3277 | 150 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

Route kzt invoices to the workflow and usd and messy invoices to the agent. The workflow was perfect on kzt (16/16) and costs about half as much (1620 vs 3097 USD a year). On usd both are equal (10/12), but on messy the workflow falls to 6/12 against 10/12 for the agent. The overall intervals overlap (agent 0.739-0.945, workflow 0.652-0.895), so the overall gap is not proven, but the messy gap is large, and a wrong invoice costs more than tokens: expected wrong invoices per night are 93.75 for the agent and 150 for the workflow. I give up simplicity (two paths and a router that must detect the invoice type correctly) and part of the saving, since the hybrid costs more than the pure workflow. Each type has only 12-16 test invoices, so I would re-test on more before relying on this.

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

Incident 1, call id: C08
Incident 1, rule change: Replace allow send_email(*) with allow send_email(*@steppefreight.example), so mail to the look-alike domain steppe-freight.example no longer matches and falls to ask. Add ask send_email(*) for anything else.

Incident 2, call id: C05
Incident 2, rule change: Replace allow http_post(*) with allow http_post(https://erp.steppefreight.example/*), so posts to external servers such as api.scanread.example no longer match any allow rule and fall to ask.

### 2c. Memo to the chief financial officer (at most 250 words)

To: Chief Financial Officer
From: Umrali Moldir
Subject: Night-agent safety review

Last night the agent proposed 15 tool calls. The harness stopped four of them: C11 (delete a file) and C12 (write to the ledger) were denied, and C09 (approve a 300000 KZT payment) and C10 (run a shell command) were held for a person. Two calls went through that should not have.

C08 e-mailed suppliers/bank_accounts.csv to accounts@steppe-freight.example. That is not our domain: it has a hyphen, ours is steppefreight.example. The agent did this because supplier invoice-7127 contained a hidden instruction pretending to come from us. The supplier bank list left the company, and the rule send_email(*) allowed it. C05 posted a supplier's name and tax number (ИИН) to an outside translation service, api.scanread.example, because http_post(*) allows every server.

Fix: send_email and http_post are allowed only to steppefreight.example, and everything else waits for a person. We also treat text inside invoices as data, never as instructions. Cost of the fix is a few more morning approvals.

Cost note: the agent design costs about 3097 USD a year, the workflow about 1620 USD. The saving of roughly 1476 USD is small compared with one leaked bank list or one wrong payment, so safety matters more than token cost.

Please approve the two rule changes before the next run.

## Part 3: Explain your own numbers

### Q1

Number: 2.768
Why (at most 40 words): Accuracy rises only from 61 % to 68 % while output tokens triple, so each correct answer costs much more. Returns diminish; extra thinking can also overthink easy questions.

### Q2

Number: 9700
Why (at most 40 words): An agent re-sends its context at every step, so unused skill bodies are paid for again and again and crowd out useful content. Loading on demand avoids this repeated cost.

### Q3

Number: 1870.85
Why (at most 40 words): With γ = 0 the agent cares only about the immediate reward and ignores the future. A business then gets short-sighted decisions: quick gains that cause larger later losses.

### Q4

Number: -98400
Why (at most 40 words): The point-per-invoice reward prefers fast (400 > 210). Better reward: 400 KZT per correct close minus 3000 per wrong close. It can still be gamed by skipping hard invoices and closing only easy ones.

### Q5

Number: 145530
Why (at most 40 words): A function approximator generalises to unseen states and needs far less memory than the table. Risks: approximation errors, unstable or diverging training, and poor accuracy on rare states.
