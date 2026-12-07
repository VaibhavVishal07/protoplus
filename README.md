<p align="center">
  <img src="assets/banner.png" alt="Proto+ — open AI-built prototypes full screen, like a real app" width="100%">
</p>

<p align="center">
  <a href="#iphone"><img src="assets/btn-iphone.png" alt="Get it on iPhone (TestFlight beta)" width="270"></a>
  &nbsp;
  <a href="https://github.com/VaibhavVishal07/protoplus/releases/latest/download/ProtoPlus.apk"><img src="assets/btn-android.png" alt="Get it on Android (APK)" width="270"></a>
</p>

You built the prototype with Claude, v0, Lovable, Figma Make or plain code, and it lives on Vercel or GitHub Pages. Then you open it on your phone, and the browser's address bar and toolbar take over the top and bottom of the screen. It stops feeling like the app you designed.

**Proto+ opens the link full screen, edge to edge, so it looks and feels like the real app.** It's built for designers and developers who test web prototypes on a real phone.

<p align="center">
  <img src="assets/screens.png" alt="Proto+ screenshots: Safari bars versus Proto+ full screen, pasting a link, importing a zip, the floating button, the library" width="100%">
</p>

## What it does

- **Any link.** Deploy previews, GitHub Pages, staging, or a dev server on your laptop like `http://192.168.1.20:5173`.
- **Your files too.** Import an HTML file, a zip or a folder. Proto+ serves it on the phone, so `/assets` paths, module scripts and client-side routes work.
- **No double status bar.** Many prototypes draw a fake 9:41 bar. Proto+ hides it and shows your phone's real one, or the other way round.
- **One floating button.** Close, back, reload and settings live inside it. Drag it to either edge; it fades when you're not using it.
- **Settings per prototype.** Full screen, status bar, overscroll and "app touch", which turns off text selection and the grey tap highlight.
- **A library.** Every prototype is a card showing the last screen you saw.
- **Behaves like an app.** Logins stay signed in, and links that open new windows stay inside.
- **Debuggable.** Safari Web Inspector on iPhone, `chrome://inspect` on Android.

## Install

### iPhone

Proto+ is in beta on TestFlight while App Store review finishes. Install [TestFlight](https://apps.apple.com/app/testflight/id899247664), then open the invite link. *(Link coming soon.)*

### Android

1. Download [ProtoPlus.apk](https://github.com/VaibhavVishal07/protoplus/releases/latest/download/ProtoPlus.apk) on your phone.
2. Open it. Android asks once to allow installs from your browser or Files app.
3. Updates are posted on the [Releases](https://github.com/VaibhavVishal07/protoplus/releases) page.

Android 8.0 or later.

## Make your prototype look its best

Add `viewport-fit=cover` to your viewport tag so the page can draw under the camera and the home indicator:

```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
```

Then pad fixed headers and tab bars with the safe areas:

```css
.tab-bar { padding-bottom: env(safe-area-inset-bottom); }
```

Testing a dev server on your laptop? Start it on your network (`vite --host`, `next dev -H 0.0.0.0`) and open your laptop's IP from the phone on the same Wi-Fi.

## Open a prototype from a link or QR code

```
protoplus://open?url=https://your-prototype.vercel.app
```

Put it in a QR code, a Shortcut or a README, and it opens straight in Proto+. On Android you can also share any link to Proto+ from Chrome or Slack.

## Privacy

Proto+ collects nothing. No account, no analytics, no server. Pages load directly from wherever you host them, and imported files stay on your phone. [Privacy policy](https://vaibhavvishal07.github.io/proto-plus/privacy/).

## Feedback

Found a bug or a prototype that doesn't look right? [Open an issue](https://github.com/VaibhavVishal07/protoplus/issues/new) with the link (if you can share it) and your phone model.

<p align="center"><sub>Made by <a href="https://github.com/VaibhavVishal07">Vaibhav Vishal</a></sub></p>
