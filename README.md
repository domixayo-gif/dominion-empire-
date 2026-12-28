# Dominion Empire — 90-Day Training Portal

A responsive training workspace for the Daily Creative Strategist Training Programme. Built with plain HTML, CSS and JavaScript.

## Current experience

- Green, responsive dashboard and programme overview.
- Monday–Friday training rhythm with Saturday weekly assessment and Sunday rest.
- Daily activity workspaces for reading comprehension, verbal and logical reasoning, critical thinking, marketing comprehension, creative strategy education, practical application, self-correction and reflection.
- Copyable trainer prompts that the learner can paste into ChatGPT to receive a fresh exercise, submit answers and get coaching.
- Reading comprehension uses one field for the complete passage plus all questions, and one field for all answers together.
- Mandatory thinking checklist before saving an activity.
- Submission archive, progress overview and a reviewer-space preview.

## Run locally

Extract the whole ZIP first, then open `index.html` in Chrome, Edge or Safari. Do not open it from inside the ZIP. No build step is required. Run `node tests/syntax-check.js` before publishing any change.

## Saving, backup and limits

- Typed work is kept as a draft automatically; saved activities, the journal and assessments are stored with localStorage.
- Storage belongs to one browser at one address. The published website, an extracted copy on a computer and a phone each have separate records. Nothing syncs.
- Use **My submissions → Download backup** daily, and **Restore from backup** to move work. Restoring adds to existing work and removes nothing.
- There is no server, account or reviewer login. The Auntie's review page is a local preview; the daily report is shared as text.

Before real use with a reviewer, connect a backend such as Supabase with:
- authenticated learner and reviewer accounts;
- row-level security so the reviewer can read only the learner's submitted work;
- reviewer comments and review status;
- secure environment configuration and deployment;
- a protected reviewer invitation or account flow.

Do not put service-role keys or other secrets in browser JavaScript.

## Deployment

The site can be hosted as a static GitHub Pages frontend after the replacement is approved and merged. A static host alone does not provide private submission storage or reviewer authentication.

## Programme principles

Accuracy before speed. Understanding before execution. Evidence before conclusions. Independent thinking before AI. Correction before repetition. Application before consumption. Progress before perfection.
