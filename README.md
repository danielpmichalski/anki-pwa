# anki-pwa

A free, open-source, mobile-first web client for Anki, built as a Progressive Web App (PWA).

Review your Anki flashcards on any phone, iPhone included, straight from the browser.
Add it to your home screen and it feels like a native app, with no App Store and no one-off purchase.

> **Status:** early stage, nothing usable yet. The first milestone (MVP) is a minimal reviewer: sync, pick a deck, review cards, save your grades.

## Why

- AnkiMobile on iOS is a paid app. That price is fair, and it funds Anki's development, but it can stop students from trying Anki at all.
- AnkiWeb's study screen is very basic: no media handling and few of the options people know from the desktop app, AnkiDroid or AnkiMobile.
- A good PWA can give a near-native experience on every phone from a single codebase.

## Goals

- A clean, touch-friendly UI that feels familiar to AnkiDroid and AnkiMobile users, without copying their artwork or trademarks.
- Works with Anki sync servers: [anki-cloud](https://github.com/danielpmichalski/anki-cloud), a self-hosted Anki sync server, and other compatible servers.
- Your collection stays yours: no tracking, no lock-in. Everything syncs back to your regular Anki setup.
- Fully open source (AGPL-3.0).

### Non-goals (for now)

- Replacing Anki Desktop for heavy editing, add-ons or large-scale collection management.
- A full card browser.

## Roadmap

Work is planned in [GitHub milestones](https://github.com/danielpmichalski/anki-pwa/milestones).

1. **M1: MVP reviewer.** Connect to a sync server, sync, list decks with due counts, review cards (show question, show answer, Again / Hard / Good / Easy), save grades and sync them back. Installable on iOS and Android home screens.
2. **Later:** offline reviews, audio and images, adding and editing notes (including media), deck options, themes and more.

## Compatibility notes

A browser app can only talk to a sync server that allows it (CORS). anki-cloud will support this. For other self-hosted servers a small proxy may be needed. How the PWA talks to sync servers is being decided in the first milestone.

**AnkiWeb:** syncing with the official AnkiWeb is not planned and most likely will not be possible. AnkiWeb is provided only for the official Anki clients (Anki, AnkiMobile, AnkiDroid), and Anki's maintainers have said third-party clients are not supported. Use a self-hosted or compatible sync server instead.

## Contributing

Ideas, bug reports and pull requests are welcome. Please open an issue first for larger changes.

## License

[GNU Affero General Public License v3.0 or later](LICENSE) (AGPL-3.0-or-later), the same license as Anki itself.
If you run a modified version of this app as a public service, you must make your source code available to its users.

## Disclaimer

This is an independent community project. It is not affiliated with or endorsed by Ankitects Pty Ltd, the Anki project, AnkiDroid or AnkiMobile.
"Anki" is a trademark of Ankitects Pty Ltd.
