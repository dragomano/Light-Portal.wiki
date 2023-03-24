0. You can use [Crowdin](https://crowdin.com/project/light-portal) for that!

... or ...

1. Make sure [Node.js](https://nodejs.org/) installed on your system.
2. Copy `website` dir from the Light Portal repository.
3. Update `docusaurus.config.js` for your language:
    ```js
    i18n: {
        defaultLocale: 'en',
        locales: ['en', 'ru', 'fr'], // Add your language here
    },
    ```
4. Open console and enter into `website` dir.
5. Create `.json` files with base language strings (replace `--locale fr` with your language):
    ```bash
    npx docusaurus write-translations --config ./docusaurus.config.js --locale fr --override
    ```
6. Copy base language strings to your locale dir (replace `fr` with your locale):
    ```bash
    mkdir -p i18n/fr/docusaurus-plugin-content-docs/current
    ```
    ```bash
    cp -r docs/** i18n/fr/docusaurus-plugin-content-docs/current
    ```
7. Translate all `.json` and `.md` files in `i18n/<your_language>` dir. Do not translate values of `description` key in `.json` files — these just are notes for translators.
8. Build a test site with your locale:
    ```bash
    npx docusaurus build -- --locale fr
    ```
    ```bash
    npm run serve
    ```
9. Make a pull request with your updated `docusaurus.config.js` and `website/i18n/<your_language>` dir.
