# Example 1: a landing-page hero (write, marketing layer)

The product and every detail below are invented for this example.

## The brief

> Rewrite our hero. Tally turns a timesheet CSV into one invoice per client and emails reminders when an invoice is 7 and 14 days overdue. Current copy:

```
# Unlock the Power of Seamless Invoicing

Say goodbye to manual spreadsheets. Our innovative, AI-powered platform
empowers small businesses to streamline their invoicing — fast, secure,
and effortless. Join thousands of happy customers today!

[Get Started]
```

## What Msasa returned

**Diagnosis:** A, slop. Every line could sit on any invoicing product's page. The brief has one real mechanism (CSV in, invoices out, reminders at 7 and 14 days), so the hero is built from that.

```
# Your invoices go out the day the timesheet closes

Upload the timesheet CSV. Tally drafts one invoice per client and emails
late payers at 7 and 14 days overdue.

[NEED: proof, such as median days to payment before and after Tally]

[Draft my first invoice]
[NEED: objection handler under the button, such as the free-tier limit]
```

**What changed**

- The headline says what happens and when. "Unlock the power of" and "seamless" are on the banned list, and the old line failed the swap test.
- The subtitle is the mechanism from the brief, in two sentences, with nothing added.
- "Join thousands of happy customers" is cut. The brief gives no customer count. It can come back with a number from your billing system.
- The button names the result ("Draft my first invoice") instead of "Get Started".
- The proof line and the objection handler are flagged, not filled. Msasa doesn't invent a stat to make a hero look finished.
