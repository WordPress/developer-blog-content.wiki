From various contributors we heard the question: How can writers be informed about updates from other projects, i.e. Playground or Create Block Theme etc.? The project owner should add a comment to the respective issue. The problem is: how do project owners know that a new issue/post is in the works?

Each *What's new for Developers* post gets its own issue on the repo, labeled **Monthly Roundup**. Two GitHub Actions workflows coordinate to keep contributors informed:

![Example of notification](https://developer.wordpress.org/news/files/2024/01/Screenshot-2024-01-10-at-13.09.05.png)

## How it works

### 1. Issue auto-creation + heads-up — [`create-roundup-issue.yml`](https://github.com/WordPress/developer-blog-content/blob/trunk/.github/workflows/create-roundup-issue.yml)

When the current Monthly Roundup issue is **closed as completed**, this workflow:

1. Creates the next month's issue with the `Monthly Roundup` label.
2. Posts a comment pinging the editors (`@justintadlock @bph`) to update the **Google Doc** link and assign an **Author**.
3. Posts the **heads-up comment** pinging the recipients list so project owners know a new roundup is open for contributions.

> **Why the heads-up lives here and not in `label-notifier.yml`:** GitHub Actions does not chain workflows triggered by `GITHUB_TOKEN`. When the bot creates the new issue and applies the `Monthly Roundup` label, the `labeled` event is suppressed, so `label-notifier.yml` never fires for auto-created issues. Posting the comment inline from `create-roundup-issue.yml` avoids that limitation.

### 2. Label fallback + 20-day reminder — [`label-notifier.yml`](https://github.com/WordPress/developer-blog-content/blob/trunk/.github/workflows/label-notifier.yml)

This workflow has two jobs:

- **`initial-notification`** — fallback for off-cycle or manually-created roundup issues. Posts the same heads-up comment when a human applies the `Monthly Roundup` label. For the normal monthly cycle this is not used (see note above).
- **`followup-notification`** — runs daily on a schedule and posts a reminder comment when the open Monthly Roundup issue is **20 days old**, so contributors are nudged before the 5th-of-the-month publication deadline.

## Recipients

The current recipients pinged in the heads-up and reminder comments are:

- @bph — Birgit Pauli-Haack
- @adamziel — Adam Zielinski
- @jonathanbossenger — Jonathan Bossenger
- @alexapeduzzi — Alexa Peduzzi
- @fellyph — Fellyph Cintra

The list is defined as a workflow-level `RECIPIENTS` env var in **both** workflow files. **Keep them in sync** when adding or removing names.

To add or remove a subscriber, either ping @bph in WP Slack or open a PR updating the `RECIPIENTS` env in both [`create-roundup-issue.yml`](https://github.com/WordPress/developer-blog-content/blob/trunk/.github/workflows/create-roundup-issue.yml) and [`label-notifier.yml`](https://github.com/WordPress/developer-blog-content/blob/trunk/.github/workflows/label-notifier.yml).

## Files

- [`.github/workflows/create-roundup-issue.yml`](https://github.com/WordPress/developer-blog-content/blob/trunk/.github/workflows/create-roundup-issue.yml) — auto-creates the next issue and posts the heads-up comment.
- [`.github/workflows/label-notifier.yml`](https://github.com/WordPress/developer-blog-content/blob/trunk/.github/workflows/label-notifier.yml) — fallback notification on manual labeling, plus the 20-day reminder.
