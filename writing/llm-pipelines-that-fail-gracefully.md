# Designing LLM pipelines that fail gracefully

Every production pipeline I have built around an LLM ([RedProwler](https://github.com/thetomtoro/RedProwler), [DeskPilot](https://github.com/thetomtoro/DeskPilot), [reddit-leads-mcp](https://github.com/thetomtoro/reddit-leads-mcp)) converged on the same small set of defenses. None of them are exotic. All of them exist because a model call is a network call to a nondeterministic service, and both halves of that description will eventually hurt you.

## The failure modes

Treating the model as a JSON API, you will see, in rough order of frequency:

1. **Valid response, wrapped.** The JSON you asked for, inside a code fence or after "Sure! Here is the score:".
2. **Valid JSON, invalid values.** A score of 1.7 on a 0-to-1 scale, a field renamed, a number as a string.
3. **Transient API failure.** 429s and 5xxs, usually in bursts, usually during your scheduled run.
4. **Hard failure.** Key revoked, model deprecated, provider incident.

A pipeline that crashes on any of these is a pipeline where one flaky response poisons a batch of hundreds. That is the actual stake: not the single bad call, but everything queued behind it.

## The defenses

**Extract, don't parse.** Never `JSON.parse` the raw response. Match the first object literal out of the text, then parse that. This turns failure mode 1 from an exception into a non-event. It feels inelegant. It is also the difference between a pipeline that runs unattended and one that pages you.

**Clamp at the boundary.** Every numeric field gets clamped into its legal range the moment it enters the system, with a defined fallback for non-numeric garbage. Downstream code then gets to assume invariants ("score is always 0 to 1") that the model never actually promised. Invariants you enforce at one boundary are invariants you do not re-check in twenty places.

**Retry with backoff, but only the retryable.** 429s and 5xxs get exponential backoff with a small attempt cap. 4xxs do not, because retrying a bad request is just paying to fail slower.

**Always have a deterministic floor.** This is the one that changes the architecture rather than the call site. In RedProwler, if Claude scoring fails after retries, the post keeps its lexical pre-score. In DeskPilot, if the groundedness check cannot run, the answer escalates to a human queue instead of shipping unlabeled. The system's answer to "the model is down" is a worse answer, never no answer, and never a crash. Deciding what the floor is forces the most useful design question in the whole exercise: what is the dumbest version of this judgment that is still acceptable?

**Score the scorer.** DeskPilot's eval framework (now extracted as [llm-evalgate](https://github.com/thetomtoro/llm-evalgate)) exists because the scariest failure mode is not in the list above: the model answers confidently, in perfect JSON, and is wrong. No amount of parsing discipline catches that. Only a golden dataset with calibration and hallucination metrics does, which is why confidence calibration, whether the system's self-reported confidence tracks its actual accuracy, is the metric I would keep if I could keep only one.

## The shape of it

Validation and clamping at the boundary, retries for the transient, a deterministic fallback for everything else, and an eval suite that watches the cases where the model is wrong with a straight face. It fits in a couple hundred lines and it is most of the distance between an LLM demo and an LLM system.
