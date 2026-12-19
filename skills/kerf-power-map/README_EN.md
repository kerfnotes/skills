<div align="center">
  <img src="docs/images/logo.svg" width="112" alt="Power Map" />
  <h1>Power Map</h1>
  <p><b>A career strategist on your side: see who really decides, whether to cooperate or get hard, with a map when useful.</b></p>
  <p><a href="README.md">繁體中文</a> · English</p>
  <a href="https://github.com/kerfnotes/skills/stargazers"><img src="https://img.shields.io/github/stars/kerfnotes/skills?style=flat-square" alt="Stars"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square" alt="License"></a>
  <img src="https://img.shields.io/badge/needs-no%20extra%20tools-555?style=flat-square" alt="No extra tools">
  <a href="https://www.youtube.com/@kerfnotes"><img src="https://img.shields.io/badge/YouTube-Kerf-red?style=flat-square&logo=youtube" alt="YouTube"></a>
</div>

## What it does

Power Map draws on *Power*, *Getting to Yes* and *The Dictator’s Handbook* to work out who can change a decision, whose support they need and what saying yes would cost them. Sometimes the very thing that gives you leverage keeps you stuck.

## What you get

Ask for a reply and you get wording you can use without making commitments you never agreed to. Ask for a strategy and you get a recommendation, its trade-offs and what might change it. Ask for a map, or use one when a picture makes the relationships clearer. The examples below show possible answers.

## How to ask

Just describe your situation. To give it a full picture in one go, use these five items:

```text
- My role and goal:
- My bottom line, and what I won't do:
- The people involved and how they relate:
- What happened:
- What I have already tried:
```

End with what you want to know; number the questions if there are several. Leave an item blank if you are unsure; it will ask first, or state its assumptions and answer.

A filled-in example (the short example's question below, rearranged into the five items):

```text
- My role and goal: I have been in Finance for four years. I run the month-end close reports every month, and I am the only one on the team who can. I want to move to the financial analyst opening the New Products team posted last month.
- My bottom line, and what I won't do: Nothing in particular yet.
- The people involved and how they relate: My manager, who has to sign off on internal transfers. Peijun, the New Products manager. HR, who runs the transfer process.
- What happened: HR says an internal transfer needs my current manager's sign-off, and the opening closes at the end of the month.
- What I have already tried: I talked to Peijun. She said, "We'd love to have you, as long as your side lets you go." I raised it with my manager. He said, "If you leave now, who runs the close? Let's talk next year."

How do I get my manager to let me go?
```

## Examples

Two complete replies, each with a map (HTML, open in a browser). Both are in Traditional Chinese.

- [Manager won't let me transfer](references/examples/short-boss-wont-release.md) ([map](references/examples/short-boss-wont-release.html)): the user only describes the situation and asks one question. See how the conclusion grows out of the three questions, why it starts with cooperation, and how the hardest move is held back as step two.
- [Former boss wants internal worksheets](references/examples/long-rival-vp-wants-worksheets.md) ([map](references/examples/long-rival-vp-wants-worksheets.html)): eight numbered questions and the user's own draft. See how it gives the conclusion and the read before answering each question, how it challenges the user's judgement, and how it rewrites the draft.

## What the map looks like

<div align="center">
  <img src="docs/images/overview.svg" width="800" alt="Power map sketch: three concentric rings with the decision-maker at the centre; numbered blue lines show your moves in order, thick for the move to make right away and thin for a later step; beside it, a small table of what yes and no cost the decision-maker" />
</div>

The shape can change; the way to read it does not. Position carries meaning: the closer to the centre, the more weight someone has with the decision. Nodes hold names only; judgements go on the lines and beside the map. A thick solid line means who cannot do without whom; a thin line shows how word travels. Blue lines are your moves, numbered in order, up to four: a thick line with a filled number is a move to make right away, a thin line with an open number is a scheduled later step, and a thin dashed line is a fallback you take only if a condition happens. The list beside the map gives each move's timing in the reply's own words. Dashed boxes and lines are guesses or things that have not happened yet. Next to the decision-maker sits a small table of what saying yes or no costs them in their own eyes; that table is usually what needs to change. A game with another party is drawn as concentric rings with the decision-maker at the centre; a career decision such as taking an offer is drawn as your position: whom you rely on, who relies on you, how real your fallback is. Maps are saved as HTML in `power-map/` in the working directory.

## The three books

| Book | Authors | Edition | Question it answers |
| :--- | :--- | :--- | :--- |
| *The Dictator's Handbook* | Bruce Bueno de Mesquita, Alastair Smith | 2011 | Who decides, and whom do they rely on |
| *Power: Why Some People Have It and Others Don't* | Jeffrey Pfeffer | 2010 | What they see, and who cannot do without whom |
| *Getting to Yes: Negotiating Agreement Without Giving In* | Roger Fisher, William Ury, Bruce Patton | 3rd edition (2011) | What yes and no cost, and each side's fallback |

The skill bundles a guide to the books' analytical tools ([books.md](references/books.md)) and 269 book stories with full plots ([stories.md](references/stories.md)), both in Traditional Chinese. They are summaries written for this skill, not quotations, so you do not need the books. Titles and terms appear only when they bring an insight you would not have reached yourself; there are no book-by-book summaries.

These three books are the only sources. If you name another book, such as *Managing with Power*, it answers from general knowledge and says that the book is outside the skill's sources.

## Install with your agent

Give this to Codex or Claude Code:

```text
Install Power Map (skills/kerf-power-map) from https://github.com/kerfnotes/skills into this project.
Read skills/kerf-power-map/docs/install.md first, pick the install path for the agent in use,
run the checks, then report the install path, source commit and check results.
```

The project path is `.agents/skills/kerf-power-map/` for Codex and `.claude/skills/kerf-power-map/` for Claude Code. The whole `skills/kerf-power-map/` folder is the skill. It is only Markdown and HTML, with no extra tools, models or API keys. The [install guide](docs/install.md) (Traditional Chinese) covers download, what to do if an older version is installed, and the completion checks.

With the [`skills`](https://www.npmjs.com/package/skills) CLI you can also pick from the whole repo:

```sh
npx skills add kerfnotes/skills --list
```

After installing, just describe your situation. Or invoke `$kerf-power-map` in Codex and `/kerf-power-map` in Claude Code.

The analysis rests only on what you tell it and cannot see what others think or what goes on inside your organisation. It is an aid to strategic thinking, not legal, HR or counselling advice.

License: [MIT](LICENSE).
