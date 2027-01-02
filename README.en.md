# Lambda23 Notia

*Notia — pronounced NOH-tee-a, after the Greek nótia, the warm south wind: present, but never in your way. A tribute to Notion's visual language; not affiliated with Notion Labs, Inc.*

[简体中文](README.md) · **English** · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Español](README.es.md)

> **One of a pair.** This is the theme half of Lambda23 Notia; the [companion plugin](https://community.obsidian.md/plugins/lambda-notia) adds covers, page icons, property pills and auto-hiding bars. Each half works on its own — install both for the full Notia.
>
> Theme and plugin share one version number — current pair: 0.7.1. Update both together.

![Notia: a Bases table restyled to read like a database page, with status, priority and tag pills](screenshots/main.png)

*The image above is a Bases table under Notia — native Bases,
restyled so it reads like a page. What the theme alone does is listed
below.*

I wanted my vault to feel like a page, not a cockpit. Notia is the
theme I built for that: a clean neutral-grey sidebar with white-card tabs, a centred 708px column,
quiet hovers, and database tables and kanban boards that read like
pages instead of spreadsheets. It is a tribute to Notion's visual
language — and not affiliated with Notion Labs, Inc.

My rule for everything I ship: as native, elegant and invisible as
possible, and never in your way. Notia is pure CSS. No assets, no
fonts to download, no settings plugin required. Install it, and the
default is already the experience I use every day.

![Demo](screenshots/demo.gif)

## Plugin highlights

A theme can only paint, so these two live in the companion
[Lambda23 Notia](https://community.obsidian.md/plugins/lambda-notia) plugin —
a separate install, and the theme works fine without it. I put them up
front because they are the part people ask about.

### ✨ Let Jev pick your emoji

![Smart pick suggesting emoji candidates in the icon picker](screenshots/listing/listing-auto-emoji.png)

Choosing an icon is the kind of small decision I kept putting off, so Jev
picks instead. Jev is System One's fast decision model, and the plugin is
tuned for it by default. Open a page's icon, tap **Smart pick**, and it reads the note — how much is up to you — and offers a short
ranked list from a curated set of about 250 emoji. Tap one, hit Apply,
done. If more candidates came back, **Other options** pages through them
without a second request.

- **Off by default, bring your own endpoint**: you supply the address (System One, or any OpenAI-compatible chat endpoint — a local model server works too), the model name and your API key. Whatever your provider charges per call is between you and them.
- **Where the key lives**: on Obsidian 1.11.4 or newer, in Obsidian's Keychain; on older versions, in the plugin's data file instead, and the settings page tells you so.
- **Address format**: a remote endpoint has to be https — plain http only works for a local server (localhost / 127.0.0.1). For an OpenAI-compatible endpoint, give me a base URL ending in `/v1` (I append `/chat/completions`) or the full `…/chat/completions` address; a bare host gets `/v1/chat/completions` appended, so a provider whose path follows neither shape won't work.
- **Confirmed before anything is sent**: nothing goes out until you tap the button, and the first tap shows the scope and the destination address before anything leaves; change the scope or the URL and it asks again.
- **Three scopes**: title and properties; that plus the outline and first 800 characters (the default); or up to 8,000 characters of body. Properties that look sensitive (keys, tokens, passwords) are always left out.
- **Useful even if you never turn it on**: the picker is still the full system emoji set, with categories, search (English names, plus Chinese keywords for the common set) and a shuffle button.

### 🎨 Generate the cover you want

![The cover picker: vault images and auto-generated covers](screenshots/listing/listing-custom-cover.png)

I didn't want a folder of cover images to sync and go stale, so covers
can be generated instead. The picker has two sides: **Vault images**
browses and searches the images already in your vault, and
**Auto-generate** makes one on the spot — solid, gradient, 2–3 colour
mixes and generated motifs, 35 styles across 12 palettes. The preview
is the 5:1 banner exactly as it will sit on the page, and you can drag
inside it to shift the artwork. Two flavours of random: **Random all**
draws from every type, **Same type** stays in the one you're looking at.

What gets saved is one line of frontmatter —
`cover: "notia-cover:style=hills;palette=warm"` — and the plugin
re-renders it locally as SVG every time the page opens. No image file,
no network, works offline; the same line always makes the same cover,
and it syncs like any other line of text. One thing to know: only
this plugin knows how to draw that line, so without the plugin the
cover simply doesn't render — your note itself is untouched either way.

## What the theme alone does

- Editor and reading view that match: type scale, lists, to-dos,
  quotes, callouts, code, tables, properties, embeds, Canvas.
- Properties you can tell apart at a glance: tags carry their `#`,
  aliases are dashed outlines, list values are tinted, links read as
  links.
- Bases as a database: 42px table rows, a composed list view, kanban
  columns, gallery cards —
  styling the native Bases, not replacing it.
- Light and dark with the same structure, desktop and mobile with the
  same care. Chinese text gets PingFang first.
- The floating sidebar and ribbon sit as one quiet card against the
  window edge, out of the way until you reach for them.
- Your Markdown stays plain Markdown. Nothing here locks your notes
  into a format only this theme understands.

![Bases table](screenshots/notia-bases-table.png)
![Properties](screenshots/notia-properties.png)
![Dark mode](screenshots/notia-dark.png)
![Mobile](screenshots/notia-mobile.png)

## The plugin

A theme can only paint. For what CSS can't do — page covers
and icons, semantic property colours, block handles you can drag
(on desktop; on mobile the menu moves blocks up and down), a block slash
menu, chrome that hides until you reach for it — I
made the companion plugin [Lambda23 Notia](https://community.obsidian.md/plugins/lambda-notia) ([GitHub](https://github.com/lambda23kimi/lambda23-notia)).
Theme and plugin are installed separately and each works on its own;
together they are one experience with zero third-party dependencies.
All switches live in the plugin's settings, in your app language.

With the plugin, a page header is just frontmatter:

```yaml
---
cover: "notia-cover:style=hills;palette=warm"
icon: 🚀
status: In progress
priority: High
categories: [Product, Design]
tags: [launch]
---
```

The cover picker browses the images already in your vault or
auto-generates one; `icon:` accepts an emoji, short text or an image.
Either way the cover is one line of frontmatter — uninstalling leaves
harmless text behind.

## Performance

Measured on a 5,002-note vault (Obsidian 1.16, Linux VM, 1.5 shared
CPU), alternating config order across rounds, medians reported:
opening a 4,200-line note took a median 69 ms with theme+plugin vs 49 ms theme-only and 64 ms default; typing (~31 ms) and scroll frame median (16.7 ms) were unchanged within noise; switching notes cost about +4 ms over theme-only, and opening a Bases view about +38 ms. (Measured on an earlier build; the current build has not been re-benchmarked yet.) The plugin is not free on page open — it is just small, and it never touches typing or scrolling.

## Install

Settings → Appearance → Themes → Manage → search **Lambda23 Notia** → Install and use. Obsidian 1.9+ (Bases needs it).

Questions or ideas: GitHub Discussions is open on the repo. GPL-3.0.
