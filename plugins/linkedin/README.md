# LinkedIn plugin

Posting every week is hard when every draft starts from a blank page. These 8 skills fix your profile, find what already works, and draft hooks, posts, carousels and comments in your own voice, planned a week at a time. For founders and marketers building a personal brand on LinkedIn.

**Free, MIT licensed. Works in Claude Code.**

## Install

In Claude Code:

```
/plugin marketplace add matteotitta/genesys-free-plugins
/plugin install marketing-linkedin@genesys-free-plugins
```

From your terminal:

```bash
claude plugin marketplace add matteotitta/genesys-free-plugins
claude plugin install marketing-linkedin@genesys-free-plugins
```

## Skills

| Skill | What it does |
|---|---|
| `/linkedin-carousels` | Plans a LinkedIn carousel people finish reading. |
| `/linkedin-comment` | Writes LinkedIn comments on other people's posts that read human and build relationships with buyers and the people they follow. |
| `/linkedin-content-audit` | Audits the recent posts of one or more LinkedIn creators and shows what works. |
| `/linkedin-expert-posts` | Writes authority LinkedIn posts in the author's voice: contrarian takes, frameworks, industry analysis, expert breakdowns and predictions. |
| `/linkedin-hooks` | Writes LinkedIn post hooks (the first one or two lines) aimed at a specific buyer and offer. |
| `/linkedin-personal-posts` | Writes personal LinkedIn posts in the author's own voice: full story posts built from real experiences, plus short formats. |
| `/linkedin-profile` | Audits a LinkedIn profile and rewrites the copy so it speaks to one buyer and earns the click. |
| `/linkedin-weekly-content` | Plans and drafts a week of LinkedIn posts in two stops: first a plan, then full drafts in your voice and a simple posting calendar. |

**Start here:** `/linkedin-profile → /linkedin-content-audit → /linkedin-weekly-content`

## Works best with your context

Every skill reads your context files before it writes: `context/icp/`, `context/positioning/`, `context/messaging/`, `context/brand/` and the rest. If a file is missing, the skill asks you or tells you what it's working without. The free [repo-structure-in-house](https://github.com/matteotitta/repo-structure-in-house) template sets those folders up for you.

## The full version

This plugin has 8 of the 12 linkedin skills, method only. Students of [Marketing Engineering University](https://maven.com/matteo-tittarelli/marketing-engineering-university-genesys-growth) get all of them, with the reference material, worked examples and output templates behind each one, plus the other 17 plugins.

## More free plugins

- [Marketing context plugin](../context), `/plugin install marketing-context@genesys-free-plugins`
- [Content plugin](../content), `/plugin install marketing-content@genesys-free-plugins`

Built by [Matteo Tittarelli](https://www.linkedin.com/in/matteotittarelli/) at [Genesys Growth](https://genesysgrowth.com). MIT licensed.
