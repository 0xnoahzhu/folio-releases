# Folio is the app. Filio is its agent.

Folio keeps your personal accounts in plain-text
[Beancount](https://beancount.github.io/) files. Filio, the little bean on the
chat box, does the bookkeeping.

![The Folio dashboard](docs/screenshots/dashboard.png)

## Features

- **Type it or drop it in.** Filio drafts entries from a sentence, a bank
  export, a PDF or a receipt photo.
- **Checked before it's written.** Every change passes `bean-check` and becomes
  a git commit you can undo.
- **A subscription calendar.** See what is charged on which day, what is still to
  pay this month, and how long a prepaid balance lasts.
- **Filio learns your habits** and asks only about what's new.
- **Filio remembers** your accounts, people and preferences.
- **Private by design.** Names, addresses and account numbers are hidden
  before text reaches a model; amounts and dates are not, because Filio needs
  them. Your ledger stays in your folder.
- **Any model:** Anthropic, OpenAI, Azure OpenAI or any OpenAI-compatible
  server, including one on your Mac. Or run Filio on agy, Google's Antigravity
  CLI, or on Codex, OpenAI's CLI, with the account and quota you already have.
- **Also:** dashboards, accounts, saved queries, voice input, a PIN lock and
  [Fava](https://beancount.github.io/fava/) in its own window, as an optional
  download.

| Chat | Review |
|---|---|
| ![Filio drafting a lunch entry next to the Accounts view](docs/screenshots/chat.png) | ![The change waiting in Review, with its commit message](docs/screenshots/review.png) |
| **Drafts in place** | **Dark mode** |
| ![The drafted entry shown among the month's transactions](docs/screenshots/transactions.png) | ![The dashboard in dark mode](docs/screenshots/dashboard-dark.png) |

Screenshots use made-up data.

## Download

[Folio for Mac](https://github.com/0xnoahzhu/folio-releases/releases/latest),
Apple silicon, macOS 26 or later.

[Move to another Mac](docs/move-to-another-mac.md) ·
[Uninstall](docs/uninstall.md) · [License](docs/license.md)

© 2026 Noah Zhu. Free to download and use.
