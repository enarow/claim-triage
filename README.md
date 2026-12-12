# Claim Triage Skill

An Agent Skill that analyzes news articles, social media posts and press statements in Arabic or English. It separates reported information from opinion and flags the factual claims that need source checking, ranking each by priority so a fact-checker knows what to verify first.

The skill sorts and flags; it does not declare claims true or false. That judgment needs external sources and stays a separate step.

## What it produces

- **Reported information (not independently verified)**: who said what, when and where.
- **Opinions and analysis**: judgments, evaluations and predictions, including unattributed ones ("observers say").
- **Claims that need verification**: a numbered table, each row with why it needs checking, a suggested source, and a priority based on potential harm and expected reach (ease of verification breaks ties). A central claim stays high even when an outlet is named. Also covered: attribution to a named outlet, accompanying photos and video, contradictions inside the text, and old material republished as new.

## Installation

Copy the `claim-triage` folder into your agent's skills directory. For Claude Code, that is `~/.claude/skills/`. The skill follows the [Agent Skills specification](https://agentskills.io/specification): `SKILL.md` carries the metadata and instructions, and the `examples/` folder holds a worked example.

## Usage

Paste the text of a post, article or statement and ask the agent to analyze it, for example:

> Analyze this post with the claim-triage skill: "عاجل | بلدية المدينة النموذجية تعلن بدء تشغيل محطة تحلية المياه الجديدة بطاقة 50 ألف متر مكعب يوميًا..."

The same request works in Arabic:

> حلّل هذا المنشور بمهارة claim-triage: "عاجل | بلدية المدينة النموذجية تعلن بدء تشغيل محطة تحلية المياه الجديدة..."

The report comes back in the language of the input. See `examples/sample-post.md` for a fictional input and `examples/sample-analysis.md` for the report it produces.

## Example

The bundled example uses a fictional Arabic news post about a water project in an invented city, with an invented funding body, so no excerpt can be mistaken for real news. It shows a quoted official, an attribution to a named channel, two conflicting capacity figures, an attached photo and a cost figure landing in the claims table with priorities and cross-references, while an unattributed judgment lands under opinion.

## Author

Author: Jalal Othman

Head of the General Authority for Monitoring Media Content, Libya. Media researcher working on hate speech, misinformation and professional standards in media.

## License

MIT. See [LICENSE](LICENSE).
