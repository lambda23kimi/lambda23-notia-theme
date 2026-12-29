# Contributing

Thanks for stopping by. I build Notia to one rule: as native,
elegant and invisible as I can make it, and never in your way. If a
change keeps that true, I probably want it.

## Where things go

- **Questions, ideas, "wouldn't it be nice if…"** — open a thread in
  [Discussions](https://github.com/lambda23kimi/lambda23-notia-theme/discussions).
  I read those, and it's the best place to check whether an idea fits
  before you spend an evening on it.
- **Something looks broken** — file an issue with the bug report
  template. Your Obsidian version, the theme version, light or dark,
  desktop or mobile, and a screenshot of the smallest note that shows
  it. That screenshot saves us both a round of guessing.
- **Covers, page icons, block handles, the slash menu** — those live
  in the [companion plugin](https://github.com/lambda23kimi/lambda23-notia),
  not here. This repo is the paint; the plugin is the hands.

## Working on the theme

There's no build step. The theme is one `theme.css` plus
`manifest.json`, and that's deliberate — no bundled fonts, no assets,
no settings plugin required. To try your changes, symlink (or copy)
this folder into a test vault as
`.obsidian/themes/Lambda23 Notia/`, pick the theme in
Settings → Appearance, and edit away. Obsidian reloads the CSS as
you save.

A few things I hold the line on, because they're what make Notia
feel like Notia:

- **Tokens, not one-offs.** Colours, radii, spacing and shadows come
  from the variables at the top of `theme.css`. If you need a new
  value, add a token rather than hard-coding it in one place.
- **Light and dark stay in step.** Whatever variable you add or
  change in one mode, mirror it in the other. Same for desktop and
  mobile — neither is the afterthought.
- **Editing and reading match.** Check your change in Live Preview,
  source mode and reading view. A list that looks right while
  reading but jumps while typing is a bug, even if it's a pretty one.
- **Style the native thing, don't replace it.** Bases, properties,
  Canvas — Notia dresses Obsidian's own views. If a fix needs the
  Markdown itself to change shape, it's probably the wrong fix;
  notes stay plain Markdown here.
- **Switches belong to the plugin.** Options live in the companion
  plugin's settings, in the app's language. Please don't add a
  Style Settings dependency to the theme.

Before opening a pull request, take a quick pass through the
surfaces your change touches — editor, sidebar, properties, a Bases
table, Canvas — in both modes. Before/after screenshots in the PR
help me a lot; I judge visual changes by looking at them, same as
you would.

Small, focused PRs are easiest for me to review and merge. For a
bigger visual change, start a Discussions thread first so we can
agree on the direction before you write the CSS.

## License

Notia is GPL-3.0, and contributions come in under the same license.
By opening a pull request you agree your change can be distributed
under GPL-3.0, same as the rest of the theme.
