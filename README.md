<img src="assets/hero.svg" alt="Two figures for the same question. Two AI models answered 1,194.10 euros. The correct figure is 5,589.80 euros." width="100%">

# Can you trust a figure written by AI, at the lowest cost?

Ask an AI model "how much did we sell in May?" and it writes a database query, runs it and gives you an amount. It is fast and almost free. But a wrong amount looks exactly like a right one, and the model does not warn you.

This project has two goals: catch the wrong figures before they reach a customer, and spend as little as possible on AI while doing it.

**The result:** three inexpensive models that vote, with a person as backup, gave 20 right answers out of 20. The cheapest model alone gave 17. For internal use, sending each question to the cheapest reliable model cut the cost of calls by about 24%, with the same 20 out of 20.

## 1. Test the models

Six free models answered the same 20 revenue questions on a shop database. We ran five of them; the course supplied the answers of the sixth, Ling. We wrote the correct answers ourselves in SQL, then recomputed them separately in Python.

<img src="assets/results.svg" alt="Results of six models on twenty questions. All are right on the ten questions without age. All 21 wrong answers are on questions about age." width="100%">

Sums and dates were never a problem. "Customers who are exactly 25" was: many queries forgot people whose birthday had not come yet that year.

## 2. Catch the errors

One model cannot tell you that it is wrong. Three models can disagree.

<img src="assets/vote.svg" alt="With three models, two agree on 624.80 euros and it is sent. With one model withdrawn, the two others disagree and an analyst answers." width="100%">

Agreement is still not proof. The wrong figure at the top of this page came from two models that made the same mistake. A small test database, with one customer for each birthday case, exposes it.

## 3. Choose by the cost of a mistake

We assumed that a wrong figure shown to a customer costs $50, and that asking an analyst costs $5.

| Setup | Right | Wrong | Sent to an analyst | Mistakes and analyst, per question |
|---|---:|---:|---:|---:|
| Cheapest model alone | 17 | 3 | 0 | $7.50 |
| First panel of three | 18 | 0 | 2 | $0.50 |
| **Final panel of three** | **20** | **0** | **0** | **$0.00** |

One call to the cheapest model costs about $0.0002. At that price, saving on calls makes no sense if it lets a $50 mistake through.

The strongest model alone also scored 20 out of 20. We still chose the vote, because a single model gives no signal on the day it fails.

**Cutting the AI bill.** Not every question needs the strongest model. Sending simple questions to the cheapest model, and the harder age questions to the strongest one, kept 20 right answers out of 20 and cut the cost of calls by about 24%. That suits an internal dashboard. The rule was written from these same 20 questions, so it still needs a fresh test.

| For 1,000 questions | Right, out of 20 | Cost of calls |
|---|---:|---:|
| Strongest model every time | 20 | $0.39 |
| **Cheapest reliable model for each question** | **20** | **$0.30** |

These are list prices of 2 December 2026. The tests themselves ran on free plans.

**When a model disappears.** We replayed the test without the strongest model. The same panel gave 15 right answers, 0 wrong, and passed 5 questions to an analyst. It answered less often, but never wrongly.

## What this does not prove

- **Twenty questions is a small test.** With 0 errors out of 20, the true error rate could still be as high as 16% (95% confidence interval).
- **The questions come from the course,** not from real customers, and the final panel was judged on the same 20 questions.
- **The $50 and $5 are assumptions.** A real company would supply its own.

In production nobody knows the right answer in advance, so the next step is a weekly check: draw real questions at random, have an analyst answer them, and track the error rate.

## Under the hood

| Part | Used here |
|---|---|
| Language and data | Python, SQL, SQLite |
| Models | gpt-oss-120b, gpt-oss-20b, Qwen 3.8 27B, North Mini Code, Dots 3 Note, Ling 3.0 Flash |
| Access | Groq and OpenRouter, free plans |
| Safety | Queries run read-only, and every call is logged |

**[See the code, the logs and the full analysis](https://github.com/TPautras/Next-Gen-AI)** (team project, ESILV, 2026)
