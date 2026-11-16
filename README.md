# Flowchart Interpreter (RAPTOR)

[Latest APK Release](https://github.com/Abaymelethil/raptor-app/releases/latest) | [License](LICENSE)

A lightweight flowchart interpreter inspired by the RAPTOR programming environment. Built as a single-page web app and wrapped for Android with [Capacitor](https://capacitorjs.com/).

---

## Download APK

Pre-built Android package ready to sideload on a phone or tablet:

- **[raptor-app-v1.0.0.apk](https://github.com/Abaymelethil/raptor-app/releases/latest/download/raptor-app-v1.0.0.apk)** (~4.38 MB)

All releases and previous builds are tracked on the [Releases](https://github.com/Abaymelethil/raptor-app/releases) page.

### Installing on Android
1. Download the `.apk` file directly on your device.
2. Tap the file in your notification bar or file manager.
3. If Android blocks it, enable "Install unknown apps" for your browser or file manager when prompted.
4. Tap Install.

---

## Overview

The tool lets you build and run flowcharts without needing a full desktop setup:

- **Flowchart components**: Assignment, procedure calls, user inputs, console outputs, if/else branches, and loops.
- **Execution**: Run continuously with adjustable speed, or single-step through each node with active node highlights.
- **State inspector**: Watch variables change value in real-time as statements execute, with an interactive text console for input and output.
- **Subroutines**: Multi-tab workspace supporting `main` and custom procedures with parameters.
- **Storage**: Save and load flowchart files locally in browser storage.

---

## Project Layout

```text
├── android/            # Capacitor-generated Android project
├── www/
│   └── index.html      # Flowchart editor, SVG renderer, and interpreter runtime
├── capacitor.config.json
├── package.json
└── LICENSE
```

## Running Locally

### Web
You can open `www/index.html` directly in any modern browser, or run a local static server:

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

From Android Studio:
- Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**, or connect a phone with USB debugging enabled and hit Run.

## License

This project is licensed under the [MIT License](LICENSE).
