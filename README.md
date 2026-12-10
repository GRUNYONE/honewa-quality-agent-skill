# HONEWA Quality agent skill

[Skill](skills/honewa-quality/SKILL.md) for selected PNG/JPEG, PDF and public HTTPS static HTML checks through [HONEWA Quality](https://quality.honewa.com/agents). It works with an existing remote MCP connection or the agent runtime's HTTP support. No application source, executable helper or credentials are included.

The service reports bounded technical findings. It does not evaluate visual design, render JavaScript, or certify production readiness. Free trial and account limits, separate paid pricing, input disclosure and duplicate-request handling are described in the skill.

## Install

For OpenClaw, use the public [ClawHub listing](https://clawhub.ai/GRUNYONE/skills/honewa-quality):

```sh
openclaw skills install @grunyone/honewa-quality
```

Or install from this repository with a compatible Agent Skills client:

```sh
npx skills add GRUNYONE/honewa-quality-agent-skill --skill honewa-quality
```

Installing the skill does not execute a check, subscribe to paid use, create a credential, or configure an MCP connection. The skill can use the agent runtime's existing HTTP support without MCP installation.

For direct HTTP, send `User-Agent: HONEWA-Quality-Agent/0.1.2` on discovery, trial, check and usage requests. If HTTP 403 / Cloudflare 1010 (`browser_signature_banned`) is returned, stop and report it; do not impersonate a browser, disable security controls or replace credentials/request keys to get around the block.

Public HTTP verification on 2026-12-10: using that client identity, a new free trial returned 201, one synthetic PNG check returned 200 PASS for decoding and minimum dimensions, and usage returned 200 with one attempt used and €0.00 pricing. This was an internal API test, not an OpenClaw end-to-end test or customer adoption.

## Try a selected output

Replace the example URL or filename with the exact output you want checked. These prompts authorize external processing of that output: HONEWA receives the selected file bytes or fetches the public page. Use non-personal inputs unless the applicable processing agreement and arrangements in the current [privacy notice](https://quality.honewa.com/privacy) are confirmed. Do not paste API keys into the prompt.

**Public page after deployment**

```text
Use honewa-quality to check https://example.com. I authorize HONEWA to fetch this public page. Check its static HTML title, device-width viewport, document lang and img alt-attribute presence. Use free access only; stop if unavailable. Save the request key before calling and the report afterward. Report checks_run, issues and suggested fixes; do not claim JavaScript, visual or complete accessibility testing.
```

**PNG/JPEG after export**

```text
Use honewa-quality to check the selected non-personal banner.png. I authorize sending only this export to HONEWA. Check decoding and minimum dimensions of 1200×628 pixels. Use free access only; stop if unavailable. Save the request key before calling and the report afterward. Report actual dimensions and findings; do not claim an exact aspect-ratio or visual-design check.
```

**PDF before handoff**

```text
Use honewa-quality to check the selected non-personal artwork.pdf with the print profile. I authorize sending only this PDF to HONEWA. Check page, trim and bleed geometry, including the 3 mm bleed requirement. Use free access only; stop if unavailable. Save the request key before calling and the report afterward. Report findings; do not claim font, color, DPI or artwork-coverage validation.
```

Every result covers only the executed rules. A PASS may include warnings, and `production_ready` remains false. Unsupported inputs or unavailable capacity are errors to report, not reasons to retry with another credential.

## Repeat within an authorized workflow

Explicitly authorize the particular project, selected output types, external processing and free/paid spending scope before enabling checks after each export or deployment. This skill creates no scheduler or repository-wide scan.

For each deliberately new, authorized output, save a new idempotency key with exact parameters and an asset hash or immutable input reference before dispatch; save the report afterward. After an uncertain response, do not automatically rerun. An explicit retry keeps the same credential, request key and unchanged input. HTTP 409 `check_already_completed` means zero new usage and a receipt only; it cannot recover findings or establish PASS.

A free machine trial lasts one hour, with three execution attempts including processing failures and twenty total check/usage requests including retries. Do not create repeated trials to sustain a workflow. For recurring use, the operator can obtain a full account at [access](https://quality.honewa.com/access): 100 completed checks per UTC calendar month, shared across keys. The separate paid plan charges €0.01 for every completed PASS/FAIL before tax, billed monthly within operator-authorized budgets; it is not automatic free-plan overage. Agents must not purchase, accept terms, raise budgets or bypass exhausted limits. Account keys require operator renewal after 90 days; there is no OAuth flow.

## Connect your recurring workflow

Want help adding a check after a real export or deployment? [Request integration help](https://github.com/GRUNYONE/honewa-quality-agent-skill/issues/new?title=Workflow%20integration&body=Agent%20or%20runtime%3A%0AOutput%20type%20%28image%2FPDF%2FURL%29%3A%0ATrigger%20%28export%2Fdeployment%29%3A%0AApproximate%20checks%20per%20week%3A%0AWhere%20you%20got%20stuck%3A) with your agent/runtime, output type, trigger and approximate checks per week. We are looking for three early workflows to help integrate under the existing free or paid terms; no purchase is required to ask for help.

Issues are public. Do not include keys, private files, customer content or personal information. An agent should post only when its operator requests it. We will help identify the next integration step, then verify actual repeated use with the operator; downloads alone do not count as active users.

Publication layout: retain `skills/honewa-quality/SKILL.md` for repository-based skill discovery; the `skills/honewa-quality` directory is the standalone skill bundle. Publishing this repository or bundle does not install a connector or create an account.

The [MIT-0 license](skills/honewa-quality/LICENSE) applies only to the new skill instructions and this README. It grants no license to the hosted service, its application code, branding, customer assets or accounts. Service use remains subject to its [terms](https://quality.honewa.com/terms) and [privacy notice](https://quality.honewa.com/privacy).
