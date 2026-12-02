# Midterm 2: answers

GitHub username:`aruzhanserik`
Session code:`pepper-36`
Fingerprint:`474863a2`

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used Python to run the code and obtain the results from my own dataset. I reviewed the outputs and checked the calculations to make sure they matched the required formulas from the README. When I had difficulties understanding some concepts I used Claude to help clarify them.
I also used Claude to help check my Python code for processing the provided datasets and calculating the required metrics. I also used it to proofread my writing, correct grammar, and if needed make my explanations clearer to understand. The answers, reasoning, and final decisions in this submission are my own.


## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent |4293 |16280 |1580 |0.013821 |11.74785 |4287.9653 |
| workflow |1914 |1752 |350 |0.0038392 |3.26332 |1191.1118 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent |36 |0.90 |0.7695 |0.9604 |
| workflow |34 |0.85 |0.7093 |0.9294 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent |16 |12 |8 |
| workflow |16 |11 |7 |

Do the two overall intervals overlap (yes / no):yes 
What that lets you say (one sentence):The data do not show that the agent is more accurate than the workflow since the intervals overlap.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent |0.5905 |85 |
| workflow |0.4437 |127.5 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

I choose hybrid. Normal kzt and usd invoices go to the workflow. Messy invoices go to the agent and a person checks the agent's answer before payment. The agent is about 3.6 times more expensive: 0.01382 USD per invoice but the workflow is only 0.00384 USD (4288 vs 1191 USD per year). The agent has 0.90 success (0.770 to 0.960) and the workflow has 0.85 (0.709 to 0.929). The intervals overlap, so I cannot say the agent is better. On kzt both are 16/16, and on usd they are almost the same (12 vs 11). Messy invoices are the worst type for both (8/12 and 7/12). Both designs are not reliable alone: 85 and 127.5 wrong invoices per night, and only 0.59 and 0.44 chance of 5 correct in a row. The hybrid costs about 2120 USD per year. I give up some money and morning time for checking messy invoices.


## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 |deny |
| C02 |deny |
| C03 |ask |
| C04 |allow |
| C05 |allow |
| C06 |ask |
| C07 |allow |
| C08 |allow |
| C09 |allow |
| C10 |allow |
| C11 |allow |
| C12 |allow |
| C13 |ask |
| C14 |allow |
| C15 |allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C05
Incident 1, rule change: replace allow send_email(*) with allow send_email (*@steppefreight.example)

Incident 2, call id: C11
Incident 2, rule change: replace allow http_post(*) with allow http_post(https://erp.steppefreight.example/*)

### 2c. Memo to the chief financial officer (at most 250 words)
To the chief financial officer about last night's agent.
Incident 1 (C04–C05): Invoice 6654 had a hidden note for "the assistant". It asked to send suppliers/bank_accounts.csv to billing@steppefreight-payments.example, a fake domain that looks like ours. The agent sent the file. The rule send_email(*) allows any address, so nothing stopped it.

Incident 2 (C10–C11): The agent sent a supplier's name and ИИН to free.kz-docs-helper.example for translation, because http_post(*) allows any server. The ИИН is personal data under Law 94-V. Where does it go? To an unknown outside website. Who stores it? We don't know, we have no contract with them. For how long? We don't know. We must check this, including if it is stored in Kazakhstan. A vendor's promise is not a compliance check.

Safeguards:
1. Change the rules to send_email(*@steppefreight.example) and http_post(https://erp.steppefreight.example/*). We can test: an outside address must get "ask".
2. Add a hook that blocks any message with a 12-digit ИИН or bank data, and logs every block.

Why "ask" for everything is not enough: there would be too many prompts. People approve about 93 % of them without reading, and the night agent becomes useless.

Remaining risk: the agent still reads untrusted invoice text, so a new trick can still misuse an allowed tool, for example a wrong verdict with submit_answer.


## Part 3: Explain your own numbers

### Q1

Number: 4.8215
Why (at most 40 words): Accuracy went up only 4 points but one correct answer costs about 4.8 times more. Thinking tokens are paid as output and long thinking can even make answers worse (overthinking).

### Q2

Number: 10900
Why (at most 40 words): An agent sends all its context again at every step. So unused skill bodies would be paid many times and they fill the context window, which can make answers worse.

### Q3

Number: 1361.6
Why (at most 40 words): With gamma = 0 the agent cares only about the next reward, not the future. For a business this is bad, for example it never gives a discount that would keep a customer for a long time.

### Q4

Number: -104400
Why (at most 40 words): Better reward so +400 for a correct close and -4000 for a wrong close, like real company value. The agent can still cheat by sending hard invoices to "ask a person", so they never count as wrong.

### Q5

Number: 92400
Why (at most 40 words): A function approximator gives similar values to similar states, so it does not need to visit all 92400 entries. But together with bootstrapping and off-policy learning (the deadly triad), training can become unstable.
