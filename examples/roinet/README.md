# Example: Roinet Developer Scorecard

A real run of the skill on 25 Dec 2026, on the develop branch of nine repos (only merged work counts):
- **Insurance platform:** the parent repo and its server, app and ai-chatbot submodules
- **Connectors:** an insurer connector service
- **AMS:** an agency management system
- **Travel:** a travel-booking platform (flights, trains, hotels, buses, visas, payments), split into 14 submodule repos on 1 Dec and counted as one
- **Payout calculator:** a payout calculator service, read through the GitHub API
- **Login:** an identity provider, read through the GitHub API without cloning

Developer names are replaced by their rank (Developer 1 is ranked first). Scores, features and line counts are as computed.

- **[Live demo](https://slasher190.github.io/engineering-scorecard/examples/roinet/report.html)**: the full report, hosted on GitHub Pages.
- [`report.html`](report.html): the same report as a file. Download it and open it in any browser.
- [`screenshots/overview.png`](screenshots/overview.png): podium, overall scores split by parameter, and code per repo.
- [`screenshots/features.png`](screenshots/features.png): the 43 rated features, scored out of 100.

![Overview](screenshots/overview.png)

![Feature ranking](screenshots/features.png)
