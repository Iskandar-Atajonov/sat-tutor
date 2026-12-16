# SAT Tutor

- `index.html` is the whole site. Double-click it to open it.
- `api/mentor.js` connects the AI mentor when the site is on Vercel.

## Put it online with the AI mentor

1. Get an API key at https://console.anthropic.com (it is paid, so also set a monthly spending limit there).
2. Upload this folder to a GitHub repository. Keep the `api` folder next to `index.html`.
3. On https://vercel.com choose **Add New > Project** and import that repository. No build settings are needed.
4. In the project, open **Settings > Environment Variables** and add:
   - Name: `ANTHROPIC_API_KEY`
   - Value: your key
5. Open **Deployments** and press **Redeploy**.
6. For your own domain: **Settings > Domains**.

Never paste the key into `index.html`. Anyone who opens the site could read it there.

## Notes

- Without a key, everything else works. The mentor shows the built-in explanations, a daily mission and a basic weekly report.
- The default model is `claude-haiku-5-5`. To use another one, add an environment variable named `MENTOR_MODEL`.
- Progress is saved in the visitor's browser. A new domain starts with empty progress.
