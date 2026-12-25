# Flowchart Interpreter (RAPTOR)

[![Download Latest APK](https://img.shields.io/github/v/release/abay-em/raptor-app?label=Download%20Latest%20APK&style=for-the-badge)](https://github.com/abay-em/raptor-app/releases/latest/download/raptor-app-v1.0.0.apk)
[![All Releases](https://img.shields.io/badge/All%20Releases-GitHub-181717?style=for-the-badge&logo=github)](https://github.com/abay-em/raptor-app/releases)

A flowchart interpreter inspired by RAPTOR, built as a single-page web app and wrapped for Android with [Capacitor](https://capacitorjs.com/).

![RAPTOR Flowchart Interpreter Preview](docs/screenshots/preview.png)

## Install (Android APK)

1. **[Download raptor-app-v1.0.0.apk (latest)](https://github.com/abay-em/raptor-app/releases/latest/download/raptor-app-v1.0.0.apk)** (~4.38 MB) from [Releases](https://github.com/abay-em/raptor-app/releases).
2. Open the `.apk` on your phone or tablet.
3. If Android blocks it, allow **Install unknown apps** for your browser or file manager, then tap **Install**.

## What it does

- **Flowchart blocks**: Assignment, procedure calls, user inputs, console outputs, if/else branches, and loops.
- **Step or run**: Run continuously with a speed slider, or step node by node with active highlights.
- **Variable watch & console**: See variables update live as statements execute, with a console for input/output.
- **Subroutines**: Multi-tab workspace with `main` and custom procedures with parameters.
- **Local saves**: Save and load flowcharts in browser storage.

## Project Layout

```text
├── android/            # Capacitor Android project
├── www/
│   └── index.html      # Flowchart editor, SVG renderer, and interpreter
├── capacitor.config.json
├── package.json
└── LICENSE
```

## Running Locally

### Web

Open `www/index.html` in a browser, or serve it:

```bash
npx serve www
```

### Android Build

Requires Node.js 20+ and Android Studio:

```bash
npm install
npx cap sync android
npx cap open android
```

In Android Studio, go to **Build > Build Bundle(s) / APK(s) > Build APK(s)** or run directly on a connected device.

## License

MIT. See [LICENSE](LICENSE).
