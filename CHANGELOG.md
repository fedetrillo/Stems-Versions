# Changelog

## Unreleased

- **LUNA Builder SDK 3.1.3:** `vendor/luna.global.js` is now the 3.1.3 build (was 3.1.2). The manifest drops the unused `engines` field.

## 1.2.1 — 2026-12-02

- Same as 1.2.0, released again so the GitHub tag matches the code.

## 1.2.0 — 2026-12-01

- **Fixed: every version is its own file, over the range you chose.** With "Session export folder", LUNA's own export ignored the range and wrote the whole session as one MP3 named after the session, so each version replaced the one before. Now each version is rendered from the main bus over exactly the chosen range (whole song, selection or markers, with its tail) as a WAV named after the song and the version, in the session's `Exported Files` folder.
- Both destinations now render the same way, so the files are alike wherever they go: WAV, 32-bit float, at the session's sample rate.
- Built on the LUNA Builder SDK 3.1.2 Update 2.

## 1.1.0 — 2026-11-30

- **New icon,** clearer about what the Add On does.
- **Solid colours:** the accent colour is now one flat colour, without gradients.
- When LUNA closes the window or quits, the Add On now closes its connection to LUNA and stops, instead of staying behind.
- **Memory:** closing the window now unloads the Add On, so LUNA gets its memory back; it opens fresh next time.
- The guide's buttons no longer spill out of their box in some languages.

## 1.0.2 — 2026-11-26

- **Fixed on Windows:** LUNA on Windows sizes the page to the window's outer size, title bar and frame included, so the bottom 39 px and the right 16 px were hidden. The page now leaves that space out on Windows, so everything at the bottom and right edges shows in full.
- **Report copy:** Alt-click on the version now always says in the status bar that the report was copied. Where the system clipboard is blocked (seen on some Windows set-ups) it uses a fallback, and if that fails too it shows the report selected so you can copy it by hand.

## 1.0.1 — 2026-11-25

- A short getting-started guide: the first time it opens it asks for your language, then walks
  you through the window in it. The **Guide** button brings it back.

## 1.0.0 — 2026-11-25

- First release: a table of channels against versions, and one export that renders them all with
  LUNA's own export.
- Ten versions ready (Mix, Instrumental, A cappella, TV mix, Vocal ±1 dB, stems of Drums, Bass,
  Music and Vocals) and your own with **+**.
- Click a cell to mute or unmute, Alt-click for +1 / −1 dB (on the channel's trim).
- Groups guessed from channel names in several languages, changeable per channel.
- Tick which versions to export (All / None).
- Save to the session's export folder or to a folder you choose.
- Whole song with tail, selection, or marker to marker; offline or real time; progress, Stop and
  Open folder.
- Mutes, solos and trims put back after the export; Restore session after an interruption.
- Dark and grey themes, seven colours, 7 languages, Alt-click the version for a support report.
