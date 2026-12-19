# DuckMath

DuckMath is a browser-based collection of games and study tools. You can use the hosted site without installing anything, or make a free GitHub Pages copy of this repository using only a web browser — a Chromebook is enough.

## Play now

**[Open DuckMath on GitHub Pages](https://itsnotjair.github.io/paper-games/)**

No download, terminal, or local development setup is needed to use the hosted site. Open the link in a modern browser such as Chrome, then browse the game library or choose a study tool.

## What you can do

- Browse and launch games from the library.
- Use the study/flashcard tools, including Learn, Write, Test, and Match.
- Explore profiles, streaks, leaderboards, and other available site features.
- Adjust preferences such as Tab Cloak and Scroll Feed in Settings.
- Use the available launch options, including About:Blank and Blob Mode, where supported by your browser.

The site and its available features can change over time. Some games or features may be unavailable on a particular network, browser, or device.

## Put your own free copy online (Chromebook-friendly)

This project is already set up for GitHub Pages. You do **not** need to install Git, Node.js, or any other developer tools. Use the GitHub website:

1. **Sign in to GitHub** or create a free account at [github.com](https://github.com/).
2. Open the [paper-games repository](https://github.com/itsnotjair/paper-games) and select **Fork** near the top-right. Create a fork under your account. Keep it **Public** to use GitHub Pages for free on GitHub Free.
3. In your new fork, open **Settings** → **Pages**. Under **Build and deployment**, set **Source** to **GitHub Actions**. If GitHub asks whether to enable Actions, enable them for the fork.
4. Open the **Actions** tab. If asked, allow/enable the repository workflows. Choose **Deploy static content to Pages** and click **Run workflow** → **Run workflow**. If there is no Run workflow option, make a small browser-based change on the `main` branch (for example, edit this README with the pencil button and commit it); that starts the deployment workflow.
5. Wait for the run to finish with a green check mark. Open **Settings** → **Pages** again and follow the published-site link. It will usually look like `https://YOUR-GITHUB-NAME.github.io/paper-games/`.

That is it: GitHub Actions publishes the files in the repository automatically. Later changes committed to `main` publish automatically too. The first deployment can take a few minutes.

### If something does not work

- **No site link yet?** Check the **Actions** tab and wait for “Deploy static content to Pages” to finish successfully. Open the failed run for its error message.
- **Pages says it cannot deploy?** In **Settings** → **Pages**, make sure the source is **GitHub Actions**. Confirm the fork is public if you are using GitHub Free.
- **Games or account features do not load?** This site uses external services and game hosts, so a school or workplace network, browser privacy setting, or an external service outage may block some features. Try a supported browser/network and follow your school or organization's rules.

## What the free setup includes (and does not)

GitHub Pages hosts the static website files for free for public repositories on GitHub Free. The app also connects to external services for some data, sign-in, fonts, analytics, ads, and game files. Forking this repository does **not** create your own copy of those services or their databases, and it does not make every game asset part of this repository. Some features may therefore continue to depend on the services configured by the project and may not behave as an independent, self-hosted app.

No API key or secret needs to be added to GitHub Pages for the supplied static deployment workflow. Do not put private passwords, tokens, or other secrets in this repository.

## For contributors

The deployed site is a static single-page app in [`index.html`](index.html); there is no build step in the Pages workflow. The workflow in [`.github/workflows/static.yml`](.github/workflows/static.yml) uploads the repository root and deploys it when changes are pushed to `main` (or when manually run from Actions). You can edit files in the GitHub web editor, but changing the application itself requires familiarity with HTML/JavaScript and the app's existing integrations.

Before adding or redistributing game files, artwork, or other third-party material, make sure you have permission to do so. The repository's [`LICENSE`](LICENSE) covers the project code as described there; it does not automatically grant rights to third-party games, services, or assets.
