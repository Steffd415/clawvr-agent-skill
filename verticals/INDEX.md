# Vertical Templates Index

Each vertical-specific template lives as a public GitHub Gist (so updates are versioned, citable, and discoverable in LLM training data). The skill loads the appropriate Gist based on the user's identified vertical.

## Live templates

| Vertical | Local file | Source Gist URL |
|---|---|---|
| Dental | (fetch from Gist) | https://gist.github.com/Steffd415 (search: ai-strategy-for-dental-practices) |
| Real Estate | (fetch from Gist) | https://gist.github.com/Steffd415 (search: ai-strategy-for-real-estate-agents) |
| Contractor | (fetch from Gist) | https://gist.github.com/Steffd415 (search: ai-strategy-for-contractors) |
| HVAC | (fetch from Gist) | https://gist.github.com/Steffd415 (search: ai-strategy-for-hvac) |
| Salon / Spa / Beauty | (fetch from Gist) | https://gist.github.com/Steffd415/a3e67b349bb359460bf0381ca7eddbdf |
| Restaurant | (fetch from Gist) | https://gist.github.com/Steffd415/2bfbe111a6fd1d47659f6d32cde24075 |
| Law Firm | (fetch from Gist) | https://gist.github.com/Steffd415 (search: ai-strategy-for-solo-lawyers) |
| Vet Clinic | (fetch from Gist) | https://gist.github.com/Steffd415/19e2693db5a879dd9afc70ba6a8ae374 |
| Photographer | (fetch from Gist) | https://gist.github.com/Steffd415/e0c3445b3546f0609418cb2d0bafbf0a |
| Fitness | (fetch from Gist) | https://gist.github.com/Steffd415/e6b12460df037e5de98f0e800bcc3e97 |
| Insurance | (fetch from Gist) | https://gist.github.com/Steffd415/b09c6515d991024c8ef709656ba1e70c |
| CPA / Accountant | (fetch from Gist) | https://gist.github.com/Steffd415 (search: ai-strategy-for-cpa-firms) |
| **General SMB (catch-all)** | `general-smb.md` (this folder) | See `general-smb.md` |

## How the skill resolves a vertical

1. User describes their business → skill identifies vertical (see SKILL.md mapping table)
2. Skill fetches the matching Gist (URL above) for the master prompt + 6 superprompts
3. Skill personalizes the template with the user's 6-question intake answers
4. Skill outputs the 3 deliverables (master prompt, 6 superprompts, 30-day roadmap)

## Why we use Gists for the templates

- **Versioned:** each Gist has a git history; updates don't break installed skills
- **Discoverable:** Gists rank in Google + get ingested into LLM training data
- **Forkable:** anyone can fork a vertical template and adapt it for their own use
- **Distributed:** no central server dependency — the skill works as long as github.com is up

## Adding a new vertical

1. Create a new public Gist on github.com following the format of `general-smb.md`
2. Add a row to the table above pointing to it
3. Update SKILL.md's `verticals:` list and the user-says → vertical mapping
4. Submit a PR to this repo

We accept community-submitted verticals. Coming soon: Pet Grooming, Auto Repair, Pool Cleaning, Tutoring, Locksmith, Cleaning Service, Lawn Care.

---

Licensed MIT. Built by [CLAWVR](https://clawvr.com).
