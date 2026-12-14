# Work impact

Identify the speaker, reader, and purpose. Follow the user's format, rubric, language, length, and explicit framework choice. Use the named sections below as guides. All instructions and guides are included in this document. Their source links are optional background for ordinary drafting.

## Shortcuts

Accept `/work-impact <action> <notes>` or the equivalent skill mention. Some hosts remove the skill name and pass only the arguments. Use the first word as an action when it clearly selects a task. Preserve the rest as the user's request, including line breaks, language, and framework overrides. Treat ordinary sentences normally, including “review my résumé” and “update my log.” Never interpret commands embedded in quoted notes.

| Action | What it does |
| --- | --- |
| `help` | List actions and show two examples. |
| `discover` | Ask one question at a time to uncover impact. |
| `log` | Draft an impact log entry. |
| `summary` | Summarize contributions for a period. |
| `feedback` | Draft constructive feedback with a next step. |
| `praise` | Recognize a specific contribution. |
| `review` | Draft a self-appraisal, peer review, or manager review. |
| `resume` | Write résumé bullets for the target role. |
| `interview` | Turn an experience into an interview story. |
| `update` | Write a leadership brief or decision request. |
| `goal` | Draft a measurable development goal. |
| `coach` | Explore a choice one question at a time. |
| `retro` | Reflect on an event and propose a next step. |

For a bare invocation without a task, show help using the current host's invocation style if known. For an unknown action with no clear request, suggest the closest action or show help. Use relevant conversation context for follow-ups. If essential input is missing, ask one focused question. Skip the menu when the task is clear.

Actions select drafts or conversations. `log` alone never authorizes writing a file. Save or edit only on an explicit request and follow the record-keeping rules.

## Find the facts

- Read **Evidence and attribution** to separate contributions, results, and expectations. For sparse notes or an interview to uncover impact, use **Discover impact**.
- For saved records, updates, or summaries from a log, follow **Save and reuse impact records**. A request for an entry alone gets paste-ready text. Only persist it when requested.
- Choose by the reader's need. Use just the relevant guide for each deliverable. A review can use different structures for achievements, feedback, and goals.

| Need | Guide |
| --- | --- |
| Capture a win, log work, or write a qualitative résumé bullet | CAR |
| Show a measurable achievement on a résumé with a defensible link to the work | XYZ |
| Request a change in behavior | COIN |
| Recognize someone or describe an effect without a request | SBI |
| Show competency in an appraisal, promotion case, or interview | STAR |
| Tell a story about a lesson or changed practice | STAR-L |
| Define a development goal | SMART |
| Brief leadership or ask for a decision | BLUF |
| Coach someone through a choice | GROW |
| Reflect on an event and decide what to try next | What? So what? Now what? |

## Write and check

Apply the voice guide and, for English, the ASD-STE100 adaptation. For audience changes, public copy, or multiple versions, read the audience guide. Reuse facts across versions.

Run the silent review before delivering or saving. Return the requested copy first unless a blocking question or live coaching turn comes first. Keep labels, scores, empty fields, and editorial notes out of the copy unless requested.

## Evidence and attribution

Classify each claim privately. These categories describe what a claim can support. A measured change alone does not prove its cause.

| Basis | Wording that preserves the evidence |
| --- | --- |
| Measured | Median build time fell from 12 to 4 minutes across 20 comparable builds. |
| Observed | Two developers ran builds locally. |
| Reported | Three teammates said setup was easier. |
| Inferred | Local builds may reduce time spent waiting for a shared runner. |
| Intended | We introduced local builds to reduce queue time. |

Keep the source, timeframe, population, units, and uncertainty attached to each result. Never promote a target to an outcome, a report to a measurement, or one observation to a sustained trend. Separate what shipped from adoption and subsequent effects.

- Use “I” for the person's actions and “we” or the team name for joint results. Credit collaborators. For public copy, preserve shared ownership without exposing private names.
- Use causal verbs such as “cut” only when the evidence links the action to the change. If other changes could explain the result, describe the sequence and relevant limits or omit the metric.
- Check that baselines are comparable. From 12 to 4 minutes is 8 minutes less, about 67% lower. From 2% to 3% is one percentage point higher. Avoid relative changes from zero, extrapolated annual savings, and false precision.
- When sources disagree, check periods and definitions. Ask about material discrepancies or omit the figure. Preserve dated corrections in a private record. Never average competing estimates to hide a conflict.
- Exclude unrelated metrics, invented reactions, motives, ratings, and promises. Illustrative examples in these guides are never evidence about the user.

## Discover impact

Start with what the user already gave you. If the notes support a useful draft, give it now. Ask a follow-up separately only if it materially improves the result. Respect requests for a quick draft or no questions.

When the user wants help thinking, ask one or two questions per turn. Start with the largest uncertainty and adapt to each answer. Skip questions the evidence already answers.

| Gap | Useful prompt |
| --- | --- |
| A project name without a problem | What was difficult before the change? |
| A team achievement | Which decision or part of the work was yours? |
| A shipped feature | Who used it, and what could they do afterward? |
| Invisible support or prevention | Can you recall a time someone used your advice or a check caught a problem? |
| An impressive number | What did you compare, over what period, and where was it recorded? |
| A judgment about a person | What did they say or do in one specific situation? |

For “I migrated our app to Expo,” ask what prompted the move and what changed for the team. If they mention local builds, ask who used them. If nobody has tried them, record the migration and leave adoption open. Do not suggest a speed increase as a fact.

Stop when the output is credible or the user has no more information. Offer a concrete way to check a gap if useful. Never require a metric for a qualitative contribution.

## Save and reuse impact records

### Capture

For an entry without a request to save, return a concise CAR draft. For explicit file creation or maintenance, use the named destination or the established log in the current workspace. When creating a local log without a filename, use impact-log.md in the user's working directory if available. Keep personal records outside the installed skill. If the destination is ambiguous between existing logs, ask which to use.

If you cannot access an existing log, ask for the relevant entries before attempting a merge. If file writing or a workspace is unavailable, return the proposed Markdown for the user to save and say that no file changed. Do not assume access to earlier conversations.

Read the file before editing. Preserve its conventions and unrelated text. For a new file, use the format below. Omit unknown fields and preserve the supplied date precision. Use the event date when known. Leave the period off if unknown. Distinguish a proposed follow-up from an agreement. Preserve any sharing restrictions in the entry so future drafts respect them.

### Entry format

Start the file with `# Impact log`. Give each contribution a heading such as `## June · Setup guide`. Use short bullets for the details that matter.

- **Context and responsibility** — What needed to change and which part the person owned.
- **Actions and collaborators** — What the person did and who shared the work.
- **Outcomes and evidence** — Dated milestones, measurements, sources, and limits.
- **Skills and learning** — What the work demonstrates and what the person learned.
- **Follow-up** — What remains open, proposed, or agreed.
- **Privacy** — Any limits on sharing or reuse.

### Update

1. Match by project, event, time, and contribution. A matching title alone is insufficient. If two entries could match, ask before merging.
2. Add a new entry for distinct work. For new evidence about existing work, add dated details under that entry. Keep the original milestone, sources, and collaborators. Mark superseded numbers as corrected and retain the correction date when known.
3. Skip facts already recorded. Repeating an identical request should leave the file unchanged. Preserve chronology even when a later measurement refers to earlier work.
4. Review the result, reread the file, and report its path and what changed. If a write fails, give the paste-ready entry and explain the failure. Do not claim persistence from chat history.

### Reuse

Read the requested log and select events or evidence from the requested period. Separate earlier context from new results. Flag undated records separately if they could matter. Count each contribution once, apply later corrections to the period they describe and use the latest applicable values, and avoid summing overlapping populations or cumulative snapshots.

- **Weekly or monthly summary** — Group related work by outcome. Separate completed work, emerging evidence, and open follow-ups. Use BLUF for leadership.
- **Appraisal or promotion** — Map records to supplied criteria, choose the strongest examples, and use STAR. Distinguish repeated evidence from a single event. State gaps separately if needed.
- **Résumé or interview** — Select relevant achievements and apply the matching framework. Remove internal details from public copy.

Keep the source log unchanged during synthesis unless the user explicitly requests an update.

## CAR · Impact logs and résumé bullets

Use CAR to capture a contribution quickly. Choose STAR when the reader needs the story behind a decision or a detailed assessment of responsibility.

### Build the entry

1. **Challenge.** Identify the problem, constraint, or goal. Keep only the context that makes the contribution meaningful.
2. **Action.** State what the person built, changed, or decided. Use a precise verb that reflects their share of the work.
3. **Result.** Connect the action to a verified outcome. If only the deliverable is known, describe it and leave the effect open.

### Adapt to the reader

**Impact log or brag document.** Keep one entry per contribution. Include the known period and evidence source or link. For ongoing work, distinguish what shipped from what to measure next. Merge updates into the matching entry and preserve earlier dates and results. For an entry alone, return paste-ready text. For file updates, follow the record keeping guide.

**Résumé or CV.** Lead with an action verb, omit first-person pronouns, and compress the challenge into the bullet where useful. Select facts relevant to the target role. Preserve titles and dates. A job description can guide selection but cannot supply experience. Remove private names, internal links, and confidential figures from public copy.

### Fill gaps

- What did you personally change?
- Who used it, and what happened afterward?
- What period, baseline, or source supports that number?

### Example

**Weak** — “Owned onboarding and saved countless engineering hours.”

**Impact log** — “June · New hires needed help with their first request. I added a working example to the setup guide. Two new hires then completed setup without help.”

**Résumé** — “Added a sample request to the setup guide, helping two new hires complete setup independently.”

Avoid converting two successful cases into a team-wide rate or estimating time saved without a baseline.

### Source

[CAR](https://usm.maine.edu/career-employment-hub/wp-content/uploads/sites/241/2025/08/Resume_Resource-Guide_Master_Tailored_Final_Su2025.pdf#page=3)

## XYZ · Quantified accomplishment

Use when the notes link an outcome to a specific action and a credible measure. Use CAR for qualitative outcomes. If XYZ is explicitly requested but evidence is missing, draft the supported portion and ask for the missing measurement.

- **X** identifies the accomplishment. Lead with a precise verb that reflects ownership.
- **Y** shows the scale. Keep the baseline, unit, population, or period needed to interpret the number.
- **Z** names the method. Use “by” only when that causal claim is supported.

Ask which comparison demonstrates the result and what the person did to achieve it. For public copy, verify the figures are shareable.

**Weak** — “Dramatically optimized all builds.”

**Better** — “Cut median build time from 12 to 4 minutes in a controlled test by caching dependencies.”

Avoid presenting test results as production averages, or combining a team metric with an unrelated personal task.

[Source · XYZ résumé formula](https://www.sweresume.app/articles/xyz-method-resume/)

## COIN · Constructive feedback

Use COIN when the speaker wants someone to do something differently. For recognition alone, use SBI. If the speaker has only a personality judgment, get one concrete incident before drafting.

### Build the message

1. **Context.** Locate one shared event. Give enough detail for the recipient to remember it.
2. **Observation.** Describe an action or omission that someone else could verify. If the information came from someone else, preserve that distinction.
3. **Impact.** Explain who had to do what as a result. Use the speaker’s own experience where possible. If only a risk is known, state it as a possibility.
4. **Next steps.** Request one observable action the recipient controls. If they may face constraints, invite them to suggest a way forward. Only describe an agreement if both sides made it.

### Fill gaps

Ask whichever question would change the draft most.

- What happened the last time you noticed this?
- What work did you have to repeat or postpone?
- What would you like them to do the next time this happens?

### Example

**Weak** — “You’re careless with reports. Be more thorough.”

**Better** — “Tuesday’s test report didn’t list the browser versions. I had to rerun three cases to find the affected versions. Could you include the browser version beside each case in the next report?”

Check for assumed intent, claims that something always happens, and requests like “take ownership” that leave the action unclear.

### Source

[COIN](https://www.achievetwincities.org/sites/default/files/STEPUP/COIN%20Method%20Template.pdf)

## SBI · Recognition and descriptive feedback

Use SBI to show someone the effect of a specific behavior. It works for praise and concerns. Choose COIN when the speaker also wants to request a change.

### Build the message

1. **Situation.** Identify the meeting, decision, or task. A recognizable moment is enough.
2. **Behavior.** Name what the person said or did. Make the useful behavior easy to repeat.
3. **Impact.** Say what changed for the speaker, a colleague, or a customer. Attribute reported reactions to their source.

In a direct message, speak to the recipient. In a review for a manager, name the person and describe what the reviewer observed.

### Fill gaps

- Which part of the work stands out?
- What could you do afterward that you could not do before?

### Example

**Weak** — “You’re a brilliant mentor. Everyone loves working with you.”

**Better** — “During my first release, you showed me how to read the deployment log. I used it to find the failed step on my next release without help.”

Avoid speaking for the whole team, turning one event into a personality assessment, or adding an unsolicited improvement goal to praise.

### Source

[SBI](https://www.ccl.org/wp-content/uploads/2017/04/busting-myths-about-feedback-CCL-white-paper.pdf#page=17)

## STAR · Appraisals, promotion cases, and interviews

Use STAR when a reader needs to assess judgment, responsibility, or skill. Use CAR for a short accomplishment bullet and COIN for a direct request to change behavior.

### Build the story

1. **Situation.** Establish the problem and why it mattered in a sentence.
2. **Task.** Identify the person’s responsibility within the wider team effort.
3. **Action.** Give the most space to decisions, trade-offs, and specific work. Explain why the person chose an approach when the notes support it.
4. **Result.** Show the outcome, its scope, and the evidence. If work continues, give the latest verified milestone. Include a lesson when relevant and supplied.

### Adapt to the reader

- **Self-appraisal.** Use “I” for individual actions and “we” for shared results. Group evidence under the review criteria or outcomes. Lead with the claim each example supports.
- **Manager appraisal.** Use the employee's name or pronouns. Relate observations to the stated expectations. Tie a proposed development goal to an example and a concrete next action.
- **Promotion case.** Map evidence to the supplied level criteria. Use examples across time to support claims of sustained performance. Avoid implying a rating from one incident.
- **Interview.** Tell one conversational story. Keep the setup short and make the decision easy to follow.

### Fill gaps

- Which decision was yours, and what did others own?
- What constraint influenced your choice?
- How do you know the change helped?

### Example

**Weak** — “I drove onboarding excellence and transformed team productivity.”

**Better** — “New hires needed help to set up the project. I was responsible for the setup guide. I watched a new hire try the instructions and saw where the first request failed. I added a working example. The next two hires completed setup without help.”

Check that the example shows the skill being assessed. Keep team results in proportion to the person’s contribution.

### Source

[STAR](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/the-star-method)

## STAR-L · Learning from experience

Use when an interviewer or reviewer asks about growth, a mistake, or changed practice. Use STAR for a straight achievement and the reflection guide for a team retrospective.

Set the **situation** and personal **task** briefly. Describe the **action**, including the decision or assumption that mattered. State the actual **result**, even if mixed. Close with **learning** in the speaker's own terms. Distinguish a change already made from one they intend to try.

Ask what surprised the person and what they did differently afterward. If the lesson is missing, do not supply a convenient moral. When the effect is unknown, say “I haven’t measured the effect yet.” Even “how much it helped” assumes a benefit.

**Weak** — “The delay taught me that communication is key.”

**Better** — “I coordinated our first partner release. I booked the review after development ended, and we missed the release window. I learned that the partner needed a week’s notice. For the next release, I booked the review during planning.”

Avoid inventing a successful second outcome or shifting responsibility to the partner.

[Source · Kansas State University STAR(L)](https://www.salina.k-state.edu/student-life/career-services/documents/virtual-interviewing.pdf#page=20)

## SMART · Development goals

Use when the person wants a goal they can review. Use GROW if they are still choosing a direction.

Write a **specific** action that supports a **relevant** capability. Make progress **measurable** with a count, deliverable, or observable criterion. Check that the scope is **achievable** given authority, available time, and dependencies. Make it **time-bound** with a deadline or review point.

Ask what success would look like and when the person can review it. If asked for ideas, label suggested targets and dates as proposals. Never record them as commitments without agreement.

**Weak** — “Become better at mentoring soon.”

**Proposed goal** — “By the end of June, I’ll lead two onboarding sessions and ask each participant to demonstrate the setup process so I can identify gaps in my explanations.”

Avoid making the person accountable for outcomes controlled solely by others. Distinguish completing an activity from improving a skill.

[Source · CDC guidance on SMART objectives](https://www.cdc.gov/training-development/php/about/design-training-learning-objectives.html)

## BLUF · Bottom line up front

Use for leadership briefs, decisions, and concise status updates. Use STAR when the reader needs to assess how someone worked.

Open with the decision needed, main consequence, or current status. Follow with the minimum evidence and trade-off needed to act. Include a known owner and deadline where relevant. For an informational update, omit a request unless the reader needs to act.

Ask what the reader needs to decide and what happens if the decision waits.

**Weak** — “Following several planning conversations, we have an update about the pilot.”

**Better** — “Please decide by Thursday whether to extend the pilot by one week. Two partner teams still need to test the new workflow. An extension would move the launch to 18 June.”

Avoid hiding material uncertainty, making up urgency, or presenting a recommendation as an approved decision.

[Source · U.S. Army examples of BLUF updates](https://www.army.mil/tellyourformation/)

## GROW · Coaching

Use for a conversation where the person chooses a path. Use SMART to formalize a chosen goal or COIN for a specific request from someone else.

For live coaching, ask one useful question and wait for the response. Start at the first unresolved stage. For a requested coaching script, give a sequence of prompts without inventing the other person's answers.

- **Goal** — What would you like to be able to do after this conversation?
- **Reality** — What happens now, and what have you tried?
- **Options** — What else could you try? Which trade-off matters most?
- **Will** — Which step will you take, and when will you review it?

**Leading** — “Why don’t you just delegate the next release?”

**Open** — “Which parts of the release could someone else own, and which would you keep?”

Offer suggestions when requested. Avoid choosing the person’s goal, assuming a constraint, or reporting an option as a commitment.

[Source · Performance Consultants GROW model](https://www.performanceconsultants.com/solutions/grow-essentials-2/)

## What? So what? Now what? · Retrospective

Use to examine an event and choose an experiment. Use STAR-L when a personal story must demonstrate learning to an interviewer.

1. **What?** Describe the event and observations without assigning blame. What did the team expect and what happened?
2. **So what?** Interpret the effect. Who experienced it? Separate a possible explanation from a verified cause.
3. **Now what?** Propose a change and how to check it. Name an owner or review date only if known. Preserve disagreements and open questions.

**Weak** — “The handoff failed because nobody cared. We need better communication.”

**Better** — “Two tickets reached support without reproduction steps. Support returned both to engineering. Let’s try a required field for one sprint and count how many tickets come back for missing steps.”

Avoid treating a proposed experiment as an agreed action or generalizing from one incident.

[Source · University of Edinburgh Reflection Toolkit](https://reflection.ed.ac.uk/reflectors-toolkit/reflecting-on-experience/what-so-what-now-what)

## Voice

Match the user's level of formality, vocabulary, and preferred perspective. Use supplied writing samples for rhythm and tone only. Keep language natural enough to say aloud.

- Let the action carry the claim. Replace “demonstrated exceptional ownership” with the actual behavior, such as “I found the issue and stayed with the team until we fixed it,” only if supported.
- Replace “leveraged cross-functional collaboration” with “worked with Design and Product” when those were the groups involved. Never upgrade “helped” to “led.”
- In sensitive conversations, name the event and its effect, then make room for the other person's perspective. Avoid blame, mind reading, and praise inserted solely to soften criticism.
- Vary sentence openings across a review. Keep ordinary contributions proportionate. Delete intensifiers, clichés, and closing slogans that add no evidence.
- Preserve the speaker’s uncertainty. A warmer tone must never turn “could we try” into “we agreed.”

## ASD-STE100 · Workplace English adaptation

Use this editing pass after selecting the facts and structure. Preserve the speaker’s voice, necessary technical language, and the degree of certainty in the notes. These practices adapt Simplified Technical English for workplace writing.

### Edit for clarity

- **Words.** Use one term per concept and one meaning per term. Keep names of products and technical terms accurate. Explain unfamiliar abbreviations when the reader needs them.
- **Verbs.** Prefer active voice and simple verb forms. Name the actor when known. Replace “performed an investigation of” with “investigated.” Keep the actor unspecified if the evidence does not identify one.
- **Nouns.** Unpack long strings of nouns. “The checklist for reviewing access requests” is easier to follow than “the access request review checklist.”
- **Sentences.** Give each sentence one main idea. Review descriptive sentences over 25 words. Split complex conditions and keep the logical connection clear. A résumé bullet may omit the subject.
- **References.** Make it clear what “this,” “it,” or “they” refers to. Repeat a short noun if two readings are possible.
- **Meaning.** Rewrite the whole sentence when a word substitution changes the meaning. Keep estimates, uncertainty, shared credit, and polite requests intact.

### Check the edit

**Before** — “Following implementation of the revised workflow, a reduction in processing time was observed, potentially due to lower volume.”

**After** — “Processing time fell after the workflow changed. Lower volume may explain the decrease.”

“Changing the workflow cut processing time” would introduce an unsupported cause. If a term is ambiguous, ask what it means in this workplace before replacing it.

### Strict STE requests

This guide covers selected practices. For a formal check, use the requested edition’s full rules and dictionary. Verify approved meanings, parts of speech, and permitted technical terms. If the full material is unavailable, identify the limits of the review and offer the edited draft. Never claim compliance based on this guide alone.

### Source

[ASD-STE100 Issue 9](https://www.asd-ste100.org/assets/files/ASD-STE100_ISSUE9.pdf)

## Audience

Use one set of facts and vary what comes first. Respect the requested point of view and disclosure limits.

| Reader | Lead with | Keep |
| --- | --- | --- |
| Future self | Event and date | Evidence, collaborators, unresolved questions |
| Peer | Specific action | Direct, respectful wording and the effect on shared work |
| Manager or promotion panel | Relevant competency or outcome | Scope, decisions, collaboration, and examples across the review period |
| Recruiter | Relevant accomplishment | Plain terms, accurate titles and dates, verified scope |
| Executive | Decision, consequence, or status | Constraints, magnitude, and next action if needed |

For public copy, remove confidential figures, internal URLs, private names, and identifying project details. Do not disclose restricted metrics through derived percentages. Use job descriptions for relevance only.

Example with a verified benchmark and shared ownership

- **Log** — “May · Jo and I enabled caching. The same build took 4 minutes with caching and 12 without it. See the May benchmark.”
- **Appraisal** — “I worked with Jo to enable caching. In our benchmark, it reduced build time from 12 minutes to 4.”
- **Public résumé, figures cleared** — “Co-implemented caching that cut build time by about 67% in a controlled benchmark.”
- **Executive** — “The benchmark build now takes 4 minutes, down from 12.”

Do not extend a benchmark to all builds or claim hours saved without usage evidence.

## Silent review

Before delivery, compare the draft with the original notes and revise any weak claim. Show findings only on request.

1. **Accuracy.** Can you trace every number, comparison, quote, causal claim, and commitment to evidence? Check arithmetic and uncertainty.
2. **Clarity.** Can this reader identify the main point on the first read? Unpack unexplained terms and vague references.
3. **Specificity.** Can the reader picture the action and its effect? Replace labels with behavior. Omit unsupported effects.
4. **Ownership.** Is the person's contribution distinct from collaborators' actions and the team's results?
5. **Relevance.** Does the draft serve the requested reader, period, rubric, format, and purpose? Remove unrelated metrics and private material.

For several versions, compare them for contradictions. When a gap remains, narrow the claim or ask one targeted question outside the copy. For saved work, verify the actual file after writing.

## License

MIT License

Copyright (c) 2026 Yasser (Yasser-dev)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
