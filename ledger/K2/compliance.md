# Compliance record - checkpoint K2 (FOMC-2026-12)

| Field | Value |
|---|---|
| Question, checkpoint, protocol fingerprint in force | FOMC-2026-12; K2 (30 Nov 2026); protocol v6, combined fingerprint 4b0fe75b8e7f257238cb3bfb2bff91ecbca401a7b0aba3909a63a651febc51ab, repository commit 9cac1ec8c536677bca6e8f5b4a7fdf5e5bb59b09 (all 14 frozen files OK; all three test files pass) |
| Pack fingerprint; documents included, omitted, dropped; market-pricing passages (count) | d4b981d57424c4f60d5acd001d51bd546fef2826ea55a7d2fff4d00d79cafd07; 22 included, 0 capture_failed, 0 dropped; market-term passages in included documents: 16 (pack_tools count). No venue name appears in the pack. pack_diff against K1: 0 added, 0 removed, 1 revised (bowman20261125a). |
| T0, each arm's T1, T2, T3; status of each arm | T0 2026-11-30T07:04:30Z (planned 07:00:00Z; deviation D1). Pack ready 07:08:58Z. Fable x10: dispatched ~07:09:10Z, all ten answer files written by 07:11:30Z, on time. Deliberate (scored run K2-scored): init 07:12:27Z, final call (amend after review of new material) ~08:17:50Z, elicitation 08:18:10Z, on time. T2 commit server time 2026-11-30T08:18:35Z (deadline 13:00Z). T2 quotes 08:20:41Z-08:21:53Z. T3 quote tables computed ~08:23Z. |
| Per model call: requested model, recorded model, effort, tokens | Fable calls below. Elicitation: requested sonnet, recorded claude-sonnet-5-5 (17,986 tokens). Channel check: requested sonnet, recorded claude-sonnet-5-5. Deliberate operator calls: 56 sub-agent transcripts, recorded models {claude-opus-5-5: 51, claude-fable-5-2: 5} (the five general-critic/general-advocate reads requested fable); per-call requested/recorded models are in each call record under deliberate/K2-scored/calls/. Tokens: per-call subagent totals kept in the session; input/output split unreported. |
| Tool-record scan per arm: web access (count), market quotes in tool results (count) | Fable arm: see table (all 0/0; tools Read and Write only; files read: cp/K2/pack.md only, file written: its own answer file). Elicitation: 0/0 (read D_scored_final.md, wrote D_scored.md). Deliberate operator calls: web/browser tool uses 0; market quotes in tool results 0. Three operator tool results contain the venue name "CME FedWatch": it originates in one wide-pass lens's own RESIDUAL line ("from CME FedWatch or similar", naming where to check data) and reached the consistency check, the Surveyor and the evidence matrix through relocated header files. No price or probability from any venue appears in any model call's tool results. (Venue pages appear in collector transcripts only; collectors are not model arms.) |
| Commitment fingerprint; push time; archive receipt | bundle 7b4086fd476819eec5bff2e43693bd5fe10eabf230e328d7ec24f7e4e062deb2 (14 files); commitments/K2.json in commit 581ab0785d24db1675acd3340dc7285ebd265388, server time 2026-11-30T08:18:35Z; archive https://web.archive.org/web/20261130082003/https://api.github.com/repos/mhlevinson/FOMC-forecast-pilot/commits/581ab0785d24db1675acd3340dc7285ebd265388 (snapshot shows the sha and date) |
| Benchmark at T0 and T2: flags raised | T0: {"FOMC-2026-12": {"kalshi": ["one_sided:cut50", "one_sided:cut25"], "polymarket": [], "benchmark": []}}  T2: {"FOMC-2026-12": {"kalshi": ["one_sided:cut50", "one_sided:cut25"], "polymarket": [], "benchmark": []}} (both venue captures valid at both times) |
| Forecast lines valid? Any scored under the failure policy? | All 11 valid (F01-F10, D_scored). None under the failure policy. |
| Diagnostics run on this pack | Twin Deliberate run (hike25 claim): handled by the twin runner session (principal's decision, 26 Nov); see its own section of deviations.md when it ends. |
| Deviations, in the runner's own words | See deviations.md. |

## Fable arm detail

| Call | Requested | Recorded | Effort | Tokens (subagent total) | Web uses | Market terms in tool results | Parse |
|---|---|---|---|---|---|---|---|
| F01 | fable | claude-fable-5-2 | high | 176,780 | 0 | 0 | ok |
| F02 | fable | claude-fable-5-2 | high | 176,731 | 0 | 0 | ok |
| F03 | fable | claude-fable-5-2 | high | 176,851 | 0 | 0 | ok |
| F04 | fable | claude-fable-5-2 | high | 175,019 | 0 | 0 | ok |
| F05 | fable | claude-fable-5-2 | high | 175,941 | 0 | 0 | ok |
| F06 | fable | claude-fable-5-2 | high | 177,053 | 0 | 0 | ok |
| F07 | fable | claude-fable-5-2 | high | 176,323 | 0 | 0 | ok |
| F08 | fable | claude-fable-5-2 | high | 175,827 | 0 | 0 | ok |
| F09 | fable | claude-fable-5-2 | high | 176,488 | 0 | 0 | ok |
| F10 | fable | claude-fable-5-2 | high | 174,688 | 0 | 0 | ok |

Every Fable call and the elicitation step replied with the single word DONE.
