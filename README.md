# Srinath Kamalakumar — Personal Profile Card

A responsive, single-page profile card for a software engineer. The page uses plain HTML, CSS, and JavaScript with no build step or external libraries.

## Features

- Displays the profile name, role, circular initials avatar, and technical skills.
- Adapts to desktop and mobile screens.
- Switches between light and dark themes. The first visit follows the system preference, and a manual choice is saved in `localStorage`.
- Copies the email address to the clipboard and shows a fading confirmation for two seconds.
- Opens GitHub and LinkedIn profiles in new tabs.
- Supports keyboard navigation with visible focus outlines and reduced-motion preferences.
- Shows public GitHub repository and follower counts, plus links to the three newest repositories with their descriptions and languages.
- Caches GitHub results for 15 minutes. Loading, unavailable, rate-limit, and saved-data states are displayed with a retry option.

## Run locally

1. Open the project folder.
2. Double-click `index.html` to open it in a browser.
3. Use the **Dark mode** toggle and **Copy email** button to try the interactions.

The live version is available on [GitHub Pages](https://srinathk442.github.io/avefold-profile-card/). GitHub Pages serves the root of the `main` branch.

The Project Explorer uses the public GitHub REST API and requires an internet connection for fresh data. If a request fails, the page shows the last saved results when available and links to the GitHub profile.

## Test the page

1. Resize the browser or use its mobile preview to check the layout at narrow and wide widths.
2. Toggle the theme, refresh the page, and confirm the choice is retained.
3. Select **Copy email**, paste into a text editor, and check the address and confirmation message.
4. Use **Tab** to move through the controls and links. Check that focus is visible and that the social links open in new tabs.
5. Check the GitHub counts and repository links, then use **Refresh** to request fresh data.
6. Try loading the page offline to check the saved-data or unavailable message and **Try again**.

## Files

- `index.html` contains the page markup, styles, and JavaScript.
- `README.md` describes the project and its usage.
