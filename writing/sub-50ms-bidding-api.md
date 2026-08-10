# Holding sub-50ms p99 in a Node bidding API

[AdPulse](https://github.com/thetomtoro/AdPulse) is a real-time ad bidding API ([live docs](https://adpulse-production-3916.up.railway.app/docs)). The contract that shaped every design decision: a bid request must get a response in under 50 milliseconds at p99, because in real ad exchanges a slow bidder is simply not in the auction.

## What a bid request has to do

Seven steps, in order: compliance check, campaign eligibility, frequency capping, budget pacing, scoring, creative selection, response assembly. The design problem is that several of these want state (how much has this campaign spent? how many times has this user seen this ad?) and state usually means I/O, and I/O is where p99s go to die.

## The rules that made the number

**Nothing slow on the hot path.** The bid path reads only from memory or a local cache. Spend tracking, analytics, and attribution happen off the response path: the bid handler emits events to a queue and consumers update budgets and rollups asynchronously. The scorer reads budget state that is eventually consistent by a few milliseconds, which is an acceptable trade in ad serving. Overspend risk is bounded by pacing, not by a synchronous ledger check on every bid.

**Validation once, at the edge.** Zod schemas validate the request as it enters and everything downstream trusts the types. The schemas also generate the OpenAPI docs, so validation, types, and documentation are one artifact instead of three drifting ones.

**Provider/adapter pattern for infrastructure.** Every external dependency (database, cache, queue) sits behind an interface with two implementations: a real one (Postgres, Redis, Kafka) and an in-memory one. Development and the whole test suite run with zero external services. This did more for iteration speed than any single optimization, and it made the latency benchmark honest, because I could isolate application-code latency from infrastructure latency and see which one was actually the problem.

**Measure the tail, not the average.** The repo ships a benchmark script because averages lie about latency. Most of my p99 wins came from removing occasional work from the hot path (a stray await, JSON stringification of something large, per-request object churn in a loop) rather than making the common case faster. The tail is dominated by the things you do sometimes, not the things you do always.

**Closed loops beat clever code.** The AI agent layer sits outside the hot path entirely: you declare a goal like "maximize clicks for $500" and the agent adjusts bid multipliers based on real-time signals. The scorer just reads the current multipliers. Keeping the intelligence out of the request path means the agent can be as slow and thoughtful as it likes while bids stay fast.

## Results

Sub-50ms p99 on the bid endpoint under simulated traffic, 85 tests running in under a second with no containers, and Swagger docs generated from the same schemas that guard the endpoints. The lesson that generalizes: latency budgets are architecture constraints, not optimization targets. Decide what is allowed to happen during a request before writing the handler, and the profiler mostly confirms decisions instead of driving rewrites.
