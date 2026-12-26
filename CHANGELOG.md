# Changelog

## 2026.12.26

### What Changed
- **Better answers to common questions:** changing the theme (it sent people to ATT's Themer page, which applies no themes, and to a `GTK_THEME` line that is gone
  since v26.11.01), Steam (Gaming Tweak Tool), a dock (Plank), encryption during the install (off until Calamares Tweak Tool turns it on), and the black screen
  after the December update on laptops with two graphics chips.
- KiroTux MATE is in the list of KiroTux editions, the 22nd: MATE with its own apps, nine layouts, on X11.

### Technical Details
- Table row and the two sentences that name the full desktops.

### Files Modified
- `knowledge/` (howto, troubleshooting, install, att, apps, tools, desktops, architecture; faq from the website)
- `knowledge/kirotux.md`, `CHANGELOG.md`

## 2026.12.25

### What Changed
- KiroTux is no longer described as Wayland only: all 21 editions are listed, with X11 or Wayland and a link to their page.
- The desktops in ATT are right again: 16 on the Desktop page (Xmonad was missing) and 13 on the Wayland page. The Wayland list no longer offers plain Hyprland and Ohmyniri, which are retired; Caelestia and Impasto are added.
- Six newer `kiro-*` commands are explained, among them the check of AUR packages before paru or yay builds them.

### Technical Details
- `build/check-knowledge.py` reported 21 differences; it now reports none. It only counts the Wayland desktops, so the two wrong names were found by comparing with ATT's own list.

### Files Modified
- `CLAUDE.md`, `knowledge/kirotux.md`, `knowledge/architecture.md`, `knowledge/desktops.md`, `knowledge/wayland.md`, `knowledge/tools.md`, `CHANGELOG.md`

## 2026.12.23

### What Changed
- The video list no longer offers 49 YouTube Shorts: they were deleted from the channel, so their links were dead.
- 7 Kiro Atelier videos that are now private are out of the list too.
- The video sync skips videos that are not public, so a private one can't come back as a dead link.

### Technical Details
- Removed from `build/videos-data.json`; `knowledge/videos.md` regenerated with the render step of `build/sync-videos.py`.
  The sync only adds videos, so a deleted video has to be taken out of the JSON by hand.
- `fetch_new()` reads each upload's privacy status; the cursor stays below the oldest skipped video, so it is added once it goes public.

### Files Modified
- `build/sync-videos.py`, `build/videos-data.json`, `knowledge/videos.md`, `CHANGELOG.md`

## 2026.12.03

### What Changed
- The Wayland answers no longer offer Hyprland Noctura: kiro-hyprland-noctura is retired (never an official edition; packages and repos deleted). The edition count is now 13.

### Technical Details
- `knowledge/wayland.md` (count, edition list, shell-conflict line) and `knowledge/howto.md` (shell-conflict
  line). `knowledge/videos.md` keeps the KIRO 154 video entry: it is a published video.

### Files Modified
- `knowledge/wayland.md`, `knowledge/howto.md`

## 2026.11.09

### Full knowledge review: the pack matches Kiro as it ships today

**What Changed.** The knowledge pack was five months stale and gave wrong answers on kernels, desktops and NVIDIA. Every topic file was re-audited against the current ISO, installer, ArchLinux Tweak Tool, kiro-system-files and the website, and rewritten:

- **Kernels**: no more fixed "linux-cachyos + linux-zen". Every ISO ships a default and a fallback kernel, the pair rotates per release, and the assistant now asks (`uname -r`, boot menu, release notes) instead of naming one.
- **Desktops**: the ISO ships XFCE + ohmychadwm (plus a Plasma ISO); the other 27 environments come through ATT (15 on Desktop, 14 on Desktop - Wayland). The old "editioned ISOs" story is gone.
- **Install and troubleshooting**: the current boot-menu entries, kiro-hwd instead of chwd, Secure Boot first, file systems, swap, encryption, systemd-boot vs GRUB, installed-system NVIDIA recovery.
- **Packages**: cachyos and multilib are present but off after install; signing and the non-Kiro nemesis_repo setup follow the website.
- **ATT**: all 35 pages, with the Firewall under Network and snapshots on the Btrfs page.
- **New files**: `apps.md` (every user-facing Kiro app and how to launch it), `tools.md` (the kiro-* first-aid commands), `wayland.md` (X11 default, Wayland optional), `kirotux.md` (the seven KiroTux editions, donations, KiroTux Drive, Kiro Atelier), `howto.md` (step-by-step recipes with ATT button labels in all 13 translations), `faq.md` (the website FAQ).
- **CLAUDE.md**: the kernel rule, an X11-or-Wayland question, KiroTux donation wording, and a pointer to the recipes.

**Technical Details.** Facts were gathered read-only from the source repos and cited per line before writing. `howto.md` labels are read from ATT's `.po` files and never translated by hand. `build/sync-knowledge.sh` (a stub that was never implemented) is replaced by `build/check-knowledge.py`, a drift check that compares the pack with the source repos (kernel pair, boot entries, ATT desktop/Wayland/kernel counts, every kiro-* command, KiroTux editions, FAQ questions) and exits 1 on drift, and `build/sync-faq.py`, which regenerates `faq.md` from the website. Both take their source paths from environment variables, so no personal path enters this public repo. kiro-xlibre-swap is deliberately left out of the pack.

**Files Modified.**
- `CLAUDE.md`, `README.md`
- `knowledge/architecture.md`, `att.md`, `desktops.md`, `install.md`, `kernels.md`, `packages.md`, `troubleshooting.md`
- `knowledge/apps.md`, `faq.md`, `howto.md`, `kirotux.md`, `tools.md`, `wayland.md` (new)
- `build/check-knowledge.py`, `build/sync-faq.py` (new); `build/sync-knowledge.sh` (removed)

## 2026.10.31

### Menu entry in Hungarian and Romanian, aligned with the glossary

**What Changed.** The menu entry gains Hungarian and Romanian, so it now covers all 13 languages of the Kiro apps (plus Portuguese, Ukrainian and Czech). The descriptions use a colon instead of a long dash, and the Spanish one uses tú, like every other Kiro app. Nothing in the assistant forces English: Claude answers in the language the user writes in.

**Technical Details.** French keeps a no-break space before the colon, Japanese uses the full-width colon, and Chinese keeps its own dash (——). `desktop-file-validate` passes.

**Files Modified.**
- `usr/share/applications/kiro-assistant.desktop`

## 2026.10.01

### archlinux-logout-gtk4 is now archlinux-logout

**What Changed.** The logout app's package and repo names carried a GTK version suffix that says nothing to users. Everything it installs was already named `archlinux-logout`, so only the package name and the references to it change.

**Technical Details.** Knowledge base updated. Video titles stay as published.

**Files Modified.**
- `knowledge/architecture.md`

## 2026.09.28

### What Changed
- Added `ruff.toml` pinning ruff to the classic rule set. ruff 0.16 widened its implicit rules, so the
  global pre-commit hook started rejecting commits over untouched code (BLE001, PLW1510, I001, ...).

### Technical Details
- Same file as archlinux-tweak-tool: `line-length = 120`, `select = ["E4", "E7", "E9", "F"]`, `E402`
  ignored for `gi.require_version()`. `ruff check .` passes with no code changes.

### Files Modified
- `ruff.toml` (new)

## 2026.06.15

### Desktop entry: localize Comment + GenericName
- Added a translated `Comment` and a new `GenericName` ("AI Help Assistant") in 14 languages
  (de, fr, nl, es, it, pt_BR, pt, ru, pl, uk, zh_CN, ja, tr, cs). Brand `Name` and technical
  `Keywords` stay English. `usr/share/applications/kiro-assistant.desktop`; `desktop-file-validate` clean.

### What Changed

- The assistant now always renders the YouTube channel as a clickable markdown
  link in its answers (browse, topic-search, and community/off-topic pointers),
  never a bare URL — same for individual video links.
- Added **topic playlists** to the knowledge pack. The assistant can now hand a
  user a whole topic playlist (Btrfs, Nvidia, kernels, a window manager, ATT,
  pure-Arch install, …) for a deep dive, on top of the individual videos. It
  follows a tiered serve order: KIRO videos → kiro videos → tier-3 topic
  playlists, falling back to a channel search only when all three miss.
- Added the **ArcoLinux archive as a Tier 3 written knowledge layer**
  (`knowledge/archive/`, 941 preserved arcolinux.com / arcolinuxd.com pages).
  The assistant grounds answers in strict precedence: Tier 1–2 (current curated
  knowledge + KIRO/kiro videos) always win; the archive is a historical fallback
  used only when nothing current matches, and never overrides current facts. The
  two Tier-3 sources — the written archive and the video playlists — complement
  each other, so a Tier-3 answer pairs the archived article with the matching
  topic playlist.

### Technical Details

- Added a "Always make the YouTube channel a clickable link" rule to the
  "How to answer" section of `CLAUDE.md`, with the canonical channel and
  topic-search link forms.
- New generator `build/sync-playlists.py` renders `knowledge/playlists.md` from
  a **curated** `build/playlists.json` (81 playlists), refreshing each
  playlist's live title/video-count from the YouTube Data API (same
  `~/.config/kiro-youtube` OAuth as `sync-videos.py`). Unlike videos, playlists
  are curated, not auto-discovered — the channel has 700+, so only a
  topic-relevant slice ships. Curated down from 707: excluded other-distro,
  icon-theme, and distro-spin playlists (kept pure-Arch install, archinstall and
  Archiso under an Installation category); relabeled the survivors by topic
  (dropping the "ArcoLinux" brand); grouped into 10 tier-3 categories plus a
  Kiro series section. ATT-specific playlists are kept regardless of which
  Arch-based distro they were filmed on.
- Rewrote the "Point to video tutorials" rule in `CLAUDE.md` as an explicit
  three-tier order pointing at both `videos.md` and `playlists.md`, added a
  "tool videos cross distros" rule, and extended the "never claim a video is
  missing" grep to cover `playlists.md` too.
- `up.sh` gained an optional `build/sync-playlists.py` hook beside the existing
  `sync-videos.py` one (inert in other repos). README updated to document both
  generators and the curated `playlists.json`.
- New `build/sync-archive.sh` copies the preserved archive into
  `knowledge/archive/` from `$ARCOLINUX_ARCHIVE_DIR` (rsync mirror, keeps the
  hand-written tier `README.md`). Maintainer-only and inert when the var is
  unset — no personal path is baked into this public repo. Source of truth is
  the separate `arcolinux-archive` repo. Rewrote the `CLAUDE.md` grounding rule
  into the explicit Tier 1–2 / Tier 3 precedence, extended the "never claim
  missing" grep to `knowledge/archive/`, and added a third `up.sh` hook.

### Files Modified

- `CLAUDE.md`
- `build/sync-playlists.py` (new)
- `build/playlists.json` (new)
- `knowledge/playlists.md` (new, generated)
- `build/sync-archive.sh` (new)
- `knowledge/archive/` (new — 941 pages + tier README, generated/synced)
- `up.sh`
- `README.md`

## 2026.06.14

### What Changed

- Initial scaffold of the Kiro Assistant: a bring-your-own-key AI helper for
  Kiro users, grounded in a curated knowledge base.

### Technical Details

- Root `CLAUDE.md` holds the assistant's instructions and auto-loads in Claude
  Code; it doubles as the repo's project instructions (no second CLAUDE.md).
- `knowledge/` — all files filled in with grounded content (no fabrication;
  every fact verified against the public source repos): `architecture.md`,
  `install.md`, `packages.md`, `att.md`, `troubleshooting.md`, `kernels.md`,
  plus `desktops.md`. Sources include the production `kiro-iso` profile
  (packages, pacman.conf, bootloader entries), `kiro-calamares-config`,
  `nemesis_repo`, `kiro-system-files`, and ATT's `gui.py` page registrations.
- `knowledge/desktops.md` filled in for real from the production `kiro-iso`
  package list and the editions build config: editions model, default
  `xfce ohmychadwm` ISO, the six full-desktop editions, the seven tiling WMs,
  config locations, and the per-environment keybindings cheatsheets.
- Added packaging: `usr/bin/kiro-assistant` launcher (reads the shipped pack in
  place from `/usr/share/kiro-assistant` and runs `claude` there),
  `usr/share/applications/kiro-assistant.desktop`, and GPL3 `LICENSE`.
- Local test PKGBUILD recipe created at
  `~/KIRO-PKG-BUILD-APPS/kiro-assistant/` (builds from the working tree; depends
  on `claude-code`). First test package built: `kiro-assistant-26.06-01-any`.
- Added `knowledge/videos.md` — a video-tutorial index generated from a scan of
  the @ErikDubois YouTube channel (5,825 uploads). Sections: website "start
  here" videos (27), the numbered KIRO series (102), older Kiro videos (60), a
  note that older/ArcoLinux-era videos still apply (same apps), and a
  search-the-channel redirect. ArcoLinux videos (4,253) intentionally excluded
  from the lists. CLAUDE.md updated with a rule to point users at these videos.
- Added `build/sync-videos.py` — the maintainer tool that regenerates
  `videos.md` for the weekly push. Incremental and additive: it fetches the
  channel newest-first and stops at the first already-captured video, so it
  only adds newly published videos and leaves existing entries alone. State is
  kept in the committed `build/videos-data.json` (public data only); the
  website set refreshes when `KIRO_WEBSITE_DIR` is set. No personal paths
  (repo-relative output, `~/.config/kiro-youtube` creds, env-var website dir).
- Prepared nemesis_repo delivery: PKGBUILD switched from the local-test variant
  to the production **git-source** variant (`git+https://github.com/kirodubes/kiro-assistant`,
  `makedepends=git`); added canonical `up.sh` + `setup.sh` to the source repo;
  registered `flow-kiro-assistant` in the flow generator manifest and
  regenerated it. Remaining gated step: create/push the public GitHub repo
  before the flow can build in chroot.
- Wired `build/sync-videos.py` into the push: the canonical `up.sh` template
  gained an optional `build/sync-videos.py` hook (runs before commit if the
  script is present), so `up.sh` — and therefore `flow-kiro-assistant` — now
  refreshes `videos.md` with newly published videos on every run. The repo's
  `up.sh` is identical to canonical again (no divergence). Runs without
  `KIRO_WEBSITE_DIR` by default (public script — no baked path), keeping the
  cached website set.
- Validated the incremental video sync live: after two new uploads (KIRO 101 —
  signed packages, KIRO 102 — MintStick USB writer), `sync-videos.py` fetched
  exactly those two (stopped at the cursor, no full rescan), classified them
  into the KIRO series, regenerated `videos.md`, and advanced the cursor. Index
  now at 164 videos.
- Added per-video **summaries** to the video index so the assistant can match a
  user's question against real content, not just the (terse, numbered) title.
  `sync-videos.py` now backfills a short, footer-free summary for any video
  one — the description rides along in the `videos.list` snippet (~1 quota unit
  per 50 videos), so it's cheap. `summarize()` first skips the leading boilerplate
  Erik's descriptions open with (a "Membership is live" line and/or a bare URL),
  then collects the body and stops at the standing upload footer ("Kiro — Arch
  Linux, built right" header, Support block, About/links, separator/hashtag
  lines), capped at 280 chars. The backfill retries any video whose summary is
  empty, so a description edited later self-heals on the next run. Result:
  164/168 videos summarized; the 4 empties are genuinely body-less (footer-only)
  descriptions. Summaries render inline after each link in `videos.md`.
- `build/sync-knowledge.sh` stubbed following the canonical bash template.
- Surfaced Kiro Assistant in the XFCE **Kiro** applications-menu folder: tagged
  `kiro-assistant.desktop` with `Categories=...;X-Kiro;` so garcon includes it
  in the Kiro folder (kept `Utility;System;` so it still shows in its normal
  categories). The matching `<Layout>` entry lives in `kiro-dot-files`'
  `kiro.menu`.
- README "For maintainers" gained a standing reminder: on every knowledge-base
  update, re-check the website FAQ (canonical public Q&A, mirrored in
  `Kiro-HQ/FAQ.md`) for newly added questions and fold them in, watching for
  contradictions between the two sources (e.g. the USB-writer guidance — the
  website FAQ still lists Ventoy, which this pack deliberately does not
  recommend in favour of MintStick).
- Reworked the launcher's writable-state model. The original wrapper copied the
  whole pack into `~/.local/share/kiro-assistant` on every launch, which would
  silently overwrite any knowledge the assistant wrote into a shipped file on
  the next run. Verified empirically that Claude Code runs cleanly with cwd set
  to the read-only, root-owned `/usr/share/kiro-assistant` (loads the pack's
  `CLAUDE.md`, writes nothing to cwd — session state goes to `~/.claude`), so
  the copy was removed entirely. The launcher now reads the pack in place and
  only creates `~/.claude/kiro-assistant/` — a dedicated, persistent user
  knowledge layer that never collides with the pack and survives updates. The
  shipped `CLAUDE.md` gained a "Your memory" section telling the assistant to
  eager-load that folder at session start, write remembered notes there (never
  into the pack), prefer additive notes over overriding shipped facts so updates
  keep reaching the user, and treat it as the one folder to back up / carry to a
  new install.

### Files Modified

- `CLAUDE.md` (new)
- `README.md` (new)
- `CHANGELOG.md` (new)
- `knowledge/architecture.md` (new)
- `knowledge/install.md` (new)
- `knowledge/packages.md` (new)
- `knowledge/desktops.md` (new)
- `knowledge/kernels.md` (new)
- `knowledge/att.md` (new)
- `knowledge/troubleshooting.md` (new)
- `build/sync-knowledge.sh` (new)
- `usr/share/applications/kiro-assistant.desktop`
