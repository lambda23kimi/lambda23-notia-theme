# Listing images — selected set

Shot in real Obsidian 1.16.2 with Lambda23 Notia theme 0.5.30 + plugin 0.5.0
(dev build, demo vault, owner Alex). Theme and plugin copies of this folder are identical.

## Desktop (upload in this order, 1200×800)

1. `listing-main.png` — composed hero: Bases table, "Databases that read like pages."
2. `listing-cover.png` — Product Launch: photo cover + icon + property pills
3. `listing-custom-cover.png` — Cover picker, Auto-generate tab (style families + motifs)
4. `listing-vault-images.png` — Cover picker, Vault images tab (local images, search, paging)
5. `listing-auto-emoji.png` — Smart pick candidates in the icon picker
6. `listing-dark.png` — Home, dark

## Mobile (upload in this order, 900×1600)

1. `listing-mobile.png` — Home on mobile (emulated 450×800 @2x)
2. `listing-mobile-bases.png` — Tasks base, List view on mobile

## Kept in repo, not in the selected set (1200×800)

- `listing-home.png`
- `listing-properties.png` — Website redesign: full property row + pills
- `listing-bases-table.png` — Tasks base, Table view
- `listing-bases-kanban.png` — Tasks base, Kanban view
- `listing-bases-list.png` — Tasks base, List view
- `listing-bases-gallery.png` — Tasks base, Gallery (cards) view

## Forum thread images (`../forum/`)

- `hero.png` — 1920×1080 composed hero (light table + dark Home)
- `auto-emoji.png` — 1200×800, same real shot as `listing-auto-emoji.png`
- `custom-cover.png` — 1200×800, same real shot as `listing-custom-cover.png`

## Extras (`../extras/`)

- `slash-menu.png` — 1200×800, `/` block menu in Live Preview
- `block-handles.png` — 1200×800, hover drag handle on a paragraph
- `block-drag.png` — 1200×800, nested list subtree dragged with the drop indicator visible
- `block-menu.png` — 1200×800, block menu with Copy content / Copy block link / Move up / Move down
- `floating-sidebar-light.png` — 1200×800, auto-hidden ribbon revealed as a floating card (light)
- `floating-sidebar-dark.png` — 1200×800, auto-hidden ribbon revealed as a floating card (dark)

## Demo GIF

- `../demo.gif` — 1280×800, 22.2 s, real screen capture: Home → Product Launch → cover
  picker (Vault images + Auto-generate) → block drag on a nested list → Smart pick → Apply.

Honesty note: `listing-auto-emoji.png` and the Smart pick part of `demo.gif` were shot
against a local demo endpoint that returns a fixed candidate list — the interface, request
and result state are real, but no real model produced those picks. The feature itself is
off by default and uses the user's own endpoint and key (see README). Cover picker shots
and the composed covers are rendered locally from real vault images (Unsplash License,
sources in `dev-vault/Covers/SOURCES.md`).
