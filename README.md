# ffuf-GUI

### A browser-based fuzzing tool inspired by ffuf

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
  <img src="https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge" alt="Status" />
</p>

ffuf-GUI is a client-side fuzzing tool inspired by [ffuf](https://github.com/ffuf/ffuf). It gives you a small web interface for injecting payloads into a URL pattern and reviewing the responses — no CLI, no server-side component, just open the page and start fuzzing.

Use it for authorized penetration testing, bug-bounty recon, and security assessments.

## Overview

You provide a URL pattern containing the `$AP` placeholder, pick a wordlist, and ffuf-GUI substitutes each word into the placeholder and requests the resulting URL. Every status code is listed as it comes back, with `200` and `403` responses called out separately so interesting endpoints are easy to spot.

Everything runs in the browser with plain HTML, CSS, and JavaScript.

## Features

- **Browser-based workflow** — no CLI to install; open the page and run a fuzz.
- **`$AP` payload injection** — place the placeholder anywhere in the URL, e.g. `https://$AP.example.com` or `https://example.com/$AP`.
- **Flexible wordlists** — type a wordlist directly, upload a `.txt` file (one entry per line), or use the bundled default list. The selector offers `sublist`, `phplist`, and `supperlist`; the repository ships `phplist.txt`.
- **Live results** — responses are rendered as they arrive, showing status codes and status text.
- **Focused findings** — `200` and `403` responses are highlighted separately from the full result list.
- **Run control** — start and stop a scan, with progress and error feedback in the page.
- **Cross-platform** — works in any modern browser on Linux, Windows, macOS, or Android.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Markup | HTML5 (`FUZZ.html`) |
| Styling | CSS3 (`style.css`) |
| Logic | Vanilla JavaScript (`script.js`, `fetch` API) |
| Wordlists | Plain-text lists (bundled `phplist.txt`) |

No build step, framework, or backend is required.

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Edge, Safari, etc.).
- Optional: Python, Node.js, or any static file server if you prefer serving the page over HTTP instead of opening it directly.

### Installation

```bash
git clone https://github.com/aaravshah1311/ffuf-GUI.git
cd ffuf-GUI
```

Open `FUZZ.html` in your browser. To serve it locally instead:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/FUZZ.html`.

> Serving over HTTP is recommended so that uploaded wordlists and bundled wordlist files load reliably across browsers.

### Usage

1. Enter a URL pattern containing `$AP`, for example `https://$AP.example.com` or `https://example.com/$AP`.
2. Choose a wordlist source:
   - **Write your own wordlist** — one entry per line.
   - **Upload Wordlist File** — select a `.txt` file with one entry per line.
   - **Use Default Wordlist** — pick `sublist`, `phplist`, or `supperlist`.
3. Click **Start Fuzzing**.
4. Watch the status codes populate in the results panel; `200` and `403` responses appear in the highlighted findings section.
5. Click **Stop Fuzzing** to end the run early.

Use only against systems you own or have explicit written permission to test.

## Project Structure

```text
ffuf-GUI/
├── FUZZ.html        # Interface and wordlist controls
├── style.css        # Layout and result styling
├── script.js        # Fuzzing loop, fetch logic and result rendering
└── phplist.txt      # Bundled default wordlist
```

## Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| "Invalid URL" | Incorrect input format | Ensure the URL includes a scheme (e.g. `https://`) and the `$AP` placeholder |
| "No results found" | No matching responses | Try a different wordlist or URL pattern |
| Slow performance | Large wordlist / slow target | Use a smaller wordlist or stop the run and refine the scan |
| Wordlists do not load | Page opened via `file://` | Serve the folder over HTTP (see Installation) |

## Disclaimer

This tool is intended for educational and ethical security testing only. Use it exclusively against systems you own or have explicit written permission to test. The author is not responsible for misuse or any legal consequences. Comply with all applicable laws.

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request, and follow the [Code of Conduct](CODE_OF_CONDUCT.md). For security issues, see [SECURITY.md](SECURITY.md).

## License

Released under the [MIT License](LICENSE) — Copyright (c) 2026 Aarav Shah.

## Author

**Aarav Shah** — [github.com/aaravshah1311](https://github.com/aaravshah1311)
