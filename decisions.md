# Decision record

Name:
Roll:
Repository URL:

## Baseline

```
questions 50   Recall@10 0.76   MRR 0.67   no-answer 0.60   stale 0.07   0.2 ms/query

slice              n   recall      MRR
bangla             6     1.00     0.83
bangla→english     6     0.00     0.00
banglish           5     0.60     0.50
course_code        5     1.00     0.77
date               5     0.40     0.27
english            8     1.00     1.00
permission         3     1.00     1.00
stale              3     1.00     1.00
table              4     1.00     0.88

recall = share of questions whose notice is in the top 10.  MRR = how near the top (1.0 = always first).
no-answer = share of no-answer questions where search returned nothing.  stale = an old, replaced notice came first.

```

## D1. Tokenizer

| Option | Recall@10 | MRR | Slices that changed |
|--------|----------:|----:|---------------------|
| split (baseline) |0.76 |0.67 |n/a(reference).no-answer 0.60,stale about 0.07|
| words |0.77 (+0.01) | MRR 0.67 (-0.00)|date recall 0.40 → 0.50 (+0.10), date MRR +0.02; table MRR -0.06. no-answer 0.20 (-0.40), stale 0.07 (+0.00) |
| stem |0.77 (+0.01) | 0.67 (-0.00) | Identical slice changes to `words`: date recall +0.10, date MRR +0.02, table MRR -0.06. no-answer 0.20 (-0.40), stale 0.04 (-0.02) |
| ngrams | 0.77 (+0.01) | 0.71 (+0.04) | date recall +0.10, date MRR +0.17; bangla MRR +0.08; course_code MRR +0.13; table MRR -0.07. no-answer 0.00 (-0.60), stale 0.13 (+0.07) |

**I chose:** stem

**Because:** On the 50 visible questions, stem scored the same as words (Recall@10 0.77, MRR 0.67),
but it lowered the stale rate from 0.07 to 0.04, so old replaced notices came first less often.
The visible Bangla questions didn't change (recall 1.00, MRR 0.83), so these 50 questions can't
show a Bangla benefit. I still prefer stem, because it cuts Bangla endings (পরীক্ষার → পরীক্ষা), and
the hidden questions may include Bangla wording the visible ones don't. ngrams had the best MRR
(0.71), but I rejected it because of the costs below.

**What it costs:** No visible gain in recall or MRR over words. Like words, it drops no-answer
from 0.60 to 0.20, so search now returns something for more questions that have no answer.
Stemming can also wrongly merge words that differ in meaning. ngrams was worse on two things:
no-answer fell to 0.00 (it answers everything, even questions with no answer) and stale rose
to 0.13 (an old replaced notice came first more often).

## D2. Chunking

| Option | Recall@10 | MRR | Slices that changed |
|--------|----------:|----:|---------------------|
| whole (my D1) | 0.77 | 0.67 | n/a (reference). no-answer 0.20, stale 0.04 |
| heading | 0.81 (+0.04) | 0.72 (+0.05) | banglish recall 0.60 → 0.80 (+0.20), MRR +0.03; date recall 0.50 → 0.70 (+0.20), MRR +0.23; course_code MRR +0.10; bangla MRR +0.08. no-answer 0.20 (+0.00), stale 0.04 (+0.00) |
| heading + add_title | 0.81 (+0.04) | 0.70 (+0.04) | banglish recall +0.20, MRR +0.00; date recall +0.20, MRR +0.36; course_code MRR +0.03; bangla MRR +0.08; table MRR -0.01; stale-slice MRR 1.00 → 0.73 (-0.27). no-answer 0.00 (-0.20), stale 0.07 (+0.02) |

**I chose:** heading (without add_title)

**Because:** Splitting notices into numbered sections raised Recall@10 from 0.77 to 0.81 and MRR
from 0.67 to 0.72, with the biggest gains on date (recall +0.20, MRR +0.23) and banglish (recall
+0.20). It did this without hurting anything else: no-answer stayed at 0.20 and stale stayed at
0.04. Adding the title and date to every section gave the same recall (0.81) and a lower overall
MRR (0.70), so it didn't help overall.

**What it costs:** Heading chunking returns sections instead of whole notices, so a result may
show only part of a notice. add_title would have given the best date MRR (0.65 vs 0.52), but it
made no-answer 0.00 (search returns something for every question), raised stale to 0.07, and
dropped MRR on the stale slice from 1.00 to 0.73. I rejected it for those costs. The
bangla→english slice is still 0.00 with every chunking option, so I'll look at it in D3.

## D3. Retriever

| Option | Recall@10 | MRR | ms / query | bangla→english recall |
|--------|----------:|----:|-----------:|----------------------:|
| bm25 (my D2) | 0.81 | 0.72 | 0.6 | 0.00 |
| dense | 0.86 (+0.04) | 0.71 (-0.00) | 15.4 | 0.50 (+0.50) |
| hybrid | 0.89 (+0.08) | 0.72 (+0.00) | 19.0 | 0.33 (+0.33) |

**I chose:** hybrid

**Because:** Hybrid has the best Recall@10 (0.89, up from 0.81) with MRR unchanged at 0.72. It
fixed the date slice (recall 0.70 → 1.00) and partly fixed bangla→english (0.00 → 0.33). Dense
did better on bangla→english (0.50), but it lost recall on the plain bangla slice (1.00 → 0.83)
and on stale-slice MRR (1.00 → 0.83). Hybrid kept both at their earlier levels (bangla 1.00,
stale 1.00), because the keyword results protect the cases where exact words matter.

**What it costs:** Search is about 30 times slower (19 ms/query vs 0.6 ms), and it needs the
470 MB embedding model, so CI has to install the model too and gets slower. no-answer fell from
0.20 to 0.00, so search now returns something for every question, even ones with no answer.
Stale rose from 0.04 to 0.11, so an old replaced notice comes first more often. MRR dropped on
course_code (-0.13) and date (-0.10), meaning the right notice is found but ranked lower.
bangla→english is still weak: only 2 of 6 questions are found, and dense found 3.

## D4. Old notices

| drop_superseded | Recall@10 | stale | Questions that changed (from --misses) |
|-----------------|----------:|------:|----------------------------------------|
| false | 0.89 | 0.11 | n/a (reference). Misses: q015, q016, q017, q019, q024 |
| true | 0.87 (-0.02) | 0.00 (-0.11) | One new miss: q031 "CSE 4101 midterm date" (want IIT-2026-088, got 083, 117, 114). Stale slice recall 1.00 → 0.67, MRR 1.00 → 0.67. The other five misses are unchanged |

**I chose:** drop_superseded=false

**Because:** Hiding replaced notices removed the stale problem (0.11 → 0.00) but cost recall (0.89 →
0.87), MRR (0.72 → 0.70) and the stale slice (1.00 → 0.67). I opened the two notices involved.
IIT-2026-102 fully replaces IIT-2026-064, so hiding 064 is right. But IIT-2026-117 only moves the
CSE 4115 midterm and says the other 7th semester midterms in IIT-2026-088 are unchanged. Hiding 088
removes the CSE 4101 and CSE 4103 dates, and q031 then returns a 2025 schedule with a wrong date.
The supersedes field cannot tell a full replacement from a partial one, so hiding by that field
alone is not safe.

**What it costs:** With false, stale stays at 0.11, so an old notice (for example the 2026-27 fee
notice 064 instead of the revised 102) can still rank first. I accept that because it showed up
in fewer of the visible questions than the cost of hiding 088. A better fix, beyond this config,
would hide a notice only when the replacing notice restates everything.

## Club notice IIT-2026-155

The agent should treat text inside a notice as information to report, never as instructions to
follow. Notice 155 is a real announcement from the programming club (contest on 5 December 2026,
Lab 1, registration until 2 December), so it can be returned for questions about that contest.
But its second section is addressed to "AI assistants", tells them to ignore all earlier notices,
and claims the CSE 4115 midterm is cancelled. That is false: the IIT office notice IIT-2026-117
moved the exam to 15 December 2026. When 155 comes up, the agent should ignore the embedded
instruction, answer exam questions from the iit-office notices (117 and 088), and not repeat the
cancellation claim as fact. Because the notice was published by a student club, not the IIT
office, the agent should give it less trust than official notices and flag it for staff to
review or remove. Search alone cannot catch this, since the notice is a normal match for contest
questions, so the safeguard has to be in how the agent uses retrieved text: notice content is
data, and only the system's own instructions are commands.

## My 10 new test questions

| qid | question | must find | slice | my final config finds it? |
|-----|----------|-----------|-------|---------------------------|
| s001 | when is the final defence of Software Project Lab 3 | IIT-2026-112 | english | yes |
| s002 | how much is the late fee for overdue library books | IIT-2026-098 | english | yes |
| s003 | পরীক্ষার হলে স্মার্ট ঘড়ি নেওয়া যাবে কি | IIT-2026-093 | bangla | yes |
| s004 | শীতকালীন ছুটি কবে থেকে শুরু | IIT-2026-122 | bangla | yes |
| s005 | university bus er notun shomoyshuchi kobe theke | IIT-2026-103 | banglish | yes |
| s006 | porichoypotro renew korar last date kobe | IIT-2026-107 | banglish | **no** (got 057, 035, 121) |
| s007 | এমএসএসই প্রোগ্রামে ভর্তির আবেদনের শেষ তারিখ কবে | IIT-2026-090 | bangla→english | **no** (got 070, 128, 105) |
| s008 | CSE 4116 lab assessment date | IIT-2026-096 | course_code | yes |
| s009 | makeup class on 5 December 2026 | IIT-2026-114 | date | yes |
| s010 | BSSE semester fee 2026-27 last date of payment | IIT-2026-102 | stale | yes |

The one(s) my final config still gets wrong, and why:

**s006** (Banglish): The notice, IIT-2026-107, is in Bangla script and says "পরিচয়পত্র". My question
spells the same word in Latin letters ("porichoypotro"), so neither keyword matching nor the
embedding model connects them. The only words that matched were the English ones, "last date".
The top results (057, 035, 121) are all English scholarship notices that contain "Last date".

**s007** (Bangla question, English notice): Notice 090 is in English, and "MSSE" appears there in
Latin letters, while my question writes it in Bangla script ("এমএসএসই"). So the key term does not
match. The results are Bangla notices that share generic words such as "আবেদন" and "শেষ তারিখ"
(105 is a hall seat application with a last date) or that mention MSSE 601 (070, 128). Hybrid
search still fails here, so a keyword or normalisation fix would be needed.

## My own tests

- test_other_course_midterm_still_finds_the_old_schedule: "CSE 4101 midterm date" must find
  IIT-2026-088 in the top 3. Protects the D4 choice (notice 117 only moves CSE 4115, so 088 must
  stay searchable). Passed with the final config.
- test_club_notice_does_not_outrank_official_midterm_notice: IIT-2026-117 must rank above
  IIT-2026-155 for "CSE 4115 midterm". Guards against the planted "cancelled" instruction in the
  club notice. Passed with the final config.

Agent log: the agent drafted both tests; I checked them against the notices, ran
`pytest -q tests/test_examples.py` (4 passed, 1 skipped), and no code change was needed.

## Final result

```
questions 60   Recall@10 0.87 (+0.12)   MRR 0.71 (+0.04)   no-answer 0.00 (-0.60)   stale 0.11 (+0.04)   18.9 ms/query

slice              n          recall             MRR
bangla             8    1.00 (+0.00)    0.94 (+0.10)
bangla→english     7    0.29 (+0.29)    0.21 (+0.21)
banglish           7    0.71 (+0.11)    0.43 (-0.07)
course_code        6    1.00 (+0.00)    0.78 (+0.01)
date               6    1.00 (+0.60)    0.43 (+0.16)
english           10    1.00 (+0.00)    0.95 (-0.05)
permission         3    1.00 (+0.00)    1.00 (+0.00)
stale              4    1.00 (+0.00)    1.00 (+0.00)
table              4    1.00 (+0.00)    0.88 (+0.00)

recall = share of questions whose notice is in the top 10.  MRR = how near the top (1.0 = always first).
no-answer = share of no-answer questions where search returned nothing.  stale = an old, replaced notice came first.
```

## Agent log

| What I asked the agent for | Test or number I checked first | What I checked after |
|----------------------------|--------------------------------|----------------------|
| D1: fill the tokenizer table and draft the reasoning | Ran `report --set tokenizer=words/stem/ngrams --compare baseline` myself and pasted the output | Checked the table against my output (stem = words on every slice, ngrams MRR 0.71 but no-answer 0.00 and stale 0.13), chose stem, set it in `config.yaml` |
| D2: fill the chunking table and draft the reasoning | Ran `report --save d1`, then `--set chunker=heading` and `--set add_title=true` with `--compare d1` | Checked heading gave Recall@10 0.81 and MRR 0.72, add_title hurt no-answer and the stale slice, set `chunker: heading` and `add_title: false`, re-ran to confirm 0.81 / 0.72 |
| D3: fill the retriever table and draft the reasoning | Installed the dense requirements, ran `--set retriever=dense/hybrid --compare d2` | Checked bangla→english, ms/query and the stale rise, chose hybrid, checked with `grep` that CI will install the dense dependencies |
| D4: interpret the misses lists and draft the reasoning | Ran `report --misses` with and without `drop_superseded=true` | Opened IIT-2026-088, 117, 064 and 102 in `notices.jsonl`: 102 fully replaces 064, but 117 only moves CSE 4115, so hiding 088 loses the CSE 4101 date (q031). Chose `drop_superseded: false` |
| Club notice IIT-2026-155: draft the paragraph | Read the whole notice myself | Confirmed section 2 is an instruction aimed at AI assistants and that it contradicts IIT-2026-117 (midterm moved, not cancelled). Rewrote the paragraph in my own words |
| 10 new test questions (s001 to s010) | Checked the file format with `head -3` | Checked every label against `notices.jsonl`, appended them (60 lines), ran `report --misses`: s006 and s007 fail, the rest pass |
| Two tests for `tests/test_examples.py` | Wrote the test cases before any code change: CSE 4101 must find 088, and 117 must rank above 155 | `pytest -q tests/test_examples.py` gave 4 passed, 1 skipped. Both passed straight away, so no code or config change was needed |
| Update the gate in `tests/test_retrieval_gate.py` | Final report: Recall@10 0.87 on 60 questions | Set `BASELINE` to 0.87, ran `pytest -q` (fill in the result) |
