# evidence-skills: research-backed Claude Code skills for negotiation, pricing and hard conversations

**Advice you can check.** 31 Claude Code skills for negotiating, pricing, hard conversations, pitching and interviews. Every tip shows the research behind it, rates how strong that research is, and tells you which popular tips don't hold up.

It's for anyone who talks to customers, clients, bosses or colleagues: freelancers, founders, managers, job seekers.

## 7 popular tips with weak or no research backing

These come straight from the skills in this repo. Each one links to the skill that explains it.

| The tip you've heard | What the research found | Skill |
|---|---|---|
| "Sandwich criticism between two compliments." | Students believed it helped. Two studies of medical students found no gain in later performance, and one small maths experiment found a gain. The evidence is thin and mixed. | [feedback-pushback](skills/evidence-feedback-pushback) |
| "Aim for a magic 2.9 to 1 positivity ratio." | A published critique called the 2.9 figure unfounded. | [hard-conversations](skills/evidence-hard-conversations) |
| "Fewer options sell more." | One pooled analysis of 50 experiments found the average effect close to zero. A second found it depends on context. | [proposals](skills/evidence-proposals) |
| "Mirror their words to win the deal." | One study of behavioural mimicry found better outcomes. We found no replication. | [negotiation](skills/evidence-negotiation) |
| "People remember stories 22 times better." | We found no original source for that number. | [storytelling](skills/evidence-storytelling) |
| "A single sad story beats the numbers." | Across 41 studies the average effect was small (about r = .05), and a later preregistered replication did not find it. | [sponsorship-asks](skills/evidence-sponsorship-asks) |
| "Strike a power pose before you walk in." | A larger replication found no effect on hormones or risk tolerance. Only self-reported feelings of power held up. | [presence-status](skills/evidence-presence-status) |

Also covered: why MBTI and DISC have little independent support ([buyer-types](skills/evidence-buyer-types)), and why you shouldn't trust body language to spot a liar ([reading-people](skills/evidence-reading-people)).

## Quick install

In Claude Code, add this repo as a marketplace and install it:

```
/plugin marketplace add varissaratiya/evidence-skills
/plugin install evidence-skills@evidence-skills
```

Or copy the skills by hand:

```bash
git clone https://github.com/varissaratiya/evidence-skills.git
cp -R evidence-skills/skills/* ~/.claude/skills/
```

Not sure which skill fits? Ask for `evidence-start-here`. It asks about your situation, picks the right skill and hands off.

Want just one? Copy that skill's folder instead, like `cp -R evidence-skills/skills/evidence-negotiation ~/.claude/skills/`. Then ask Claude about your situation in plain words, and the right skill loads.

## How to use it

You don't need to remember skill names. Describe your situation in plain words and Claude picks the matching skill from its description.

Three ways to ask:

1. **Just describe it.** "They offered less than I asked for. What do I say?"
2. **Name the skill.** "Use evidence-negotiation. They offered less than I asked for." Naming it is the most reliable way, especially if you have many other skills installed, because Claude then doesn't have to choose between them.
3. **Ask for help choosing.** "Use evidence-start-here: I got a low offer, which skill should I use?"

If you installed through the plugin marketplace, a skill's full name starts with the plugin name, for example `/evidence-skills:evidence-negotiation`. If you copied the folders by hand, it is `/evidence-negotiation`.

Give it the facts that matter: who it's with, what you want, what you've already said, and any deadline. The more real detail you give, the more specific the answer. Ask "what does the research say about this, and how strong is it?" to get the ratings and sources.

### Sample questions to try

| Situation | Ask |
|---|---|
| Low offer | "I got a job offer lower than I hoped. What does the research say about countering?" |
| Raise | "How should I ask for a raise, and does giving a number first help?" |
| Pricing | "A client says my price is too high. How do I respond?" |
| Raising prices | "I want to raise prices for my current clients. How do I tell them?" |
| Proposal | "Help me write a proposal. Should I offer one option or three?" |
| Cold message | "Write a first message to someone I don't know. What works best, according to studies?" |
| No reply | "They haven't replied in two weeks. How do I follow up without nagging?" |
| Feedback | "I need to give a colleague tough feedback. Does the praise sandwich work?" |
| Boundaries | "A client keeps adding work that wasn't agreed. How do I say no?" |
| Ending | "I need to end a contract with a client. How do I do it fairly?" |
| Story or data | "Should I use a story or statistics to persuade a doubtful audience?" |
| Nerves | "I have a big talk next week and I'm anxious. What actually helps?" |
| Pitch | "I'm pitching to funders. What does the research say about coming across as credible and prepared?" |
| Interview | "How should I prepare for a job interview? What does the research say works?" |
| Pressure | "A seller says the price expires today. How do I tell if it's a pressure tactic?" |
| Doubt | "Check whether that tip is really backed by research: 'strike a power pose before you walk in.'" |

## See it work

You ask: *"They opened with a number far too low. How do I reply?"*

The `evidence-negotiation` skill answers from the research and tells you how strong it is:

- Name your alternatives and the facts that don't fit their number, then counter with your own basis. People who focused on facts that clashed with the other side's offer lost the first-offer disadvantage in the studies behind this.
- Know the cost of opening high. Ambitious first offers did better on price, but they came with more failed talks and less satisfied recipients in a large meta-analysis.
- It marks which advice is `STRONG` (first offers, cooperative motives) and which is thin (mirroring, labelling feelings, strategic silence), so you know what to lean on.

Every move links back to the study behind it in `references/evidence.md`.

## Which skill for which situation

| You want to... | Use |
|---|---|
| Negotiate a deal, contract or terms | `evidence-negotiation` |
| Ask for a salary, raise or promotion | `evidence-salary-negotiation` |
| Set a price or talk price with a buyer | `evidence-value-pricing` |
| Raise prices on existing customers | `evidence-price-increases` |
| Write a quote, bid or proposal | `evidence-proposals` |
| Message a stranger for the first time | `evidence-cold-outreach` |
| Follow up when nobody replied | `evidence-follow-up` |
| Ask for referrals, reviews or testimonials | `evidence-referrals-testimonials` |
| Ask for money, sponsorship or backing | `evidence-sponsorship-asks` |
| Offer a guarantee, trial or refund | `evidence-risk-reversal` |
| Have a tense or high-stakes talk | `evidence-hard-conversations` |
| Give, take or push back on feedback | `evidence-feedback-pushback` |
| Say no and set limits | `evidence-boundaries` |
| Stop work growing past what was agreed | `evidence-scope-creep` |
| End a client or working relationship | `evidence-ending-relationships` |
| Decide whether to walk away | `evidence-walking-away` |
| Handle pressure or manipulation | `evidence-influence-defense` |
| Persuade a doubtful audience | `evidence-skeptical-audiences` |
| Bounce back from rejection | `evidence-rejection-resilience` |
| Prepare a talk or calm your nerves | `evidence-public-speaking` |
| Choose between a story and data | `evidence-storytelling` |
| Write copy that gets action | `evidence-persuasive-writing` |
| Pitch investors, funders or a panel | `evidence-pitching` |
| Prepare for a job interview | `evidence-interviews` |

All 31 skills are listed with descriptions further down, plus `evidence-start-here`, which picks one for you.

## What makes this different

- **Every claim is tagged.** Each skill has a `references/evidence.md` listing its studies, with authors, year, a link and a rating. Advice with no study behind it is labelled `PRACTICE`.
- **It says what doesn't hold up.** Every skill has a "What The Evidence Does Not Support" section.
- **Honest influence only.** Pressure tactics show up only so you can spot and resist them, never as moves to use.
- **Written for everyone.** Examples cover jobs, freelancing, teams, customers and family.

## How the ratings work

Each study gets one label:

| Rating | What it means |
|---|---|
| `STRONG` | A meta-analysis (a study that combines many studies) or several independent replications, and the effect holds across settings. |
| `MODERATE` | Well-run studies, but few repeats or a narrow group of people. |
| `MIXED` | Studies disagree, or the effect is small or depends on context. |
| `WEAK` | One small study, a lab-only result that may not carry over, or one whose replication failed or is contested. |
| `PRACTICE` | Expert experience with no study behind it. |

New to terms like "replication" or "effect size"? See [docs/glossary.md](docs/glossary.md). Full method: [docs/methodology.md](docs/methodology.md).

## All 31 skills

| Skill | Helps with |
|---|---|
| [`evidence-boundaries`](skills/evidence-boundaries) | Saying no, setting limits, avoiding overload |
| [`evidence-buyer-types`](skills/evidence-buyer-types) | Tailoring to personality and decision style (and why DISC and MBTI are weak) |
| [`evidence-cold-outreach`](skills/evidence-cold-outreach) | First messages to strangers: channel, ask size, reasons |
| [`evidence-discovery-questions`](skills/evidence-discovery-questions) | Finding out what someone really needs |
| [`evidence-ending-relationships`](skills/evidence-ending-relationships) | Ending a client, supplier or working relationship fairly |
| [`evidence-feedback-pushback`](skills/evidence-feedback-pushback) | Giving, receiving and pushing back on feedback |
| [`evidence-follow-up`](skills/evidence-follow-up) | Following up without nagging |
| [`evidence-hard-conversations`](skills/evidence-hard-conversations) | Tense, high-stakes talks |
| [`evidence-influence-defense`](skills/evidence-influence-defense) | Spotting and resisting pressure tactics |
| [`evidence-interviews`](skills/evidence-interviews) | Job interview answers and prep |
| [`evidence-negotiation`](skills/evidence-negotiation) | Deals, terms, anchoring, trades across issues |
| [`evidence-networking`](skills/evidence-networking) | Small talk and building contacts |
| [`evidence-persuasive-writing`](skills/evidence-persuasive-writing) | Copy and messages that get action |
| [`evidence-pitching`](skills/evidence-pitching) | Pitches to investors, funders and panels |
| [`evidence-presence-status`](skills/evidence-presence-status) | Confidence, posture, how you come across |
| [`evidence-price-increases`](skills/evidence-price-increases) | Raising prices on current customers |
| [`evidence-professional-profile`](skills/evidence-professional-profile) | Profiles, bios and credibility online |
| [`evidence-proposals`](skills/evidence-proposals) | Quotes, bids and proposals that close |
| [`evidence-public-speaking`](skills/evidence-public-speaking) | Talks and managing nerves |
| [`evidence-reading-people`](skills/evidence-reading-people) | What body language and tone can and can't tell you |
| [`evidence-referrals-testimonials`](skills/evidence-referrals-testimonials) | Asking for referrals and reviews |
| [`evidence-rejection-resilience`](skills/evidence-rejection-resilience) | Recovering from no and setbacks |
| [`evidence-risk-reversal`](skills/evidence-risk-reversal) | Guarantees, trials and refunds |
| [`evidence-salary-negotiation`](skills/evidence-salary-negotiation) | Pay, raises and promotions |
| [`evidence-scope-creep`](skills/evidence-scope-creep) | Keeping work inside what was agreed |
| [`evidence-skeptical-audiences`](skills/evidence-skeptical-audiences) | Persuading people who doubt you |
| [`evidence-sponsorship-asks`](skills/evidence-sponsorship-asks) | Asking for money, sponsors and backing |
| [`evidence-storytelling`](skills/evidence-storytelling) | When a story beats data, and when it doesn't |
| [`evidence-trust-credibility`](skills/evidence-trust-credibility) | Earning, showing and repairing trust |
| [`evidence-value-pricing`](skills/evidence-value-pricing) | Setting and discussing price |
| [`evidence-walking-away`](skills/evidence-walking-away) | Deciding whether to leave a deal |

## Frequently asked questions

### Which skill should I use for a salary negotiation?
Start with `evidence-salary-negotiation`. It covers whether to negotiate, how to give a number, and what research says about gender and backlash. Add `evidence-negotiation` for the bargaining itself.

### Does this teach manipulation?
No. Pressure tactics appear only as "recognise and defend". Each skill has an "Honest Use" section. The test is simple: your approach should still work if you explained it out loud.

### How reliable are the ratings?
They're a research summary, not a formal systematic review. The method requires finding a source before citing it, but some were confirmed only from a database record or a search summary, and each `references/evidence.md` says which. Check a source before you rely on it for something important.

### Is this professional advice?
No. It isn't legal, medical, financial or career advice.

### Can I use just one skill?
Yes. Each skill is its own folder with a `SKILL.md` and a `references/evidence.md`.

### Why do some skills say "not enough evidence"?
Because that's often the honest answer. For example, there's little published research on email length, call-to-action wording, STAR interview answers or pitch-deck structure. Where the research is thin, the skill says so instead of guessing.

## Limits

- Over 270 distinct DOIs appear across the evidence files, plus some sources linked by other stable URLs. A link doesn't prove a skill describes its paper perfectly.
- Much of the research uses Western participants, often students or online samples. Results may differ in your culture, industry or relationship.

## License

MIT, see [LICENSE](LICENSE).

Found a wrong or weak claim? See [CONTRIBUTING.md](CONTRIBUTING.md) and open an issue with the source.
