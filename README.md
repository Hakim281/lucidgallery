# Private photo gallery

Only someone with the passcode can see, add, edit or delete photographs. It starts empty.

## Tailor it

- `src/site.js`: name, headline, intro, about text and section names
- `src/style.css`: colours and fonts
- `index.html`: browser tab title

## Put it online

1. Push this folder to a new private GitHub repository for this client.
2. In Netlify: Add new project, Import an existing project, choose that repository.
3. Add the environment variable `OWNER_PASSCODE` (at least 8 characters, new for each client).
4. Deploy. If you change the passcode, deploy again.

Whoever controls the Netlify account can reach the stored photos, so tell the client who that is.

## Run locally

    pnpm install
    OWNER_PASSCODE=local-test-pass pnpm dev
