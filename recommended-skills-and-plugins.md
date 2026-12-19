# Recommended skills and plugins

An optional shortlist. Use only what fits the task.

## Skills

### Tau

[Connect Tau](https://upbeat.works/tau) in your app, then install the skill from [Upbeat’s skills repo](https://github.com/upbeat-works/skills).

```sh
npx skills add upbeat-works/skills --skill tau
```

Choose your app and start a new conversation. See [Upbeat’s install instructions](https://github.com/upbeat-works/skills#tau) for ChatGPT setup.

### Other skills

- [`cloudflare`](https://github.com/cloudflare/skills)
- [`vercel-react-best-practices`](https://github.com/vercel-labs/agent-skills/tree/main/skills/react-best-practices)
- [`edgecms`](https://github.com/upbeat-works/edgecms)
- [`ast-grep`](https://github.com/ast-grep/agent-skill/tree/main/ast-grep/skills/ast-grep)
- [`ast-grep-outline`](https://github.com/ast-grep/agent-skill/tree/main/ast-grep/skills/outline)
- [`accessibility`](https://github.com/addyosmani/web-quality-skills/tree/main/skills/accessibility)
- [`best-practices`](https://github.com/addyosmani/web-quality-skills/tree/main/skills/best-practices)
- [`core-web-vitals`](https://github.com/addyosmani/web-quality-skills/tree/main/skills/core-web-vitals)
- [`performance`](https://github.com/addyosmani/web-quality-skills/tree/main/skills/performance)
- [`seo`](https://github.com/addyosmani/web-quality-skills/tree/main/skills/seo)
- [`web-quality-audit`](https://github.com/addyosmani/web-quality-skills/tree/main/skills/web-quality-audit)

Install the public skills from their source repositories:

```sh
npx skills add https://github.com/cloudflare/skills
npx skills add vercel-labs/agent-skills
npx skills add upbeat-works/edgecms
npx skills add ast-grep/agent-skill
npx skills add addyosmani/web-quality-skills
```

## Plugins

- [Frontend Design](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design) — `frontend-design:frontend-design`
- Product Design

These are Claude Code plugins. OpenCode uses a different plugin format and does not
load them. Design-roast needs the Frontend Design skill, so give OpenCode its own
copy. Point the `skills` array in `~/.config/opencode/opencode.json` at the
`skills/` directory inside the installed plugin, wherever it lives:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["<plugin>/skills"]
}
```
