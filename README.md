<img src="assets/hero.svg" alt="Two figures for the same question. Two AI models answered 1,194.10 euros. The correct figure is 5,589.80 euros." width="100%">

# Cheaper AI, fewer wrong figures

`Python` `SQL` `SQLite` `LLM evaluation` `Text-to-SQL` `Model routing` `Groq` `OpenRouter`

Your team asks a question in plain English: "How much did we sell in May to customers aged 25?" An LLM turns it into a SQL query, runs it on the company's database and gives the amount.

There are two risks: paying for a powerful model when a small one is enough, and sending a customer a wrong figure that looks right.

**This project tackles both.** It **routes** each question to the cheapest model that can handle it, makes three models **vote** when the figure matters, and calls a person when they disagree.

<img src="assets/benefits.svg" alt="24% lower cost with the same 20 right answers. Wrong answers from 3 to 0 out of 20 with a vote. 15 of 20 still right, and none wrong, when the best model is gone." width="100%">

## The project

Companies would like AI to answer the routine data questions that analysts handle today. The goal here was to find out when its figures can be trusted, how to catch the wrong ones, and how little it can cost. We worked in three steps:

1. **Measure.** Six LLMs got the same prompt for each of 20 questions on a SQLite shop database. A Python script ran their SQL and compared each result with a verified one. Scores went from 13 to 20 out of 20.
2. **Protect.** We built a 2-of-3 vote. If two models return the same value, it is sent. If not, the system abstains and a person answers.
3. **Decide.** We computed the cost of each setup from the tokens it used, compared it with the cost of a mistake, then chose the best setup for each use. We also tested what happens when the best model is withdrawn.

## What a company gains

- **A smaller AI bill.** Routing rules send simple questions to a low-cost model and the hard ones to a stronger model.
- **Fewer costly mistakes.** Three models vote before a figure reaches a customer. No majority, no figure sent.
- **Analysts with more time.** They step in when the models disagree, not on every question.
- **No dependence on one model.** If a model is withdrawn, the service keeps answering what it can and passes on the rest.
- **The right model for the job.** Models are compared on the company's own type of questions, not on their reputation.
- **Proof for every figure.** Every call is logged with its SQL, tokens and result, so any amount can be traced and recalculated.
- **Protected data.** The generated SQL runs in a read-only sandbox, so the AI cannot change the database.

## Two modes, depending on what is at stake

| | Internal dashboard | Figure sent to a customer |
|---|---|---|
| **Priority** | Lowest cost | No wrong figure |
| **How it works** | Routing: one model, chosen for each question | 2-of-3 vote, a person is the backup |
| **Right answers in our test** | 20 out of 20 | 20 out of 20 |
| **Cost of AI** | $0.30 for 1,000 questions, against $0.39 with the strongest model every time | Higher: three models for each question |

Why pay for three models? One answer costs a fraction of a cent. We estimated a wrong figure shown to a customer at $50. At that rate, the cheapest model alone would cost $7.50 per question in mistakes.

## How the vote protects you

<img src="assets/vote.svg" alt="With three models, two agree on 624.80 euros and it is sent. With one model withdrawn, the two others disagree and an analyst answers." width="100%">

Two models can also agree on the same wrong figure: that is the case at the top of this page. We exposed the mistake by running their SQL on a small test database where the right answer is known in advance.

## Tested, not assumed

Six models answered the same 20 revenue questions. We ran five of them; the course supplied the answers of the sixth, Ling. We worked out the correct answers ourselves in SQL, then recomputed them separately in Python.

<img src="assets/results.svg" alt="Results of six models on twenty questions. All are right on the ten questions without age. All 21 wrong answers are on questions about age." width="100%">

The test shows exactly where AI needs help: every model handled sales, dates and products, and every mistake was about a customer's age. That is what makes it possible to save money on the easy questions and add checks on the hard ones.

## Before using it in a real company

This is a prototype, tested on 20 questions. A perfect score on such a small test does not mean zero mistakes: the real error rate could be as high as 16% (95% confidence interval). The savings were measured on the same questions. Before real use, a company should:

1. Test it on a few hundred real questions from the company.
2. Replace our $50 estimate with the company's own cost of a mistake.
3. Decide which data may be sent to outside AI providers.
4. Have a person check a random sample of answers every week.

Costs use list prices of 2 December 2026; the tests ran on free plans.

**[See the code, the logs and the full analysis](https://github.com/TPautras/Next-Gen-AI)** (team project, ESILV, 2026)
