# Butler 2.0 contributor roadmap

Help someone save an item on one device and reliably find it on another. These are open work proposals. Check the linked issue for current status before starting.

## Beginner

- [Document an Android share-to-search walkthrough](https://github.com/Anasabubakar/Butler-2.0/issues/100) · [docs/android.md](docs/android.md)
- [Write a Docker first-run troubleshooting table](https://github.com/Anasabubakar/Butler-2.0/issues/101) · [docs/self-hosting.md](docs/self-hosting.md)
- [Explain which device handles each Butler action](https://github.com/Anasabubakar/Butler-2.0/issues/102) · [docs/platforms.md](docs/platforms.md)
- [Add link parsing examples for trailing punctuation](https://github.com/Anasabubakar/Butler-2.0/issues/103) · [tests/links.test.ts](tests/links.test.ts)

## Intermediate

- [Test share handling with Unicode titles](https://github.com/Anasabubakar/Butler-2.0/issues/104) · [tests/share.test.ts](tests/share.test.ts)
- [Exercise recall when no item matches](https://github.com/Anasabubakar/Butler-2.0/issues/105) · [tests/recall.test.ts](tests/recall.test.ts)
- [Add a small-screen keyboard navigation pass](https://github.com/Anasabubakar/Butler-2.0/issues/106) · [web](web)
- [Verify backup and restore with a synthetic library](https://github.com/Anasabubakar/Butler-2.0/issues/107) · [tests/backup.test.ts](tests/backup.test.ts)

## Advanced

- [Cover the offline to online transition for a saved item](https://github.com/Anasabubakar/Butler-2.0/issues/108) · [tests/inbox-local.test.ts](tests/inbox-local.test.ts)
- [Make repeated transfer delivery safe to retry](https://github.com/Anasabubakar/Butler-2.0/issues/109) · [tests/transfers.test.ts](tests/transfers.test.ts)

## How changes ship

CI runs server, desktop, Docker, web and Android checks. Main has an existing deployment workflow. Check the changelog and version before starting the separate release workflow.

[Contributing](CONTRIBUTING.md) · [Release history](https://github.com/Anasabubakar/Butler-2.0/releases) · [Current work](https://github.com/Anasabubakar/Butler-2.0/issues)
