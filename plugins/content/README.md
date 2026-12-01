# Content plugin

Content plans stall between the strategy deck and the first draft. These 5 skills audit what you have, plan topics around your buyers' problems, run the calendar and ship long-form pieces and a newsletter. For content leads and founders who write.

**Free, MIT licensed. Works in Claude Code.**

## Install

In Claude Code:

```
/plugin marketplace add matteotitta/genesys-free-plugins
/plugin install marketing-content@genesys-free-plugins
```

From your terminal:

```bash
claude plugin marketplace add matteotitta/genesys-free-plugins
claude plugin install marketing-content@genesys-free-plugins
```

## Skills

| Skill | What it does |
|---|---|
| `/content-audit` | Audits a B2B company's existing content across blog, newsletter, LinkedIn, YouTube and events to set a baseline before planning. |
| `/content-ops` | Turns a content strategy into a system a team can run. |
| `/content-strategy` | Builds a B2B content strategy from your context files. |
| `/newsletter` | Writes one B2B newsletter issue built on a single idea. |
| `/thought-leadership` | Writes long-form thought leadership built on one contrarian, specific governing thought, with every claim sourced. |

**Start here:** `/content-audit → /content-strategy → /content-ops → /thought-leadership`

## Works best with your context

Every skill reads your context files before it writes: `context/icp/`, `context/positioning/`, `context/messaging/`, `context/brand/` and the rest. If a file is missing, the skill asks you or tells you what it's working without. The free [repo-structure-in-house](https://github.com/matteotitta/repo-structure-in-house) template sets those folders up for you.

## The full version

This plugin has 5 of the 13 content skills, method only. Students of [Marketing Engineering University](https://maven.com/matteo-tittarelli/marketing-engineering-university-genesys-growth) get all of them, with the reference material, worked examples and output templates behind each one, plus the other 17 plugins.

## More free plugins

- [Marketing context plugin](../context), `/plugin install marketing-context@genesys-free-plugins`
- [LinkedIn plugin](../linkedin), `/plugin install marketing-linkedin@genesys-free-plugins`

Built by [Matteo Tittarelli](https://www.linkedin.com/in/matteotittarelli/) at [Genesys Growth](https://genesysgrowth.com). MIT licensed.
