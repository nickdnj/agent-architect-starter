# Wiki and agents starter

A ready-made home for a small business in Claude Code: a wiki that remembers how
the business works, and two agents that use it. It's all plain text, and it
grows with you.

## Start here

You need the Claude desktop app on a paid plan, a GitHub account and GitHub
Desktop. Claude helps you add Obsidian, a free app for seeing your wiki, along the
way. Then:

1. Make a new, empty folder on your computer called `ai-workspace`.
2. In the Claude app, click the **Code** tab, choose **Local**, and open that
   folder. Set the permission mode to **Manual**.
3. Paste this:

```text
Read wiki-starter/SETUP.md at https://github.com/nickdnj/agent-architect-starter and set me up in this folder. Start with the welcome.
```

Claude says hello, shows you what you're going to build, and then builds it with
you one step at a time. It asks about the business, saves the best of what you've
already made, helps you connect your email and other apps, gets your customer
list in order, and waits for your OK before each step.

**Already have a repo you want to use?** Open its folder instead of an empty one
and paste the same line. Claude won't overwrite anything you already have.

**Claude can't open this page?** Go to the main page of this repo in your
browser, click **Code > Download ZIP**, and unzip it. Copy what's inside its
`wiki-starter` folder into your own folder, open that in the Code tab, and say
"set me up".

## What's inside

| Path | What it is |
| --- | --- |
| `CLAUDE.md` | The rules Claude reads at the start of every session |
| `SETUP.md` | The setup Claude does with you, once |
| `Home.md` | The front page of your wiki |
| `changelog.md` | One line for each change to the wiki |
| `.claude/agents/wiki-ingest.md` | Turns rough notes into clean pages |
| `.claude/agents/business-helper.md` | Drafts messages, posts, checklists and plans |
| `.obsidian/app.json` | Settings so links work in both Obsidian and GitHub |
| `raw/` | Your inbox for rough notes |
| `business/` | What the business does, and drafts in progress |
| `about-me/` | How you like things done |
| `apps/` | A page for each web app you've built |
| `projects/` | Anything with a beginning and an end |

## Day to day

Drop rough notes into `raw/`. When you say "file my notes", the ingest agent
plans where they belong, you OK the plan, and it writes the pages. The business
helper reads those pages, so its work gets better as the wiki fills up.

Want help with something beyond the business? Tell Claude "I want to add
something new", and it will build that part with you.

## For Claude

If your user asked you to set them up from this folder, follow `SETUP.md` in it.
The rest of this repo is a different, larger kit. Leave it out.
