---
name: claim-triage
description: Analyzes news articles, social media posts and press statements in Arabic or English. Separates reported information from opinion, flags factual claims that need source checking, and ranks each claim by priority. Use when reviewing a post, article or report for accuracy or when preparing a fact-check. Also use when the user writes things like "check this post" (تحقق من هذا المنشور), "is this story true?" (هل هذا الخبر صحيح؟) or "claim triage" (فرز الادعاءات).
license: MIT. LICENSE has the complete terms.
metadata:
  author: Jalal Othman
  version: "1.0"
---

# Claim triage: reported information, opinion and unverified claims

This skill reads a piece of media content and sorts what it says into three groups:

1. **Reported information**: who said what, when and where. This is the attribution record: that a page posted a story, that an official gave a statement. None of it is independently verified at this stage.
2. **Opinions and analysis**: judgments, evaluations, predictions.
3. **Claims that need verification**: facts and figures the text presents that need proof from an outside source.

The skill does not decide whether a claim is true or false. Verification is a separate step that needs external sources. This skill's job is to sort the content and order what a checker should look at first.

## Input

Any of the following, in Arabic or English:

- The full text of a post, article or statement (pasted or attached).
- A transcript of audio or video content.

If the input is a link only, get the text first. If the content is only an image or video with no text or transcript, say so and ask for the text or transcript; do not guess what it says.

When an image or video accompanies the text, analyze the written text as usual and record the accompanying image or video itself as a claim (that it shows what the text says it shows). The suggested source is a reverse image search and the earliest appearance of the material; for video, a reverse search of key frames, where available.

## Steps

1. Read the whole text. Note the source, outlet, author and date when they are present.
2. Record the attribution events as reported information: who said or published what, when, and where. Number these items 1, 2, 3 in the order they appear.
3. Extract each factual statement the text makes: events, numbers, dates, statistics, the content of quotes, references to studies or documents. These are the claims. Numbers, statistics, dates, quotes and references belong here. When the text names a source for a figure, the figure stays in the claims table, the named source becomes the suggested source, and its priority is lowered one tier. There are two exceptions. A figure that the text itself contradicts (see the rule on contradictions) stays high priority whether or not a source is named. So does a central claim of high potential harm or reach: naming an outlet does not lower it, because the attribution is itself unverified. In that case the named source still goes in the suggested source column.
4. Mark opinions and analysis: judgments, evaluations, interpretations, predictions. Attribution phrases like "observers say" or "experts believe" mark opinion even when no one is named.
5. The central announcement of a piece, that the event happened at all, is also a claim until it is corroborated. When the text gives no independent source for it, add it to the claims table.
6. An item may appear in both reported information and the claims table. A quote is the common case: that the official said it is reported information; whether he said it at all, and whether what he said is true, are claims. When an item appears in both, note the cross-reference in both places: the reported item says "see claim N" (انظر الادعاء N), where N is the claim's row number in the final table, and the claim row says "see item N" (انظر المعلومة N), where N is the reported item's number. Write the cross-references only after the table is sorted.
7. Rank each claim's priority: high, medium or low. Decide it by the potential harm if the claim spreads unchecked and the expected reach of the claim. When harm and reach are tied, list the claim that is easier to verify first; this ordering does not change either claim's priority tier. Write the priority in its own column and sort the table from high to low. Number the rows 1, 2, 3 after sorting, in the first column ("#", or "م" in Arabic).
8. For every claim flagged, write one line on why it needs checking and one suggestion for where to check it (official records, the original study, the speaker's own account, an archived page).
9. Close with a one-line summary: how many reported items, how many opinions, how many claims need verification. In Arabic, write each number and its noun by Arabic grammar. The examples below give the count first, then the Arabic form:

    - one: معلومة منقولة واحدة
    - two: معلومتان منقولتان
    - three: ثلاثة آراء
    - six: ستة ادعاءات
    - eleven: أحد عشر ادعاءً

## Output format

Write the report in the language of the input unless asked otherwise.

English template:

```
## Reported information (not independently verified)

1. ...

## Opinions and analysis
- ...

## Claims that need verification
| # | Claim | Why it needs checking | Suggested source | Priority |
|---|---|---|---|---|
| 1 | ... | ... | ... | High / Medium / Low |

Summary: N reported items, M opinions, K claims that need verification.
```

Arabic template:

```
## معلومات منقولة لم يُتحقق منها بعد

1. ...

## الآراء والتحليلات
- ...

## الادعاءات التي تحتاج إلى تحقق
| م | الادعاء | لماذا يحتاج إلى تحقق | المصدر المقترح | الأولوية |
|---|---|---|---|---|
| 1 | ... | ... | ... | عالية / متوسطة / منخفضة |

ملخص: عدد المعلومات المنقولة، وعدد الآراء، وعدد الادعاءات التي تحتاج إلى تحقق.
مثال: ملخص: معلومتان منقولتان، ورأيان، وستة ادعاءات تحتاج إلى تحقق.
```

Keep wording plain. Use straight quotes. Quote the original text exactly when it matters; do not paraphrase a quote you are flagging.

## Rules and edge cases

- Never state or imply that a claim is true or false. That judgment belongs to a later verification step with sources. Reporting and verification are separate.
- When the text attributes a report to a news outlet or agency ("according to Reuters", "نقلًا عن قناة كذا"), record the attribution as a claim. The suggested source is the original report from that outlet. Falsely attributing a story to a well-known outlet is a common disinformation tactic.
- Watch for contradictions inside the text: two different figures for the same thing, or a date in the headline that differs from a date in the body. Record each as a high-priority claim; a cited source does not lower it. It is a strong sign of error or fabrication and needs no outside source to spot.
- Distinguish the headline from the body. A headline can overstate the body; note the difference as a claim to check.
- Watch for missing context: a number without a baseline, a quote without a date, a statistic without a source. Flag it and say what is missing.
- Watch for recycled content: an old statement, photo or statistic republished as if it were new. Compare the date of the material with the date of the post, flag the gap, and suggest finding the earliest publication of the same material.
- Call a piece satire only on visible evidence: a known satirical outlet's name, a platform label, or a satire tag in the text itself. Otherwise analyze it normally.
- Do not infer the author's intent or bias. Note only what the text itself shows.
- For forwarded chain messages, treat the whole message as unverified claims and note that the origin is unknown.

## Example

See [examples/sample-post.md](examples/sample-post.md) for a fictional input post and [examples/sample-analysis.md](examples/sample-analysis.md) for the report this skill produces from it.
