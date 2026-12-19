# Srinath Kamalakumar — Personal Profile Card

A responsive, single-page profile card for a software engineer. The page uses plain HTML, CSS, and JavaScript and has no build step or external dependencies.

## Features

- Displays the profile name, role, circular initials avatar, and technical skills.
- Uses a custom SK banner and interactive skill buttons that reveal experience highlights.
- Adapts to desktop and mobile screens.
- Switches between light and dark themes. The first visit follows the system preference, and a manual choice is saved in `localStorage`.
- Copies the email address to the clipboard and shows a fading confirmation for two seconds.
- Opens GitHub and LinkedIn profiles in new tabs.
- Supports keyboard navigation with visible focus outlines and reduced-motion preferences.

## Run locally

1. Open the project folder.
2. Double-click `index.html` to open it in a browser.
3. Use the **Dark mode** toggle and **Copy email** button to try the interactions.
4. Select a technical skill to reveal its highlight. Select it again or press **Escape** to close it.

The live version is available on [GitHub Pages](https://srinathk442.github.io/avefold-profile-card/). GitHub Pages serves the root of the `main` branch.

## Test the page

1. Resize the browser or use its mobile preview to check the layout at narrow and wide widths.
2. Toggle the theme, refresh the page, and confirm the choice is retained.
3. Select **Copy email**, paste into a text editor, and check the address and confirmation message.
4. Use **Tab** to move through the controls and links. Check that focus is visible and that the social links open in new tabs.
5. Open each skill highlight with the keyboard and check that only the selected highlight is expanded.

## Files

- `index.html` contains the page markup, styles, and JavaScript.
- `README.md` describes the project and its usage.
