# Contributing

Thanks for helping make True View Camera better for everyone.

## Principles (please keep these)

1. **Single file, zero dependencies.** Everything lives in `index.html`. No build step, no frameworks, no remote assets.
2. **Private by design.** No analytics, no tracking, no network calls, no storage APIs. If a change phones home, it does not ship.
3. **True View is the default.** The app must open live, unmirrored, with zero setup.
4. **Free forever.** No ads, no paywall on the camera, ever.
5. **Design is a feature.** Quiet, monochrome, camera-instrument language. No gradients-for-decoration, no glassmorphism, no generic AI-web look.

## How to contribute

- Open an issue first for anything larger than a small fix.
- Test on a real phone if your change touches the camera, capture, or layout.
- Keep pull requests small and say what you tested (device, browser).

## Good first areas

- Accessibility (labels, contrast, larger touch targets)
- Browser quirks in `getUserMedia` / capture across Android WebViews
- Translations of the About panel
