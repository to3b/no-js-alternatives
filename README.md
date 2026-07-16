# Awesome No-JS Alternatives

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Link check](https://github.com/to3b/no-js-alternatives/actions/workflows/links.yml/badge.svg)](https://github.com/to3b/no-js-alternatives/actions/workflows/links.yml)

A curated list of open-source web frontends whose **core browsing experience works with JavaScript disabled**.

> Last reviewed: **16 July 2026**

This list is intentionally strict. A project is not included in the main list merely because it is private, lightweight, self-hostable, or uses less JavaScript than the original service.

## Contents

- [Labels](#labels)
- [Search](#search)
- [Social and discussion](#social-and-discussion)
- [Video](#video)
- [Review queue](#review-queue)
- [Retired or excluded](#retired-or-excluded)
- [Contributing](#contributing)

## Labels

- **No JS** — Core functionality works without loading client-side JavaScript.
- **JS optional** — Core functionality works without JavaScript, but optional enhancements may use it.
- **Limited** — The project works, but upstream restrictions or instance availability materially affect it.

## Search

- [SearXNG](https://github.com/searxng/searxng) — Privacy-respecting metasearch engine that aggregates results from multiple search services. **JS optional** · **Active** · [Public instances](https://searx.space/) · Self-hostable

## Social and discussion

- [Nitter](https://github.com/zedeus/nitter) — Alternative frontend for X/Twitter focused on privacy and performance. **No JS** · **Limited** — instance operators must provide account session tokens · [Instance information](https://github.com/zedeus/nitter/wiki/Instances) · Self-hostable
- [Redlib](https://github.com/redlib-org/redlib) — Private alternative frontend for Reddit. **No JS** · **Active** · [Public instances](https://github.com/redlib-org/redlib-instances/blob/main/instances.md) · Self-hostable

## Video

- [Invidious](https://github.com/iv-org/invidious) — Open-source alternative frontend for YouTube. **No JS** · **Active** · [Public instances](https://instances.invidious.io/) · Self-hostable

## Review queue

These projects are plausible additions, but should not return to the main list until their no-JavaScript behaviour, maintenance status, and instance availability have been checked in 2026.

| Project | Alternative to | What needs verification |
| --- | --- | --- |
| [ProxiTok](https://github.com/pablouser1/ProxiTok) | TikTok | Confirm that all core browsing paths still work with JavaScript disabled and check current instance health. |
| [Rimgo](https://codeberg.org/video-prize-ranch/rimgo) | Imgur | Confirm current maintenance status and test representative public instances without JavaScript. |
| [Scribe](https://sr.ht/~edwardloveall/scribe/) | Medium | Confirm current maintenance status, article compatibility, and public instance availability. |
| [SimplyTranslate](https://git.sr.ht/~metalune/simplytranslate_web) | Translation services | Confirm the maintained upstream repository and test translation flows without JavaScript. |
| [Wikiless](https://codeberg.org/orenom/wikiless) | Wikipedia | Confirm current maintenance status and working public instances. |

## Retired or excluded

- [Whoogle Search](https://github.com/benbusby/whoogle-search) — **Retired.** Upstream announced its final release on 14 April 2026 after Google blocking made its normal approach unreliable.
- [Piped](https://github.com/TeamPiped/Piped) — **Excluded from the strict list.** It is a privacy-friendly YouTube frontend, but its standard web client is JavaScript-based.
- Teddit — **Not currently recommended.** Redlib is the better-maintained Reddit entry; Teddit can return after a fresh maintenance and functionality review.
- Empty headings for Facebook, Instagram, LinkedIn, Spotify, Twitch, Discord, and similar services were removed. Projects should be added when a verified alternative exists rather than keeping permanent placeholders.

## Inclusion criteria

A main-list entry must:

1. Be open source and link to its canonical source repository.
2. Keep its core browsing or reading function usable with JavaScript disabled.
3. Be maintained, or be clearly marked **Limited** with a practical reason.
4. Provide self-hosting instructions or documented public instances.
5. Avoid ads and third-party tracking in its normal frontend.
6. Be tested recently enough that the listing is useful rather than historical.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Include evidence for no-JavaScript operation, maintenance status, licence, and instance availability.

A project can be useful without qualifying for this list. The strict scope is what keeps the list trustworthy.
