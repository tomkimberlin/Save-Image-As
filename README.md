# Save Image As

Save Image As is an open-source Chrome, Edge, and Firefox extension that adds format conversion directly to the image context menu. Right-click an image, choose **Save image as**, and export a converted copy as PNG, JPG, or WebP.

![Native Save image as menu with PNG, JPG, and WebP choices on a local test illustration](docs/context-menu.jpg)

The real Chromium context menu, captured from the unpacked extension on an original local test image in a fresh browser profile.

## What It Does

Browsers already let people save images, but they usually do not offer format conversion as part of that flow. This extension adds that missing step without requiring a separate editor or design tool.

## Features

- Adds a `Save image as` submenu to the browser's right-click image menu
- Converts images to `PNG`, `JPG`, or `WebP`
- Preserves transparency for PNG and WebP where supported
- Fills transparent areas with white when exporting to JPG
- Includes adjustable JPG and WebP quality settings
- Uses a fallback path for some page-scoped images such as `blob:` URLs
- Converts SVG sources, including images hosted on a different site
- Handles embedded raster `data:` images without needing access to the page
- Runs entirely in the browser with no backend service

## Supported Formats

- `PNG`: lossless output, ideal for graphics, screenshots, and transparent images
- `JPG`: practical for photos and smaller general-purpose files
- `WebP`: modern web-friendly format with strong compression in modern browsers

Formats such as GIF, TIFF, BMP, and AVIF are intentionally not included by default because they are less reliable or less useful in a browser-first export workflow.

## How It Works

The extension uses browser-specific Manifest V3 files so each browser receives only the background configuration it supports. Chromium browsers load `service-worker.js` as a service worker, while the prepared Firefox package loads the same file through `background.scripts`. For standard image URLs and embedded `data:` images, the extension fetches the source image and converts it inside the extension context before downloading the result. Chromium uses `createImageBitmap` and `OffscreenCanvas`, while Firefox uses a document-backed `<canvas>` in its background page.

For page-scoped `blob:` images, it converts in the selected image's frame. If background decoding fails, as it does for SVG in Chromium, the extension passes the already-fetched image bytes to the page converter. This avoids another network request and allows cross-origin SVG conversion. Network requests and fallback image loading each have a 20-second deadline. Failed or canceled downloads never restart conversion or open a second Save As dialog.

## Settings

The extension includes an options page for:

- JPG quality
- WebP quality
- Toggling the browser's Save As dialog before download

![Save Image As extension settings with JPG and WebP quality controls and the Save As dialog preference](docs/extension-settings.png)

The real extension settings page, captured from the unpacked installation in a fresh browser test profile.

## Project Structure

- `manifest.json`: Chrome/Chromium manifest and permissions
- `manifest.firefox.json`: Firefox-specific source manifest
- `scripts/prepare-release.mjs`: dependency-free Chromium and Firefox staging script
- `store-listing/`: reusable store copy, submission answers, reviewer notes, and listing artwork
- `service-worker.js`: context menu, conversion, fallback, and download logic
- `options.html`, `options.css`, `options.js`: settings UI and persistence
- `popup.html`, `popup.css`, `popup.js`: lightweight extension popup
- `icons/`: toolbar and extension-management icons

## Browser Support

- Chrome and Chromium-based browsers 121 or later
- Firefox for desktop 140 or later

## Development

The project is built as a plain Manifest V3 extension with no bundler or framework dependency. Core browser APIs used by the extension include:

- `browser.contextMenus` / `chrome.contextMenus`
- `browser.downloads` / `chrome.downloads`
- `browser.storage.sync` / `chrome.storage.sync`
- `browser.scripting` / `chrome.scripting`
- `createImageBitmap`
- `OffscreenCanvas`

For a quick source validation pass:

```sh
node --test tests/*.test.mjs
node --check service-worker.js
node --check options.js
node --check popup.js
node scripts/prepare-release.mjs
npx --yes web-ext@10.6.0 lint --source-dir dist/firefox
```

For browser integration tests, install the development tools locally:

```sh
npm ci --ignore-scripts
npx playwright install chromium firefox
npm run test:browser
```

These tests load the real extension packages into disposable Chromium and Firefox profiles, serve synthetic images from localhost, and inspect downloaded file signatures, dimensions, transparency, JPEG white backgrounds, quality settings, SVG/data/blob sources, iframe/shadow-root fallback, animation snapshots, and failed or stalled sources. Firefox uses its localhost DevTools protocol to install a temporary add-on and exercise the background page. The runtime extension remains dependency-free; test tools and fixtures do not ship in either browser package.

The suite right-clicks a local SVG sprite, passes the selected URL and each format ID to the registered menu listener, and checks the downloaded pixels. It also opens settings with the keyboard through the Chromium popup. The headless tests supply the native menu item ID and call conversion APIs directly for other fixtures. Native checks on macOS with Chromium 156 also verified selecting PNG through the context menu and canceling Save As without another dialog or error badge, plus saving JPG with a valid JPEG file signature. Native UI checks remain manual regression checks for other browsers and platforms. The suite does not test personal browsing data, every website, minimum browser versions, or every operating system. To regenerate the settings screenshot from the real Chromium options page, run `CAPTURE_SCREENSHOT=1 npm run test:browser`.

## Local Install

### Firefox

1. Run `node scripts/prepare-release.mjs`
2. Open `about:debugging#/runtime/this-firefox`
3. Click **Load Temporary Add-on**
4. Select `dist/firefox/manifest.json`

### Chrome / Chromium

1. Open `chrome://extensions`
2. Enable **Developer mode**
3. Click **Load unpacked**
4. Select the project folder

## Packaging

- Run `node scripts/prepare-release.mjs` to create clean staging directories for Chromium and Firefox.
- Package `dist/chromium` as the Chrome/Edge ZIP and run `npx --yes web-ext@10.6.0 build --source-dir dist/firefox` for Firefox.
- Keep `dist/` and generated archives out of git. The repository already ignores packaged `.zip` files.
- For Firefox distribution, keep a stable `browser_specific_settings.gecko.id` in `manifest.firefox.json`.
- Package only the extension files that ship to the browser: `manifest.json`, scripts, HTML, CSS, icons/assets, and license/readme files if desired.
- Before publishing, reload the unpacked extension in both browsers and re-run the manual checks below.

## Testing

The unit regression suite uses Node.js 22 or later and requires no dependencies. It covers cancellation and later download interruptions, fallback routing and deadlines, source/output/dimension limits, resource cleanup, filenames, settings races and storage failures, and clean browser packaging. GitHub Actions runs it alongside the browser integration suite, source checks, and Firefox package validation on pushes and pull requests.

Recommended manual checks:

- Confirm the extension version shown in the browser matches the current `manifest.json`
- Load the extension in both Chrome and Firefox and confirm the context menu appears on images
- Export the same image as PNG, JPG, and WebP
- Convert a transparent PNG to JPG and confirm transparent regions become white
- Lower JPG and WebP quality settings and confirm output size changes
- Try images from multiple sites to exercise cross-origin behavior
- On Firefox Add-ons, export the green default puzzle-piece icon as PNG, JPG, and WebP without changing Firefox security settings
- Try a page that uses `blob:` image URLs to verify fallback behavior
- Try an SVG hosted on another domain in Chrome and Firefox and confirm each output format is written to disk
- Cancel the Save As dialog and confirm it stays closed without an error badge
- Try embedded data images, images inside iframes, and long Unicode filenames

## Changes in 1.1.7

- Responsive images converted from the page keep their original pixel dimensions in PNG, JPG and WebP, even after the page revokes a blob URL. The size limit uses the decoded dimensions.
- If the page swaps in another image while the extension measures the selected one, the extension asks you to try again.

## Changes in 1.1.6

- The sliders retain a percentage description for browsers that expose only a fractional value to assistive technology.

## Changes in 1.1.5

- Exporting an SVG sprite preserves the selected view, such as `icons.svg#blue`, in PNG, JPG and WebP.
- A broken or loading copy of the same image no longer hides a drawable copy during page conversion.
- Keyboard focus is easier to see in settings. Quality sliders provide percentage value text, and a failed load clears the busy state while keeping unsaved settings protected.

## Changes in 1.1.3

- Stalled fallback loads stop after 20 seconds and release extension-created image requests.
- Source images are limited to 32 MiB, converted output to 64 MiB, and canvas dimensions to 64 megapixels / 32,767 pixels per side. Oversized conversions fail clearly instead of retrying in the page.
- Completed, interrupted, or erased downloads release temporary resources. Later disk failures show an error badge; canceled downloads stay quiet.
- Settings cannot be changed before loading finishes or while a write is pending. Storage errors remain visible, and malformed quality settings use defaults.
- Windows reserved superscript device names are sanitized, and overlapping failures retain the latest error badge.
- Added real browser regression tests and a screenshot of the extension.

## Changes in 1.1.2

- Public images such as the Firefox Add-ons puzzle-piece icon can be saved when their server rejects requests with cookies. The extension retries without cookies before attempting page conversion, within the original 20-second timeout.

## Changes in 1.1.1

- Canceling a download stops immediately without opening another Save As dialog.
- Chromium can convert cross-origin SVGs using the fetched source bytes.
- Embedded data images and blob images without a matching page element can be saved.
- Firefox page conversions download through extension-owned object URLs, fixing rejected data-URL downloads.
- Filenames fit common filesystem limits, including long Unicode names, and do not become hidden files.
- Output formats are checked before download, and completed downloads release their temporary object URLs even when completion arrives early.

## Privacy

Image conversion happens locally in the browser. The extension does not require a backend service or external processing pipeline.

The extension requests access to all page URLs because selected images are often hosted on a different origin from the page displaying them. It uses that access only after the user chooses one of its image context-menu commands: first to fetch the selected image and, when necessary, to run the page-context fallback. The remaining permissions provide the context menu, converted-file download, and synchronized settings.

See the full [privacy policy](PRIVACY.md) for the extension's data-handling commitments.

## Limitations

- The extension is intended for images available through the browser's image context menu
- Some sites may restrict image access in ways that prevent reliable conversion
- Rapidly changing or highly custom-rendered image surfaces may not be capturable
- Animated images are treated as static single-frame exports
- Source/output size and dimension limits may reject unusually large images. Dimension checks happen after native decoding, so they cannot prevent every decoding-related memory cost.
- Chromium can suspend its background worker during a long Save As dialog or download. The browser still manages the download, but the extension may lose the tab association needed to show a later error badge.
- Local `file:` images require the browser's file-access setting for the extension to be enabled by the user
- Some page-context fallbacks can still be blocked by browser canvas security rules when the page itself cannot legally export the selected image

## License

This project is licensed under the MIT License. See `LICENSE` for details.
