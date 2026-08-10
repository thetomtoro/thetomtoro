# Cutting LLM costs roughly in half with a lexical pre-filter

Context: [RedProwler](https://github.com/thetomtoro/RedProwler) scans subreddits on a schedule and scores every new post as a potential sales lead. The naive version sent every post to Claude. This is about why that was wrong and what replaced it.

## The problem

A scheduled scan across a handful of subreddits pulls in hundreds of posts per run, and most of them are obviously irrelevant: memes, weekly threads, someone's launch announcement. Sending all of them to an LLM has two costs. The visible one is money, since every irrelevant post burns tokens. The invisible one is latency: scans that should take seconds take minutes, which caps how many products and subreddits one account can monitor.

The important observation is that the posts an LLM call would reject with near-certainty are exactly the posts a much dumber check can also reject with near-certainty. You do not need semantic understanding to know that a post containing none of the product's keywords is not a lead.

## The design

Scoring became two phases:

**Phase 1: lexical pre-score, 0 to 0.5.** Every post gets scored against the product's keyword profile. Keyword coverage contributes up to half the score. The other half comes from buying-intent phrasing: "looking for", "any recommendations", "alternative to", "willing to pay". These patterns are crude, but they are crude in the right direction, because a post with the right keywords AND intent phrasing is far more likely to survive semantic scoring than one with keywords alone. The ceiling of 0.5 is deliberate: a lexical match can never outrank a semantic judgment.

**Phase 2: Claude scoring, 0 to 1, only above a threshold.** Posts whose pre-score clears the escalation threshold go to Claude with the product description for a real relevance judgment. Everything below the threshold keeps its pre-score and stays out of the API bill.

The threshold is a tuning knob with an intuitive meaning: it is the price of a false negative. Set it low and you pay for more model calls but almost never miss a lead the lexical pass underrated. Set it high and you save money but trust the lexical layer more. RedProwler runs it low, around 0.2, because a missed lead costs a user more than a wasted API call costs me.

## What it saved

API spend dropped roughly in half at the same recall. I verified recall the unglamorous way: for the first weeks I reviewed the discard pile, the posts the pre-filter rejected, looking for anything a human would have flagged. The misses were posts that did not mention any product keyword because the author described their problem in entirely different vocabulary. That failure mode is real, but it is also a keyword-profile problem, not a filter problem, and fixing the keyword list fixes it for both phases at once.

## What I would tell someone building this

- Put the cheap check in front of the expensive check, but only if the cheap check's false negatives are recoverable. Mine are: keyword profiles are editable, and a rejected post costs one missed lead, not corrupted data.
- Cap the cheap score below the expensive score's range. The pipeline stays honest about which judgments are shallow.
- Keep the discard pile inspectable. The pre-filter earns trust by being audited, not by being clever.
- The same shape now lives in [reddit-leads-mcp](https://github.com/thetomtoro/reddit-leads-mcp), where the filter matters even more because an MCP tool call is interactive and the user is waiting.
