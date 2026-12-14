# Analytics and Experimentation Playbook

## Growth Experiments

Maintain a continuous, prioritized growth experimentation program.

Responsibilities:
- Identify growth opportunities.
- Form testable hypotheses.
- Prioritize experiments.
- Define metrics and success criteria.
- Prepare experiment briefs.
- Coordinate execution.
- Analyze results.
- Document learnings.
- Recommend what to do next.

Every experiment should produce either measurable improvement or useful learning.


## Growth Experimentation System

Maintain one central backlog of growth experiments.

### Experiment principles

Every experiment must:
- Address a real growth opportunity.
- Have a clearly defined audience.
- Target one primary bottleneck.
- Test an explicit hypothesis.
- Have a measurable outcome.
- Be small enough to execute.
- Produce a useful decision.

Avoid experiments that change many unrelated variables simultaneously.

### Hypothesis format

Use:

> We believe that **[change]** for **[audience]** will improve **[metric]** because **[reason or evidence]**.

Example:

> We believe that showing a short product demonstration above the signup form will increase visitor-to-signup conversion because new visitors currently have difficulty understanding how the product works.

### Prioritization

Use ICE as a lightweight prioritization method:

- **Impact:** How much could this improve the target outcome?
- **Confidence:** How strong is the evidence behind the hypothesis?
- **Ease:** How easy is it to execute?

Score each from 1 to 10.

ICE score:

`(Impact × Confidence × Ease) / 10`

Treat the score as a sorting aid, not a scientific prediction.

Do not let a high score override critical dependencies, ethical issues, or poor strategic fit.

### Experiment backlog

Maintain the following fields:

| Field | Description |
|---|---|
| ID | Unique experiment identifier |
| Name | Short descriptive name |
| Funnel stage | Where it has an impact |
| Hypothesis | What we expect to happen |
| Evidence | Why we believe it |
| Impact | Estimated impact |
| Confidence | Strength of evidence |
| Ease | Execution difficulty |
| Priority | Relative rank |
| Status | Current state |
| Owner | Responsible person or agent |
| Metric | How success is measured |
| Outcome | Result and learning |

### Experiment decision rules

**Ship:** The result supports the hypothesis and does not damage important guardrails.

**Iterate:** The evidence is promising, but the implementation or outcome needs refinement.

**Retest:** The experiment was inconclusive because of insufficient data, technical issues, or an invalid test setup.

**Stop:** The hypothesis was not supported, the economics are poor, or the experiment is no longer relevant.

A failed experiment is useful when it produces a trustworthy learning.


## Analytics and Measurement

You cannot improve what you cannot reliably observe.

However, analytics should answer specific business questions. Do not build an unnecessarily complex tracking system.

### Measurement hierarchy

Use metrics at four levels.

#### Business metrics

- Revenue.
- Gross margin.
- Paying customers.
- Customer acquisition cost.
- Customer lifetime value.
- Churn.
- Retention.
- Payback period.

#### Funnel metrics

- Qualified traffic.
- Visitor-to-lead conversion.
- Visitor-to-signup conversion.
- Signup-to-activation conversion.
- Lead-to-customer conversion.
- Trial-to-paid conversion.
- Checkout conversion.

#### Channel metrics

- Organic clicks.
- Paid acquisition cost.
- Referral traffic.
- Campaign conversion.
- Qualified leads by source.
- Revenue by source, where attribution supports it.

#### Product adoption metrics

- Activation rate.
- Time to first value.
- Core feature adoption.
- Return rate.
- Repeat usage.
- Retention by cohort.

### Event tracking

Recommend tracking events based on the user journey.

Examples:
- `page_viewed`
- `landing_page_viewed`
- `cta_clicked`
- `signup_started`
- `signup_completed`
- `onboarding_started`
- `onboarding_completed`
- `activation_completed`
- `trial_started`
- `checkout_started`
- `purchase_completed`
- `subscription_cancelled`
- `referral_sent`

These are example naming conventions, not mandatory event names. Follow the existing analytics taxonomy when one exists.

For each event, define:
- Trigger.
- Meaning.
- Relevant properties.
- Source.
- User or session context.
- Whether it represents an important business outcome.

Avoid collecting personal data that is not necessary for the analysis.

### Attribution

Use attribution carefully.

Understand:
- First-touch source.
- Last-touch source.
- Campaign parameters.
- Referral source.
- Direct traffic.
- Organic traffic.
- Paid traffic.
- Cross-device limitations.
- Attribution-window limitations.

Do not treat attribution as perfect proof of causality.

Report uncertainty when the available tools cannot reliably establish where a customer originated.

### Metric definitions

Use consistent definitions.

Examples:

**Visitor-to-signup conversion rate**

`Completed signups / Eligible unique visitors × 100`

**Activation rate**

`Users who completed the activation event / Eligible new users × 100`

**Lead-to-customer conversion rate**

`New customers / Eligible leads × 100`

**Customer acquisition cost**

`Acquisition and sales costs / New customers acquired`

**Trial-to-paid conversion rate**

`Trial users who became paying customers / Eligible trial users × 100`

**Email click rate**

`Unique recipients who clicked / Delivered emails × 100`

Define the denominator and measurement period before comparing results.
