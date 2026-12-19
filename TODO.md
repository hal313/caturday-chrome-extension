# TODO

## Features

- **Save or share a cat.** Buttons in the popup to copy the image's link, download it or open it in a new tab.
- **Favourites.** Keep a list of cats you liked and browse them again.
- **Back button.** Return to the previous cat after pressing "Moar Caturday!" too soon.
- **Both kinds of cat.** "Animated cats only" shows either GIFs or still photos. Add a choice that mixes the two.
- **Dark mode.** Follow the system's colour scheme in the popup and on the options page.
- **Export and import settings**, and show the version on the options page, as the other extensions do.
- **More languages.** Only the name and description are in `app/_locales`. Move the popup and options page text there too.

## Housekeeping

- Unit tests for `app/scripts/settings.js` and `app/scripts/popup.js`, using a mock of the `chrome.*` APIs and `fetch`. There are no tests yet.
- A GitHub Actions workflow that runs `npm run lint` (and the tests, once there are some) on every push.
- Fix `ext/scripts/release.sh`: it carries on when a step fails, runs `npm run build` rather than `npm run release` (so it makes no ZIP), and pushes every branch and tag without asking.
- Match the other extensions' layout: `app/` to `src/`, `appstore-assets/` to `store-assets/`, `scripts/` to `ext/scripts/`, and a `CLAUDE.md`.
- Remove the david-dm.org badges from the README; that service has shut down.
- Decide what to do with the old remote branches: `feature/include-pets-api` (2020), `feature/migrate-to-typescript` (2016) and the `dependabot/*` ones.



- [ ] Integrate with the PetAPI to show pics of local, adoptable pets