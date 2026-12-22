# psx-gamepad assessment

Reviewed 2026-12-22 against `68d06f81a587493f679c09af2351be5871719319`. Static review only.

Single-page HTML overlay that shows PlayStation face-button equivalents for Xbox, Nintendo and Sega layouts plus a clock, with tweaks for use in a picture-in-picture plugin. Implemented features include system cycling, left or centered justification, a vertical orientation, margin toggling and four clock formats. Gaps: no README, all toggles reset on reload, the clock refreshes on a fixed 60-second timer from page load, and Steam Deck-specific sizing is commented out.

## Evidence

- `index.html`
- `screenshot.png`

## Initial suggestions

- [Add README with purpose and usage](cards/f5b151e0-49a7-55fc-8668-9b1457bfd07f.md)
- [Persist overlay toggle state across reloads](cards/f6df4f8f-e5b3-5be0-a07b-00303ffc79f3.md)
- [Align clock refresh to minute boundaries](cards/edd28af0-7596-5f91-982a-ea671b7d4a68.md)
