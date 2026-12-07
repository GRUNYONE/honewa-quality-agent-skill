# HONEWA Quality agent skill

[Skill](skills/honewa-quality/SKILL.md) for selected PNG/JPEG, PDF and public HTTPS static HTML checks through [HONEWA Quality](https://quality.honewa.com/agents). It works with an existing remote MCP connection or the agent runtime's HTTP support. No application source, executable helper or credentials are included.

The service reports bounded technical findings. It does not evaluate visual design, render JavaScript, or certify production readiness. Free trial and account limits, separate paid pricing, input disclosure and duplicate-request handling are described in the skill.

Install with a compatible Agent Skills client:

```sh
npx skills add GRUNYONE/honewa-quality-agent-skill --skill honewa-quality
```

Example request: “Use HONEWA Quality to check this selected PNG against a minimum of 1200×628 pixels; use a free trial and report the checks actually run.” Use only assets authorized for external processing. Installing the skill does not execute a check, subscribe to paid use, or create a credential.

Publication layout: retain `skills/honewa-quality/SKILL.md` for repository-based skill discovery; the `skills/honewa-quality` directory is the standalone skill bundle. Publishing this repository or bundle does not install a connector or create an account.

The [MIT-0 license](skills/honewa-quality/LICENSE) applies only to the new skill instructions and this README. It grants no license to the hosted service, its application code, branding, customer assets or accounts. Service use remains subject to its [terms](https://quality.honewa.com/terms) and [privacy notice](https://quality.honewa.com/privacy).
