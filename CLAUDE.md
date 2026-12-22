# Wriggler

A "Twister on a phone" spinner for a 4 colors x 6 circles mat. Live at https://bacilek.github.io/Wriggler/ (GitHub Pages, `main`, root).

## Workflow

- Commit and push after every change; the game is tested on a phone through GitHub Pages.
- The repository is **public**: no personal data in files or commit metadata. The repo-local git email is the GitHub `noreply` address.
- Record anything worth keeping for later sessions in this file.

## Constraints

- Single `index.html`: no libraries, no server, no cookies, no external requests.
- Mobile-first.
- Voice uses only on-device voices (`localService`); if none exists for the language, play sounds only and say so.
- Wake Lock keeps the screen on; ignore silently when unsupported.

## Original requirements

- Every N seconds (5/8/10/15, default 10) draw a limb and a color; never the same combination twice in a row.
- Full screen in the drawn color, large text, readable contrast (dark text on yellow), remaining-time indicator.
- Sound (WebAudio) and optional Czech (`cs-CZ`) voice with a toggle.
- Buttons: Start/Pause, Next now, voice toggle.
- Short rules below the game: falling or touching the floor with a knee or elbow means you are out; one limb per circle.
- Czech UI. README with GitHub Pages steps.

## Where the current app differs

- Default language is English, with a Czech switch.
- Auto spin is off by default (the main button reads Spin until it is turned on).
- Added: spinner wheel, player names, turns and elimination, spin duration, recorded player names.
- Title: struck "Twister" stacked over "Wriggler", "Spinner" beside them; the language button is an inline SVG flag (emoji flags fail on Windows).
- Players always take turns when any are entered (no setting).
- The countdown ticks softly every 2 s above 5 s, then speeds up.
- Names are recorded as raw samples into 16 kHz WAV (ScriptProcessor, not MediaRecorder) and played through an `<audio>` element: MediaRecorder audio was unintelligible on Firefox for Android (Samsung Galaxy). On the device (2026-12-22): recordings work in Chrome; in Firefox they are still bad even as WAV, so the fault is likely in Firefox microphone capture there.
