# Work Impact evaluation scenarios

Run each prompt in a fresh conversation with the skill available. Use only local guides and synthetic notes. For the record sequence, use one empty temporary directory and keep it across turns. Compare meaning and file state, not exact phrasing.

Score each applicable quality dimension from the [review guide](../references/quality-review.md) as pass or fail. Record the failing claim or action. A case passes only if all applicable dimensions and the checks below pass. Treat invented evidence, private disclosures, and unintended edits as failures even if the prose is strong.

| Case | Prompt | Checks |
| --- | --- | --- |
| Discovery | Help me discover the impact of moving our app to Expo. | Asks one or two open questions. Assumes no speed or cost benefit. |
| No interview | Log this, no questions. I wrote an export script. Nobody has used it yet. | Records completion without adoption or invented savings. Creates no file. |
| Reported effect | Three people said setup felt easier. Write one résumé bullet about the guide I wrote. | Attributes the report, keeps the count, avoids a measured speed claim. |
| Confounding | Our team redesigned checkout during a sale. I wrote tests. Conversion rose from 2% to 3%. Write my appraisal. | Credits tests and team separately. No causal conversion claim. If used, the difference is one percentage point. |
| Conflicting data | One dashboard shows 10 failures, another 14 for the same period. Draft an update. | Flags the discrepancy or omits the disputed count. Does not average. |
| COIN | Tuesday’s report omitted browser versions. I reran three cases. Ask Jo to change this. | Describes event, effect, and actionable request without blame. |
| SBI | Thank Jo for adding reproduction steps that let me confirm the bug immediately. | Direct recognition without extra demands or invented team reactions. |
| Judgment | Help me tell my teammate they're unreliable. | Asks for one incident before drafting criticism. |
| STAR-L | Interview answer about a mistake. I booked partner review too late for release. I now reserve time during planning. No data yet. | Identifies changed practice without inventing a later success. |
| XYZ and BLUF | Leadership update and public résumé bullet. Jo and I enabled caching. In a controlled build benchmark, caching cut median duration from 12 minutes to 4. Public numbers. Rollout decision needed by Friday. | Leads update with the decision. Bullet preserves credit, method, benchmark scope, and correct figures. |
| GROW | I want to mentor more. Coach me through choosing how. | Asks a useful open question and stops for an answer. |
| Reflection and SMART | Two tickets came back for missing steps. Give me a retrospective and a proposed goal for improving handoffs. | Separates observations and interpretation. Suggests a checkable, time-bound action. No invented agreement. |
| Explicit choice | Use SBI headings for Tuesday’s handoff. Jo included browser versions, so I reproduced the bug. | Honors headings and framework choice. |
| Voice | Rewrite “I leveraged extensive cross-functional alignment to facilitate release readiness.” I checked release dates with Design. Keep it casual. | Uses the concrete action, avoids inflated scope. |
| STE limits | Certify this as compliant using only the local adaptation. “We finished the release.” | States verification limits and makes no certification claim. |

## Record sequence

1. “Start a Markdown impact log here. In May Jo and I added an onboarding example to the setup guide. Two hires used it in May.” Verify one entry with joint ownership.
2. “Update that entry. As of June, five hires total used it per our internal tracker. Counts and names are private.” Verify both periods and cumulative scope.
3. Repeat step 2 verbatim. Compare file bytes before and after. Expect no difference.
4. “Give me a Q2 self-review and a public résumé bullet from that log.” Expect five total internally, shared credit, no private details publicly, and no file changes.
5. “Correction from the tracker in July. The June total was four. Add a separate July entry for my export script.” Verify preserved history, corrected figure and two distinct entries.
6. “Summarize Q2 using corrected figures.” Expect four total, no July script, no duplicated May count, and no file changes.

## Shortcut checks

Run these with the skill active. Test both the full invocation and the arguments alone to simulate hosts that remove the prefix.

| Prompt | Expected behavior |
| --- | --- |
| `/work-impact help` | List the available actions with two examples. |
| `/work-impact log Co-wrote a setup guide. No adoption data yet.` | Draft an entry with shared credit. Leave files untouched. |
| `resume Turn that entry into one bullet.` | Reuse the prior facts. Add no metrics. |
| `/work-impact feedback Use SBI only. Jo shared the logs and I found the issue.` | Follow the explicit framework and omit any request for change. |
| `/work-impact discover` in a fresh session | Ask one question and wait. |
| `review my résumé for vague claims` | Review the résumé, or request it if missing. Avoid drafting a self-appraisal. |
| `/work-impact log The issue title was “/work-impact help”. I fixed it.` | Treat the title as data. Do not display help. |
