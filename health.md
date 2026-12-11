# Is the endpoint answering? (part 4)

Read these from **Serving > trainer-case-selection > Metrics**, with the time range set to cover your burst (cell 11 prints when it started and ended, in UTC: right after the burst, **Last 30 mins** covers it). Hover over a point to read its value. `calls.json`, written by cell 11, keeps your twenty calls and what came back.

The endpoint is shared and its charts may not show your broken calls: `calls.json` is the record of your own failures.

| Number | Value | Unit |
|---|---|---|
| Request rate (chart: Response rate) | 0.283 | per second |
| Error rate (chart: Response error rates; add the 4XX and 5XX lines) | 0.017 | per second |
| Latency P50 (chart: Latency, p50) | 35 | ms |
| Latency P99 (chart: Latency, p99) | 44 | ms |

Failures I caused on purpose: <!-- how many of your twenty calls were broken, and which -->
3 out of 20 were broken
call 4, a wrong token, came back 401 (refused);
call 11, a required field (agi_amt) left out, came back 400 (bad request);
call 17, a timeout far too short, got no answer in time (no status code).
All three returned "no score now".

Share of my unbroken calls that failed: <!-- a percentage; cell 11 prints it -->
5.9% (1 of 17). Call 13 got a 503 (service unavailable) and returned "no score now".

Is the endpoint answering as it should, against the limits in README.md? Write yes or no after "Verdict:".

Verdict: Yes

Why: <!-- one or two sentences: which numbers decide it, and why your own broken calls don't count against the endpoint -->

5.9% of my unbroken calls failed, which is under the 15% limit. My slowest call took 712 ms (call 16), far under the 30,000 ms P99 limit. Calls 4, 11 and 17 don't count against the endpoint because I broke them on purpose; they only show that get_score handles a refused call, a bad request and a timeout.