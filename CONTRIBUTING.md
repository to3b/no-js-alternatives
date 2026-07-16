# Contributing

Contributions are welcome. This repository uses a strict definition of a no-JavaScript alternative so that every main-list entry is useful to people who intentionally disable JavaScript.

## Before proposing a project

Test the project with JavaScript disabled and confirm that its core purpose still works. For example, a Reddit frontend should allow browsing communities, posts, comments, and pagination; a video frontend should allow finding and watching videos.

A proposed project should have:

- A canonical open-source repository
- A clear licence
- Recent maintenance activity, or a documented reason for a **Limited** label
- Self-hosting documentation or a maintained public-instance list
- No third-party advertising or tracking in the normal frontend
- Evidence that core functionality works without JavaScript

## Pull-request format

Add one project per pull request where practical. Use this format:

```markdown
- [Project](https://source.example/project) — One-sentence description. **No JS** · **Active** · [Public instances](https://example.com/instances) · Self-hostable
```

Include the following in the pull-request description:

- Original service or app being replaced
- Date tested
- Browser used for testing
- How JavaScript was disabled
- Core paths tested
- Source repository and licence
- Latest meaningful maintenance activity
- Public-instance documentation, where available

## Status labels

- **No JS** — Core functionality works without client-side JavaScript.
- **JS optional** — Core functionality works without JavaScript, with optional enhancements when enabled.
- **Limited** — Upstream restrictions, authentication requirements, or unreliable instances materially affect normal use.

## Removal and review

An entry may be moved to the review queue or retired when:

- Its source repository is archived or abandoned
- Core functionality stops working without JavaScript
- Public instances disappear and self-hosting is no longer practical
- The upstream service blocks the frontend's operating method
- Its canonical repository or licence can no longer be identified

Corrections and removals are as valuable as additions.
