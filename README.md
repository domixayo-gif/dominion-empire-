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

Open `index.html` in a modern browser. No build step is required.

## Important current limitation

This is the first frontend implementation. Submissions and reflections are stored in the current browser using localStorage. They are not uploaded to a server, synced across devices, or securely accessible to another person. The Auntie's review page is explicitly a preview, not a secure reviewer portal.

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
