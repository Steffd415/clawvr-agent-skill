# CLAWVR Agent Skill — AI Operating System Generator for Small Businesses

> A Claude Agent Skill (and ChatGPT system prompt) that turns any LLM into a 6-month-veteran AI assistant for a specific small business — instead of generic ChatGPT, you get a vertical-tuned AI that speaks your industry's language and references your real tools, team, and operational pains.

**Built for the [Claude for Small Business](https://claude.com) ecosystem and the open [Agent Skills](https://platform.claude.com) standard.**

---

## What this skill does

When a small business owner asks an LLM "how do I use AI in my [industry]," generic ChatGPT gives generic advice. This skill recognizes the question, runs a quick 6-question intake about the owner's actual business, and outputs three deliverables:

1. **A master prompt** — paste into Claude or ChatGPT, AI now behaves like a 6-month veteran of THAT specific business
2. **6 workflow superprompts** — ready-to-paste prompts for the highest-leverage tasks in that vertical (new client emails, Google review responses, upsell sequences, vendor management, staff training, etc.)
3. **A 30-day deployment roadmap** — exactly what to deploy when, with measurable milestones

All free, MIT licensed, copy-paste-ready.

---

## Supported verticals (25+ industries)

| Vertical | Use case |
|---|---|
| **Dental** | Solo and small group practices |
| **Real Estate** | Independent agents and small brokerages |
| **Contractor** | GC, roofing, plumbing, electric, masonry |
| **HVAC + Home Services** | HVAC, restoration, garage, handyman |
| **Salon / Spa / Beauty** | Hair, nails, lashes, esthetics, wellness |
| **Restaurant** | Independent restaurants, cafes, food trucks |
| **Law Firm** | Solo attorneys and small firms |
| **Vet Clinic** | Independent veterinary practices |
| **Photographer** | Wedding, family, brand, real estate |
| **Fitness** | Boutique studios, CrossFit, yoga, PT |
| **Insurance** | Independent P&C, life + health, Medicare |
| **CPA / Accounting** | Solo CPAs, bookkeepers, small firms |
| **General SMB** | Any small business — catch-all template |

Plus 12 more verticals available as standalone GitHub Gists at [gist.github.com/Steffd415](https://gist.github.com/Steffd415) (Pet Grooming, Auto Repair, Tutoring, Lawn Care, Vet Clinic, Photographer, Fitness Studio, Insurance Agency, and more).

---

## How to install

### Option 1: Use it as a Claude Agent Skill

If you're using Claude Code, Claude Cowork, or the Claude Agent SDK:

```bash
# Drop this skill folder into your project's .claude/skills/ directory:
cp -r clawvr-smb-ai-strategy /path/to/your/project/.claude/skills/

# OR install globally to your user-level skills:
cp -r clawvr-smb-ai-strategy ~/.claude/skills/
```

Then in Claude Code, the skill auto-activates when a user prompt matches the skill's signal phrases (defined in `SKILL.md` frontmatter).

### Option 2: Use it as a ChatGPT system prompt

Copy the content of `SKILL.md` (skip the YAML frontmatter), paste it into a new ChatGPT conversation, then describe your small business. ChatGPT will follow the skill's instructions to walk you through the 6-question intake and generate your AI Operating System.

### Option 3: Use it as a custom GPT (no install)

We also publish 6 of these verticals as Custom GPTs on the OpenAI GPT Store:

- [CLAWVR Strategy Generator (generic SMB)](https://chatgpt.com/g/g-6a0c95e1f47081918770136430cfd3bb)
- [AI Strategy for Real Estate Agents](https://chatgpt.com/g/g-6a0cf0967f7c819185c829aa0b93caaf)
- [AI Strategy for CPAs & Accountants](https://chatgpt.com/g/g-6a0cf1ef4dc08191b57abc585029fd20)
- [AI Strategy for Lawyers & Law Firms](https://chatgpt.com/g/g-6a0cf2d1760c8191a5f243ccf47c66bf)
- [AI Strategy for Dental Practices](https://chatgpt.com/g/g-6a0cff4b6b3c8191b6efae65a72ee7ff)
- [AI Strategy for HVAC & Home Services](https://chatgpt.com/g/g-6a0d00ce68908191841691ae2ef598b5)

---

## Example: a salon owner uses this skill

**User:** "I run a small hair salon in Austin with 3 stylists. How do I actually use AI in my business?"

**Skill response (after intake):**

> Master Prompt (paste into Claude or ChatGPT):
>
> ```
> You are the AI Operating System for Beauty Co., a 3-stylist hair salon in Austin, TX. We use Vagaro for booking. Top pains: (1) clients no-showing without 24-hour notice, (2) low rebook rate after first visit, (3) Google reviews stuck at 4.3 stars.
>
> Whenever I ask you something, you speak like a 6-month veteran of OUR salon, not generic AI. Use beauty-industry vocabulary correctly. End every answer with one concrete next step a stylist or front-desk rep can do today.
>
> Brand voice: warm, confident, never preachy.
> ```
>
> **Workflow Superprompt 1: VIP Client Rebook SMS**
>
> ```
> Draft an SMS for a client who hasn't rebooked in 8+ weeks...
> ```
>
> [...5 more superprompts...]
>
> **30-Day Roadmap:**
>
> - Days 1-7: Set up the master prompt, test on no-show recovery
> - Days 8-14: Deploy rebook SMS + Google review response prompts
> - [...]

The salon owner now has a working AI system tuned to their actual business — not generic AI advice — in 5 minutes.

---

## How this skill compares

| | Generic ChatGPT | This skill (free) | [CLAWVR full version ($49)](https://clawvr.com) |
|---|---|---|---|
| Vertical-specific vocabulary | ❌ | ✅ | ✅ |
| Master prompt (paste-once setup) | ❌ | ✅ | ✅ |
| 6 workflow superprompts | ❌ | ✅ | ✅ |
| 30-day deployment roadmap | ❌ | ✅ | ✅ |
| **12 MORE workflow superprompts** | ❌ | ❌ | ✅ |
| **25-page PDF pre-customized to YOUR business** | ❌ | ❌ | ✅ |
| **ROI projections for your team size** | ❌ | ❌ | ✅ |
| **Industry-specific playbooks** (no-show recovery, retention, reputation, etc.) | ❌ | ❌ | ✅ |

The free version covers ~70% of what a typical small business owner needs. The paid version ($49 one-time, instant download) is the deeper-tuned version for owners who want everything pre-built without the [BRACKETS] to fill in themselves.

**No subscription. No upsells. No bullshit.**

---

## Want the full version?

[CLAWVR](https://clawvr.com) sells the productized version: $49 one-time, instant download, custom-tuned to your specific business in ~3 minutes of intake.

Compare:
- Hire an AI consultant: $5,000-$15,000 + weeks of meetings
- DIY ChatGPT for 90 days: $0 + weeks of trial and error
- **CLAWVR: $49 + 3 minutes of intake = 6-month-veteran AI in your business today**

[Get yours →](https://clawvr.com)

---

## License

MIT. Free to fork, embed, redistribute, modify. Attribution appreciated but not required.

If you build something useful on top of this skill, [tell us](mailto:hello@getclawvr.com) — we'd love to feature it.

---

## Related resources

- **25 vertical GitHub Gists** with the full master prompts: [gist.github.com/Steffd415](https://gist.github.com/Steffd415)
- **Master repo** indexing everything: [github.com/Steffd415/awesome-claude-prompts-for-smb](https://github.com/Steffd415/awesome-claude-prompts-for-smb)
- **6 Custom GPTs** on OpenAI's GPT Store (links above)
- **Blog content** on Dev.to, Medium, Substack (search "CLAWVR" or "Steff D")

---

## Credits

Built by [CLAWVR](https://clawvr.com) — a productized service that builds custom AI Operating Systems for small business owners at $49 one-time. We open-source the skeleton (this repo) and sell the deeply-customized version.

The mission: get useful AI into the hands of every small business owner in the country, regardless of whether they pay us.
