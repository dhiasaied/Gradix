# Gradix

## Overview

Gradix is a dark, craft-focused gradient studio for designers and developers. It combines a curated color palette, atmospheric gradient collections, and a layered Customization Studio that exports ready-to-use CSS, Tailwind utilities, and creative prompts. The website is a static multi-page front end built with HTML, Tailwind CSS, and JavaScript.

A detailed design and product reference is available in [`Gradix/README.md`](Gradix/README.md).

## Project Objectives

- Help designers and developers explore precise colors and copy HEX values in one click.
- Present curated gradient "atmospheres" as reusable collections.
- Provide a studio to build multi-layer gradients with blend modes, noise, and grain.
- Export results in formats that fit directly into real projects.

## Features

| Page | File | Description |
|------|------|-------------|
| Explore | `index.html` | Hero section, searchable color palette, and featured collections (Midnight Sapphire, Violet Nebula, Cyan Depth). |
| Collection detail | `Collections.html` | Color stops and generated CSS output for a collection. |
| Customization Studio | `Prompt.html` | Layer-based editor with properties and global effects. |
| Documentation | `Documentation.html` | In-app guide to the palette, collections, studio, and a CSS gradients reference. |
| Changelog | `Changelog.html` | Release notes (1.0.0 launch and 1.1.0). |
| Community | `Community.html` | Quick links and a message form. |
| Privacy | `Privacy.html` | What is stored, clipboard usage, and third parties. |

Shared logic in `js/shared.js` provides palette data and color conversion (HEX, RGB, HSL), search, navigation (including mobile navigation), toast notifications, copy-to-clipboard actions, and scroll reveal animations.

## Technologies Used

| Technology | Usage |
|------------|-------|
| HTML5 | Seven pages |
| Tailwind CSS (CDN, with `forms` and `container-queries` plugins) | Utility-first styling |
| CSS3 | Motion, glass surfaces, components, and modals (`css/shared.css`) |
| JavaScript (ES6) | Palette, search, navigation, toasts, copy, reveal (`js/shared.js`) |
| WebGL | Atmospheric shader in the Explore hero |
| Google Fonts | Sora, Geist, and JetBrains Mono |
| Material Symbols Outlined | Icons |

## UI/UX Design

The design system is documented in [`Gradix/README.md`](Gradix/README.md). Its key principles are:

- **Atmosphere over chrome**: gradients and light are the product, while the UI stays quiet.
- **Precision craft**: monospaced labels, tight tracking, and sharp radii.
- **Glass and glow**: frosted panels and a cyan glow to signal focus.
- **One accent**: cyan ice (`#7df4ff`) is the single interactive highlight.
- **Motion with meaning**: hover lift and scroll reveal, with respect for reduced-motion preferences.

Dark mode is class-based (`<html class="dark">`).

## Project Architecture

```
Gradix/*.html        ->  one file per page
Gradix/css/shared.css ->  shared motion, components, glass surfaces, modals
Gradix/js/shared.js   ->  shared data and behavior used by every page
```

The site is fully static and has no back end.

## Installation

```bash
git clone https://github.com/dhiasaied/Gradix.git
cd Gradix/Gradix
```

No dependencies need to be installed.

## Getting Started

Serve the `Gradix` folder with any static server (recommended for clipboard features):

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`. Opening `index.html` directly in a browser also works for browsing.

## Project Structure

```
Gradix/
└── Gradix/
    ├── index.html
    ├── Collections.html
    ├── Prompt.html
    ├── Documentation.html
    ├── Changelog.html
    ├── Community.html
    ├── Privacy.html
    ├── README.md
    ├── css/
    │   └── shared.css
    └── js/
        ├── shared.js
        └── _count.js
```

## Configuration

No configuration is required. Design tokens are defined through the Tailwind configuration in each page and the shared stylesheet. An internet connection is required for Tailwind, fonts, and icons.

## Screenshots & Preview

No screenshots are currently included in the repository. Run the project locally as described in [Getting Started](#getting-started) to preview it.

## Video Presentation

No video presentation is currently available for this project.

## Performance & Optimization

- Static pages sharing a single stylesheet and script.
- Scroll reveal animations powered by `IntersectionObserver`.
- A `prefers-reduced-motion` media query disables non-essential motion.
- For production, the Tailwind CDN should be replaced by a compiled, purged stylesheet.

## Responsive Design

All pages declare a responsive viewport and use Tailwind responsive utilities and container queries. A dedicated mobile navigation is initialized by `shared.js` for small screens.

## Security

- The site is static and has no server-side processing or user accounts.
- Clipboard access is used only when the user explicitly copies a color or code snippet, as described on the Privacy page.

## Future Improvements

- Add export presets for more frameworks and file formats.
- Allow saving and sharing custom gradients.
- Add more collections beyond the featured set.
- Add screenshots and a demo video to the repository.

## Author

**Dhia Eddine Saied**

- GitHub: [@dhiasaied](https://github.com/dhiasaied)
- LinkedIn: [saied-dhia](https://www.linkedin.com/in/saied-dhia/)

## License

No license file is currently included in this repository. All rights are reserved by the author unless a license is added.
