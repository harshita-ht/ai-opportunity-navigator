# AI Idea-to-Scale Playbook

A practical guide to choosing the right AI ideas and getting them from pilot to production.

**Who it is for:** AI enablement leads, transformation and operations teams, business sponsors and service owners.

**How to use it:** follow the stages in order and copy the templates at the end. You can use it with the AI Idea-to-Scale Navigator prototype or with your own forms and tracker.

> The numbers in this playbook, such as 5–10 users and 30 days, are suggested starting points, not industry standards. Adjust them to your case volumes and level of risk.

## The model on one page

| Stage | Question to answer | Led by | Possible outcomes |
| --- | --- | --- | --- |
| **1. Intake** | Is there a real business problem? | Submitter | Complete request, or more information needed |
| **2. Prioritization** | Is it worth doing, and safe to try? | Main reviewer | Pilot, investigate, use a non-AI solution, or defer |
| **3. Pilot** | Does it work, and do people want it? | Pilot lead | Scale, extend once, or kill and archive |
| **4. Scale and operate** | Can it run every day and stay valuable? | Service owner | Continue, improve or retire |

## Five principles

1. **Start with the problem, not the tool.** If nobody can describe the problem, do not start a pilot.
2. **Agree what "good" means before building.** Otherwise, almost any result can be called a success.
3. **Match the checks to the risk.** Keep low-risk ideas moving and save specialist time for high-risk ones.
4. **Make stopping normal.** A pilot that ends with a clear lesson has done its job.
5. **Measure use, not excitement.** The best sign of value is people returning without being reminded.

## Who does what

One person can hold more than one role in a small organization, but every role needs a name.

| Role | Main responsibility |
| --- | --- |
| **Submitter** | Describes the problem and answers follow-up questions |
| **Business sponsor** | Confirms the value, funds the work and shares scale-or-stop decisions |
| **AI enablement lead** | Runs the process, helps teams choose measures and shares scale-or-stop decisions |
| **Main reviewer** | Scores the idea and completes the Medium-risk check |
| **Risk specialist** | Reviews High-risk ideas and can block them |
| **Finance** | Agrees how value is calculated and checks the claims |
| **Pilot lead** | Runs the pilot and records results each week |
| **Service owner** | Owns the service after launch, including quality, cost and support |
| **Local champion** | Helps colleagues in one team use the service well |

---

## Stage 1: Intake

**Goal:** filter out ideas that are exciting but do not solve a real problem.

1. Ask for the problem first and the AI idea second.
2. Get rough estimates of volume, time and people affected.
3. Name a senior sponsor.
4. Ask the four risk questions below. "Not sure" is an acceptable answer.

**Move on when:** someone outside the team can understand the problem, who has it and why it matters.

**Warning signs:** the request names a product but no problem, nobody senior supports it, or the benefit is only "to use AI".

## Stage 2: Prioritization

**Goal:** choose the few ideas most worth testing.

### Score the idea

Rate each area from 1 to 5. A score supports the decision; it does not make it.

| Area | Weight | Ask |
| --- | ---: | --- |
| Business impact | 35% | How much time, cost, quality or risk is involved? |
| Technical feasibility | 25% | Can current tools do this reliably? |
| Data readiness | 20% | Is the data available, accurate and allowed to be used? |
| Adoption readiness | 20% | Is there a committed owner, and do users want this? |

### Check the risk separately

The most serious answer sets the tier.

| Question | Low | Medium | High |
| --- | --- | --- | --- |
| What information is used? | Public or internal | Confidential | Highly restricted or regulated |
| What may the AI do? | Draft or recommend | Act after approval | Act without approval |
| What if it is wrong? | Easy to notice and fix | Disrupts work or affects a customer | Financial, legal, compliance or safety harm |
| Do laws or formal policies apply? | No | Yes, and we know the rules; or not sure | Yes, and we need expert advice |

| Tier | What to do |
| --- | --- |
| **Low** | Continue. No extra review is needed. |
| **Medium** | The main reviewer settles any "Not sure" answers and confirms that access is limited, a person checks the output, mistakes can be corrected, and work can continue without the AI. If laws or policies apply, they also confirm that the rules are written down and will be followed. |
| **High** | A risk specialist reviews the idea before the pilot and again before scaling. |

**Move on when:** the score has a written reason and the risk check is complete.

**Warning signs:** every idea scores highly, or the most senior person's idea skips the queue.

## Stage 3: Pilot

**Goal:** find out quickly and cheaply whether the idea deserves to scale.

### Choose the right amount of planning

Use the **fast track** when the idea is Low risk, uses tools and budget you already have, and a person checks every output. Otherwise, use the standard track.

| | Standard | Fast track |
| --- | --- | --- |
| **Users** | 5–10 | 3–5 |
| **Length** | About 30 days | Up to 14 days |
| **Plan** | Full plan with a budget and stop rules | Short plan with one standard stop rule |
| **Targets, owner, end date and gate review** | Required | Required |

Standard stop rule: *pause if a serious mistake gets past the human check, or if information is exposed.*

### Before building

1. Complete the [pilot plan](#pilot-plan).
2. For each measure, record today's level (the baseline), the target and the minimum acceptable result (the floor).
3. Agree the value calculation and hourly rate with Finance.
4. Ask the sponsor to approve the plan, then lock the targets.

### Build and test

1. Build the smallest workflow that can test the idea.
2. Add guardrails: limited access, human review and a clear stop rule.
3. Test on past cases with known answers. Do not involve real users until quality targets are met.
4. Record how the AI goes wrong: its common mistakes, the most serious mistake and what catches it. An average score can hide a rare but serious error.
5. Choose 5–10 users, or 3–5 on the fast track. Include typical users, not only enthusiasts.

### Run it

Run the pilot for about 30 days, or up to 14 on the fast track. Each week, record cases, quality, returning users, time, cost, incidents and feedback. If a stop rule is triggered, pause at once.

### Decide

| Gate | Passes when |
| --- | --- |
| **Quality** | Results meet the target, including for serious errors |
| **Organic pull** | Enough people return without reminders |
| **Unit economics** | Each case is worth more than it costs to run |
| **Runtime readiness** | There is an owner, support, a manual fallback and a realistic integration |
| **Risk** | No high-severity issue is open |

- **Every gate passes:** scale.
- **A gate is narrowly missed and the fix is clear:** extend once, for 15 days.
- **A gate fails, or is still missed after the extension:** stop, record the lessons and archive it.
- **There are too few cases to judge:** run the test for longer. This is not a second chance to fix a weak result.

**Warning signs:** targets change halfway through, reminders drive most of the use, or the pilot has no end date.

## Stage 4: Scale and operate

**Goal:** turn a successful pilot into a reliable service that people keep using.

### Prepare for production

Do not launch until each check is complete, or marked not applicable with a reason:

- [ ] Security review
- [ ] Data approvals and retention
- [ ] System integration
- [ ] Support route
- [ ] Manual fallback tested
- [ ] User and manager training
- [ ] Updated procedures
- [ ] Ongoing funding
- [ ] Named service owner has accepted responsibility

### Help people change how they work

Training alone rarely changes habits. Complete the [enablement plan](#enablement-plan) before the first team joins.

| When | What to do |
| --- | --- |
| **Before launch** | Show each team what will change, using its own work. Brief managers first. |
| **First two weeks** | Give each team a local champion, answer questions quickly and collect workarounds. |
| **After the first month** | Check who has stopped using it and ask why. |
| **If usage drops** | Speak to users within five days, find the cause, fix it and check again two weeks later. |

When usage drops, look for the cause before offering more training:

| What people say | Likely cause | Better response |
| --- | --- | --- |
| "I forgot it was there." | It is outside the normal workflow | Move it into the tool people already use |
| "I don't trust it." | Errors, or no way to check the answer | Show sources, share quality results and fix common errors |
| "It takes longer." | Too many steps or too much checking | Remove steps, or reconsider the use case |
| "I'm not sure how to use it." | A skills gap | Give a short demonstration using real work |

### Roll out in waves

Start with one team. Add the next only when the current team meets its quality and usage targets.

### Review every month

Compare value, cost, usage, quality and incidents with what was expected.

- **On track:** continue.
- **Two missed months in a row:** improve it with a named fix and owner, or retire it.
- **A significant change to the data, model, users or AI authority:** repeat the risk check. If the model changed, repeat the test on past cases too.

**Warning signs:** nobody can name the owner, costs rise unnoticed, or quality is good but fewer people use it.

---

## Measuring value honestly

**Value = cases × time saved per case × agreed hourly rate**

Example: 750 replies × 4 minutes × $45 an hour = **$2,250** a month. After $450 in running costs, the net value is **$1,800**.

- Include the time people spend checking the AI's work.
- Include AI usage, licenses, support and maintenance in running cost.
- Describe time saved as extra capacity unless spending actually falls.
- If the benefit is not time, such as fewer errors, agree another method with Finance.

**No idea how to measure quality?** Agree in one sentence what an acceptable result looks like. Ask someone who knows the work to check about 50 results, then calculate the percentage that are acceptable. Look at serious errors separately.

## Meeting rhythm

| Meeting | How often | Who | Decision |
| --- | --- | --- | --- |
| Idea review | Every week or two | Enablement lead, main reviewers | Which ideas move forward? |
| Pilot check-in | Weekly, 15–30 minutes | Pilot lead, users | What needs fixing? Should it pause? |
| Gate review | End of the pilot | Enablement lead, sponsor; risk reviewer when required | Scale, extend or stop? |
| Service review | Monthly | Service owner, enablement owner | Continue, improve or retire? |
| Portfolio review | Quarterly | Sponsors, Finance, enablement lead | Where should money and time go next? |

## Getting started in 90 days

| Days | Focus |
| --- | --- |
| **1–30** | Name the roles, agree the risk questions and scoring, and collect ideas from one or two departments |
| **31–60** | Choose one Low-risk pilot, agree its targets, then build and test it |
| **61–90** | Run the pilot, hold the first gate review and improve the process using what you learned |

Start small. One pilot with a clear decision teaches more than ten with no end date.

---

## Templates

### Idea brief

```text
Problem today:
Who has this problem:
Cases per month / minutes per case:
How AI could help:
Information needed:
Business sponsor:
Risk answers (information, authority, consequence, laws):
```

### Pilot plan

```text
Pilot lead and sponsor:
Track (standard / fast):
Scope and users:
Budget:
Start date and length:
Minimum number of cases:
Stop rules:

Measure          Baseline    Target    Floor
Quality:
Organic pull:
Unit economics:

Value method and hourly rate agreed with Finance by:
Approved by sponsor on:
```

### AI test record

```text
AI tool or model, and version:
Number of past cases tested:
Result for each quality measure:
How the cases were chosen and checked:
Common mistakes:
Most serious mistake:
What catches it:
```

### Gate review

```text
Quality:              Pass / Narrow miss / Fail    Evidence:
Organic pull:         Pass / Narrow miss / Fail    Evidence:
Unit economics:       Pass / Narrow miss / Fail    Evidence:
Runtime readiness:    Pass / Narrow miss / Fail    Evidence:
Risk:                 Pass / Fail                  Evidence:

Decision: Scale / Extend once / Kill and archive
Reason:
If extending, the fix and its owner:
Enablement lead:
Sponsor:
Risk reviewer (if required):
```

### Enablement plan

```text
What people will do differently (before / after):
How they will learn it:
Where they will get help:
Local champion for each team:
Usage target:
What happens if usage drops:
Enablement owner:
```

### Lessons record

```text
What we tried:
Why it stopped:
What we learned:
What can be reused:
What would justify trying again:
```
