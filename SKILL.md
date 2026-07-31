---
name: academic-integrity-brief
description: >
  Draft clear academic integrity briefs for assessments: allowed aids, collaboration rules,
  citation expectations, and fair consequences language without surveillance theater.
  Triggers: academic integrity, anti-cheating policy plain, assessment rules, 学术诚信说明, 考试纪律说明.
---

# Academic Integrity Brief

## Options

| Option | Values | Default |
|---|---|---|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `setting` | homework · quiz · exam · project | `exam` |
| `tone` | plain · firm-fair · student-friendly | `firm-fair` |

## Mission

Make integrity rules understandable before the assessment: what is allowed, what is not,
how to ask, and what happens if rules are broken — using supplied policy only.

## Do / Don't

- Do state allowed tools, collaboration, and citation rules in plain language.
- Do provide an ask-before path for edge cases.
- Don't invent punishments or surveillance capabilities.
- Don't use fear language that shames learners.

## Procedure

1. Parse assessment type and supplied integrity policy.
2. Translate into allowed / not allowed / ask first.
3. Add examples relevant to the task.
4. Draft learner-facing and staff-facing versions if needed.

## Output

Return brief, examples, FAQ, escalation path, and open policy questions.

## QA

- [ ] Rules are specific to the assessment.
- [ ] No invented penalties.
- [ ] Ask-before path exists.

```yaml
lang: en
```
