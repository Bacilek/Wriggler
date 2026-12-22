# Wriggler Spinner

Spinner for Twister (4 colors, 4 limbs) in a single `index.html`: no libraries, no server, no cookies, no external requests.

## Play

Open `index.html` in a browser and tap **Spin**.

Settings (top right): player names, auto spin timer, spin duration (including instant), and sound. With players entered, they take turns. The microphone button records how a name should sound, and the recording is played when it is that player's turn. The flag button switches between English and Czech.

Settings, player names and recordings are kept in the browser's `localStorage` and never leave the device.

Voice announcements use only voices installed on the device. Without one for the selected language, the game plays sounds only and says so.

## GitHub Pages

1. Create a new repository on GitHub.
2. Upload `index.html` and `README.md` to the `main` branch (**Add file → Upload files**).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
5. Select branch `main`, folder `/ (root)`, and click **Save**.
6. After a minute or two the game is at `https://<username>.github.io/<repository>/`.

On the free plan, GitHub Pages requires a public repository.
