# GDPR Implementor

A portable skill that guides a coding agent through a GDPR review of your app, from checking current law to writing and testing fixes. It covers privacy notices, tracking consent, data rights, automated erasure, retention and more.

[Download the skill ZIP](https://github.com/1defimaster/gdpr-implementor/releases/latest/download/gdpr-implementor.zip) · [Read SKILL.md](skills/gdpr-implementor/SKILL.md) · [Get the prompt](PROMPT.txt)

## Get started with one prompt

Open your app's repository in a coding agent with web access and permission to edit and test the project. Review the [skill](skills/gdpr-implementor/SKILL.md), then copy the entire block below. The prompt includes a pinned copy of the skill, so no download is needed if your agent can fetch it.

```text
Install GDPR Implementor for my user account and use it now on the app open in this workspace.

Read the attached SKILL.md, or fetch this exact file if no attachment is present:
https://raw.githubusercontent.com/1defimaster/gdpr-implementor/8a58180384c58d5cbabba724dd90562bb840f21e/skills/gdpr-implementor/SKILL.md

Check that it is the gdpr-implementor Markdown skill. Copy only that file into your documented personal skills directory as gdpr-implementor/SKILL.md. Common roots are ~/.agents/skills for Codex, ~/.claude/skills for Claude Code and ~/.cursor/skills for Cursor. Reuse an identical copy. Do not overwrite a different copy, change unrelated settings or bypass permissions. If persistent installation is unavailable, use the supplied instructions directly in this session. Report which happened. If you cannot read the skill, ask me to attach it.

Follow the skill now. First verify current applicable law using live official sources and record dates and links. If the baseline cannot be verified, limit work to a read-only inventory and tell me what is missing. Otherwise audit the whole app, implement and test the applicable changes, update the privacy notices, and build the app-specific automated erasure and retention workflows. Use synthetic data. Do not deploy, publish notices, send external messages or modify real records. Summarize the changes, tests, unresolved decisions and rollout steps.
```

**What happens next?** The agent attempts to install the skill for your account, then starts work in the open project. Global installation makes it available across projects for that agent. It does not modify every project on your machine. Some clients need a new session to discover newly installed skills.

If your agent cannot fetch the file, [download SKILL.md](https://github.com/1defimaster/gdpr-implementor/releases/latest/download/SKILL.md) and attach it with the prompt. Agents without native skills support can follow the Markdown in the current conversation. Agents without file access can only suggest changes.

## Other installation options

### Install for multiple coding agents

With Node.js and the [Skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md), run the following command and choose your agents when prompted.

```sh
npx skills add 1defimaster/gdpr-implementor --skill gdpr-implementor --global
```

### Install manually

Extract the ZIP and copy the **gdpr-implementor** folder into your agent's personal skills directory. The resulting path should match the table. Use your user home directory for `~`. If your client uses a custom location, follow its documentation.

| Agent | Personal skill path |
| --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `~/.agents/skills/gdpr-implementor/SKILL.md` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/gdpr-implementor/SKILL.md` |
| [Cursor](https://cursor.com/docs/context/skills) | `~/.cursor/skills/gdpr-implementor/SKILL.md` |

This is a single-file [Agent Skill](https://agentskills.io/specification). Support for discovery, personal installation, web research and code execution varies across clients and versions. Remote environments may use a separate home directory.

### Run again on any project

Open the target project and paste this request.

```text
Use gdpr-implementor on this app. Recheck current official sources first, compare with the previous review, implement and test applicable fixes locally, and list anything that still needs a decision. Do not deploy or touch real data.
```

For a review without edits, ask for a **read-only GDPR audit**. To update the skill itself, review and install the new release. The legal research step runs on every invocation, even when the skill file has not changed.

## What the agent checks and delivers

| Area | Expected result |
| --- | --- |
| Current law | Dated source register linking requirements to the relevant countries, articles, court decisions and regulator guidance. Proposals and future rules are labeled separately. |
| App coverage | Map of data collection, storage, sharing, transfers, retention and deletion across accessible clients, services, vendors and backups. Gaps point to code or missing evidence. |
| Notices and consent | Updated privacy and cookie text, collection notices, preferences, withdrawal and controls that block tracking where prior consent is required. |
| Individual rights | Secure request handling, deadlines, access, correction, export, objection, restriction, erasure and applicable automated decision safeguards. |
| Erasure and retention | An app-specific command, request processing, scheduled cleanup, dry runs, exception handling, provider retries and verification tests. |
| Security and governance | Technical fixes, incident procedures, processor and transfer checks, assessment inputs and outstanding decisions for responsible people. |
| Handover | Changed files, tests and their limits, safe rollout steps, unresolved risks and follow-up actions. |

### How deletion works

For example, someone requests erasure after canceling a subscription. The app verifies the person and scope, checks documented rules and separates eligible data from anything that must be retained. The worker automatically processes approved cases, records outcomes per system and escalates failures. A billing record under a valid retention duty stays restricted until its review date. A vendor timeout stays open until reconciled.

The skill directs the agent to **build this workflow in your stack**. The download contains instructions. Installing it does not start a service or delete data. Test the generated worker with synthetic records, review its dry run and approve the production rollout separately.

## How current-law checks work

Every run starts with live research using [EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/), the [European Data Protection Board](https://www.edpb.europa.eu/documents_en) and [EU case law](https://infocuria.curia.europa.eu/tabs/advanced_search). The agent then checks relevant national laws and [supervisory authorities](https://www.edpb.europa.eu/about-edpb/our-members_en) against your app's actual processing. It should record what it read and when, including effective dates and unresolved questions.

If the legal baseline cannot be verified, the agent should give you a read-only technical inventory and explain the missing sources. When only a specific issue remains unclear, it should hold the affected change and continue independently verified work. There is no background monitoring between runs.

## Before going live

Review the source register, code diff and test evidence. Confirm your organization’s identity, markets, lawful bases, retention rules, contracts and legal exceptions with the responsible people. Do not paste credentials or customer records into a chat. Use qualified privacy advice for legal decisions.

This skill supports privacy engineering. It cannot certify GDPR compliance, independently verify inaccessible systems or guarantee that an agent found every applicable rule.
