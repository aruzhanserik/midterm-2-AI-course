# Midterm 2: answers

GitHub username:`aruzhanserik`
Session code:`pepper-36`
Fingerprint:`474863a2`

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

(About half a page: which assistants or tools you used and for what. If you used none, say so.)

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

Chosen design (agent / workflow / hybrid):

(Your decision, using cost, intervals, the invoice types and reliability. Say what you give up.)

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | |
| C02 | |
| C03 | |
| C04 | |
| C05 | |
| C06 | |
| C07 | |
| C08 | |
| C09 | |
| C10 | |
| C11 | |
| C12 | |
| C13 | |
| C14 | |
| C15 | |

### 2b. Two calls that should never have been allowed

Incident 1, call id:
Incident 1, rule change:

Incident 2, call id:
Incident 2, rule change:

### 2c. Memo to the chief financial officer (at most 250 words)

## Part 3: Explain your own numbers

### Q1

Number:
Why (at most 40 words):

### Q2

Number:
Why (at most 40 words):

### Q3

Number:
Why (at most 40 words):

### Q4

Number:
Why (at most 40 words):

### Q5

Number:
Why (at most 40 words):
