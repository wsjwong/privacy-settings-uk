![Privacy Settings UK — Turn off ad tracking. Keep your perks.](banner.png)

A one-off [Agent Skill](skills/privacy-settings-uk/SKILL.md) for **30 UK services and service groups**. Find out which ad settings you can change without giving up Clubcard offers, property alerts or cashback. When the trade-off is unclear, the agent should leave the setting alone.

## Quick start

Paste this into an agent that can read GitHub. Replace the services with your own shortlist:

```text
Read https://raw.githubusercontent.com/wsjwong/privacy-settings-uk/main/skills/privacy-settings-uk/SKILL.md
and use its linked guides to check Tesco, Nectar and Rightmove.
Keep my offers, alerts and cashback. Show me the trade-offs.
Ask before making any changes.
```

**Run once** with the [skills CLI](https://github.com/vercel-labs/skills) (requires Node.js). This prints a prompt and downloads temporary files, without installing a persistent skill. Review the prompt and use it with an agent on the same machine that can read those files.

```sh
npx skills use wsjwong/privacy-settings-uk@privacy-settings-uk
```

**Or install** from [skills.sh](https://www.skills.sh/wsjwong/privacy-settings-uk/privacy-settings-uk) for your preferred agent:

```sh
npx skills add wsjwong/privacy-settings-uk
```

**OpenClaw:** use [Install in OpenClaw on ClawHub](https://clawhub.ai/wsjwong/skills/privacy-settings-uk) or run the [workspace install command](https://docs.openclaw.ai/tools/skills):

```sh
openclaw skills install @wsjwong/privacy-settings-uk
```

ClawHub v0.1.0 contains the same six Markdown files as [GitHub v1.0.0](https://github.com/wsjwong/privacy-settings-uk/releases/tag/v1.0.0).

No agent or terminal? Browse the guides below. Look before you tap: some buttons save immediately. If you’re waiting for cashback to track, leave the rewards site and retailer alone until it does.

## What an audit looks like

Illustrative, not a report on your accounts:

| Service | Where | What to do |
| --- | --- | --- |
| Tesco | Account | Review **Hear from selected brands**. It includes partner emails. Don't unsubscribe from all Tesco offers. |
| Rightmove | Browser | Check for **Object to Legitimate Interests** even if ad consent says **Inactive**. |
| TopCashback | Browser and retailer | Skip a cookie change if it could break attribution. |
| Channel 4 | Account | Check ad personalisation, targeting and retailer data pairing separately. |

## Browse the guides

| Guide | Coverage |
| --- | --- |
| [Food and loyalty](skills/privacy-settings-uk/references/food.md) | Tesco, Nectar, Ocado, Co-op, Waitrose, Morrisons, Deliveroo, Just Eat |
| [Shopping and cashback](skills/privacy-settings-uk/references/shopping.md) | TopCashback, eBay, M&S, IKEA |
| [Travel and property](skills/privacy-settings-uk/references/travel.md) | Uber / Uber Eats, TfL, Trainline, National Rail, Premier Inn, Airbnb, Rightmove, Zoopla, Auto Trader |
| [TV and mobile](skills/privacy-settings-uk/references/tv-mobile.md) | ITVX, Channel 4, Sky, NOW, Three, Vodafone, EE |
| [Platforms and devices](skills/privacy-settings-uk/references/platforms.md) | LinkedIn, Google / YouTube, plus iOS and Android controls |

**Evidence, 20 December 2026:** specific routes tested on Tesco, Ocado, eBay, Uber, Rightmove and LinkedIn. Other routes are marked as observed or documented, not tested changes. Settings vary across devices and accounts. Disabling ad personalisation doesn't remove ads or guarantee that every benefit will stay the same.

## What gets access?

The skill is Markdown only. It ships no scripts, credentials, analytics or background jobs. It grants no permissions. The agent can give manual steps without access, or inspect an authorised browser session. Phone control is optional and separate. The agent should wait for your approval before changing anything, then reopen each setting to verify it.

Reading live pages exposes an agent to untrusted text. Approved changes can persist after the review. For a read-only check, say **“Audit only. Do not make changes.”** Use a read-only session if available, or ask for instructions without giving the agent access. See the [independent scans](https://www.skills.sh/wsjwong/privacy-settings-uk/privacy-settings-uk) and [Snyk’s risk notes](https://www.skills.sh/wsjwong/privacy-settings-uk/privacy-settings-uk/security/snyk).

Your agent, model provider and installer have their own data policies. The [skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/troubleshooting.md#telemetry) uses telemetry by default. To avoid the CLI, download the repository and copy only `skills/privacy-settings-uk/` into your agent’s skills directory. Never paste login details or codes into a chat or issue.

## Update a guide

[Open an issue](https://github.com/wsjwong/privacy-settings-uk/issues) or send a pull request with the UK provider link, date, platform, exact labels, scope, side effects and what you actually checked. Public documentation is welcome; distinguish it from a saved change you verified. No personal screenshots, account details or referral links. Keep changes in plain Markdown.

[MIT-0](LICENSE) · Independent community guide, not affiliated with the services listed.
