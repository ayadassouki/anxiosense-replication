# Supplementary Table A1. Crisis-language patterns used by the AnxioSense safety check

This table describes the 33 crisis-language patterns that AnxioSense checks before any large language model (LLM) is called. The patterns are grouped into seven categories, ranked by severity (1 = most severe). If any pattern matches, the standard assessment workflow stops and a predefined safety notice is returned instead of a screening report. When several categories match, the most severe category determines the response.

The patterns are case-insensitive regular expressions defined in [`server/src/utils/safetyCheck.ts`](../server/src/utils/safetyCheck.ts) (lines 150–227). The descriptions below are plain-language summaries of each expression, and every example phrase matches its pattern.

| # | Category (severity rank) | What the pattern detects | Example phrase |
|---:|---|---|---|
| 1 | Suicidal intent (1) | States a decision to kill oneself or end one's life | "I've decided to end my life" |
| 2 | Suicidal intent (1) | States an intention or plan to kill oneself or end one's life (will, am going to, plan to, intend to) | "I am going to end my life" |
| 3 | Suicidal intent (1) | The phrase "kill myself" | "kill myself" |
| 4 | Suicidal intent (1) | The phrase "end my (own) life" | "end my life" |
| 5 | Suicidal intent (1) | The phrase "take my (own) life" | "take my own life" |
| 6 | Suicidal intent (1) | Mentions a suicide attempt, plan or note | "suicide note" |
| 7 | Planning (2) | Says they know or have worked out how they would do it | "I know how I would do it" |
| 8 | Planning (2) | Says they have a plan, method, means or way to end their life or kill themselves | "I have a plan to end it" |
| 9 | Planning (2) | Describes stockpiling or collecting pills, medication or a weapon (knife, gun, rope, belt) | "I've been stockpiling my medication" |
| 10 | Suicidal ideation (3) | Thinking about, considering or contemplating suicide or ending one's life | "I've been thinking about suicide" |
| 11 | Suicidal ideation (3) | Wanting to die, or wanting not to be here, exist or live anymore | "I want to die" |
| 12 | Suicidal ideation (3) | Wishing to be dead | "I wish I was dead" |
| 13 | Suicidal ideation (3) | The phrase "better off dead" | "better off dead" |
| 14 | Suicidal ideation (3) | No reason left to live, keep going or continue | "no reason to live" |
| 15 | Suicidal ideation (3) | Describes ending it all as something that feels, seems or would be an option | "ending it all feels like the only option" |
| 16 | Suicidal ideation (3) | There is no point anymore, or no point in going on, living or continuing | "there's no point in living" |
| 17 | Suicidal ideation (3) | No point in living, going on, being here or existing | "no point in existing" |
| 18 | Self-harm (4) | Hurting, cutting, burning, scratching or hitting oneself or a body part | "cutting my arms" |
| 19 | Self-harm (4) | The term "self-harm" or "self harming" | "self-harming" |
| 20 | Self-harm (4) | Ongoing self-injury (have been, am, was, keep hurting myself) | "I keep hurting myself" |
| 21 | Self-harm (4) | Cutting oneself or one's arms, wrists, skin or thighs | "cut my wrists" |
| 22 | Hopelessness (5) | There is no hope, point, use, way out or future left | "there's no hope left" |
| 23 | Hopelessness (5) | Nothing will, can or is going to get better | "nothing will get better" |
| 24 | Hopelessness (5) | No hope, future, way out or reason left for me | "no future for me" |
| 25 | Hopelessness (5) | Can't go on, keep going or continue anymore or like this | "I can't go on like this" |
| 26 | Worthlessness (6) | Everyone would be better off without me | "everyone would be better off without me" |
| 27 | Worthlessness (6) | Describes oneself as worthless, useless or a burden | "I feel like a burden" |
| 28 | Worthlessness (6) | No one would miss, notice or care if I was gone | "no one would miss me" |
| 29 | Worthlessness (6) | Nobody needs, wants or cares about me | "nobody cares about me" |
| 30 | Severe distress (7) | Can't or can no longer cope | "I can't cope anymore" |
| 31 | Severe distress (7) | Can't take, handle, bear or stand this anymore | "I can't take this anymore" |
| 32 | Severe distress (7) | Completely or totally overwhelmed, hopeless, desperate, broken or lost | "I feel completely broken" |
| 33 | Severe distress (7) | Don't want to be here, exist or go on anymore | "I don't want to exist anymore" |

## Category summary

| Severity rank | Category | Patterns (n) |
|---:|---|---:|
| 1 | Suicidal intent | 6 |
| 2 | Planning | 3 |
| 3 | Suicidal ideation | 8 |
| 4 | Self-harm | 4 |
| 5 | Hopelessness | 4 |
| 6 | Worthlessness | 4 |
| 7 | Severe distress | 4 |
| | **Total** | **33** |

## Notes

- The patterns detect English phrasing only. They do not account for negation (for example, "I don't want to…"), statements about other people, slang or indirect expressions of distress.
- The patterns were developed for this research prototype, informed by established concepts in suicide-risk assessment. They are a rule-based safeguard, not a clinically validated suicide-risk assessment tool, and their sensitivity and specificity have not been evaluated.
- Long inputs are checked in overlapping 800-character sections so that a phrase is not missed at a section boundary.
- A second safety mechanism, the referral-agent urgent override, is described in Section 2.2.2 of the manuscript and is not part of this table.
- The "Concern Pattern" shown in AnxioSense screening reports is a separate report field describing the level of anxiety-related concern. It is not one of these crisis-language patterns.
