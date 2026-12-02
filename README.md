# Horizon Forbidden West – Frame Limiter & Victory Stats

**Author:** NoviceBarrier

**Category:** Game companion / performance monitor / statistics

---

## Overview

`Horizon-Forbidden-West-Frame-Limiter-Victory-Stats` is an open‑source tool that helps players keep an eye on frame‑rate caps and record victory statistics across multiple play sessions of *Horizon Forbidden West*. Designed to work on Windows, macOS, and Linux, it runs alongside the game and provides a lightweight overlay that displays real‑time performance data and session results.

---

## Features

- **Real‑time frame‑rate monitoring** – Shows current FPS, target cap, and any frame drops.
- **Victory tracking** – Logs win/loss outcomes, score, and completion time for each session.
- **Session aggregation** – Summarizes statistics over multiple playthroughs, allowing you to spot trends.
- **Overlay display** – Non‑intrusive on‑screen panel that can be positioned, resized, and themed.
- **Cross‑platform** – Built with Unity, runs on Windows, macOS, and Linux.
- **Export / import** – Save your data to JSON or CSV for personal analysis or sharing with the community.
- **Open source** – Fully transparent code under the MIT License; contributions are welcome.

---

## Getting Started

### Prerequisites

- Unity Player 2021.3+ (bundled with the release)
- .NET 6.0 Runtime (installed automatically on first launch on Windows)
- A compatible graphics driver for your OS

### Installation

1. Download the latest release from the setup page:
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive to a folder of your choice.

3. Run `HorizonFW-Stats.exe` (or the appropriate binary for macOS/Linux).

### Basic Usage

| Step | Action |
|------|--------|
| 1 | Launch the application before starting *Horizon Forbidden West*. |
| 2 | In the overlay, click **Settings** to choose your preferred frame cap (e.g., 60 FPS, 120 FPS). |
| 3 | After each match, press **Record Victory** to log the result. |
| 4 | Open **Statistics** to view session summaries or export data. |
| 5 | Adjust overlay position by dragging the panel or using the **Layout** menu. |

## Contributing

Contributions are encouraged!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Implement your changes, adhering to the existing code style.
4. Submit a pull request with a clear description of the enhancement or bug fix.

Please read the [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

---

## License

This project is licensed under the **MIT License**. See the `LICENSE` file for full details.

---

## Support

If you encounter any issues or have suggestions, please open an **Issue** on GitHub. For general questions, you can also join the discussion thread in the repository’s **Discussions** tab.

---

**Happy hunting in the Forbidden West!**

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```