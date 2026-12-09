# JS Drum Kit

A browser drum kit with nine pads. Play it with your keyboard or by clicking the pads. It's built with plain HTML, CSS and JavaScript: no frameworks, no dependencies and no build step.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Dependencies: none](https://img.shields.io/badge/dependencies-none-brightgreen)
[![Live demo](https://img.shields.io/badge/demo-live-00C7B7?logo=netlify&logoColor=white)](https://working-drum-kit.netlify.app/)

[Live demo](https://working-drum-kit.netlify.app/) · [Features](#features) · [Getting started](#getting-started) · [How it works](#how-it-works) · [Contributing](#contributing) · [License](#license)

**▶ [Try it live at working-drum-kit.netlify.app](https://working-drum-kit.netlify.app/)**. There's nothing to install: open the link and start playing.

[![JS Drum Kit with nine pads in the Light theme](docs/screenshot.png)](https://working-drum-kit.netlify.app/)

---

## Table of contents

- [Features](#features)
- [Key map](#key-map)
- [Getting started](#getting-started)
- [Usage](#usage)
- [Project structure](#project-structure)
- [How it works](#how-it-works)
- [Customisation](#customisation)
- [Deployment](#deployment)
- [Browser support](#browser-support)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Acknowledgements](#acknowledgements)
- [License](#license)

## Features

- **Keyboard and pointer input:** play with the home-row keys `A`–`L`, or click or tap a pad.
- **Nine drum samples:** clap, hi-hat, kick, open hat, snare, ride and three toms.
- **Instant retrigger:** pressing a pad again restarts its sample from the beginning, so fast rolls stay tight.
- **Visual feedback:** pads scale up and glow while they play, and press in when you click them.
- **Two themes:** switch between **Light** (the default) and **Neon** (dark) with one button. Both are built on CSS custom properties. The dark Neon theme was contributed by [@Siddhartha-singh01](https://github.com/Siddhartha-singh01).
- **Responsive layout:** pads wrap onto new rows and shrink on small screens, giving a 3×3 grid on phones.
- **Zero dependencies:** three static files and a folder of MP3s. It runs anywhere that can serve HTML.

## Key map

| Key | Pad     | Sample file           |
| :-: | ------- | --------------------- |
| `A` | clap    | `sound/clap.mp3`      |
| `S` | hihat   | `sound/hi-hat.mp3`    |
| `D` | kick    | `sound/kick.mp3`      |
| `F` | openhat | `sound/openhat.mp3`   |
| `G` | snare   | `sound/snare.mp3`     |
| `H` | ride    | `sound/ride.mp3`      |
| `J` | tom     | `sound/tom.mp3`       |
| `K` | tom2    | `sound/midtom.mp3`    |
| `L` | tom3    | `sound/floor-tom.mp3` |

## Getting started

### Prerequisites

- A current web browser (see [Browser support](#browser-support)).
- Optional: [Python 3](https://www.python.org/) or [Node.js](https://nodejs.org/), if you want to run a local web server.

### Installation

```bash
git clone https://github.com/vincentmacode/js-drum-kit.git
cd js-drum-kit
```

There is nothing to install.

### Running locally

Serving the folder over HTTP works most like the deployed site. Use either command:

```bash
# Python 3
python3 -m http.server 8000

# or Node.js
npx serve .
```

Then open <http://localhost:8000> for Python, or the URL that `serve` prints.

You can also open `index.html` directly in your browser.

## Usage

Open the [live demo](https://working-drum-kit.netlify.app/), or run it locally (see [Getting started](#getting-started)). Then:

1. Press `A` `S` `D` `F` `G` `H` `J` `K` `L`, or click the pads.
2. Use the **Theme** button in the top-left corner to switch between Light and Neon (dark).

## Project structure

```text
js-drum-kit/
├── index.html        # Markup: the pads, the theme button and one <audio> per pad
├── script.js         # Input handling, playback, animation cleanup and theme toggle
├── styles.css        # Layout, pad styling, Light/Neon themes and responsive rules
├── sound/            # Drum samples (MP3)
├── docs/
│   └── screenshot.png
├── LICENSE
└── README.md
```

## How it works

**Pairing pads with sounds.** Each pad and its sample share a `data-key` attribute that holds the key's code. For example, `65` is `A`:

```html
<div data-key="65" class="drum"><kbd>A</kbd><span class="sound">clap</span></div>
<audio data-key="65" src="./sound/clap.mp3"></audio>
```

**Playing a sound.** One `playSound` handler serves both input types:

- **Keys:** it listens for `keydown` on `window` and reads the code from `event.keyCode`.
- **Clicks:** it listens for `click` on each pad and reads the code from the pad's `data-key`.

It finds the matching `<audio>` element, resets `currentTime` to `0` so repeated hits restart the sample, plays it, and adds the `.playing` class to the pad.

**Animation cleanup.** `.playing` scales the pad up and adds a glowing border. When the `transform` transition finishes, a `transitionend` listener removes the class, so the pad settles back.

**Theming.** All colours are CSS custom properties defined on `:root`. The dark Neon theme is a `body.neon-theme` class that overrides those variables. The theme button toggles the class and updates its own label.

## Customisation

### Add or change a pad

1. Put an MP3 in `sound/`.
2. In `index.html`, add a `.drum` element and an `<audio>` element. Give both the same `data-key`: the [key code](https://www.toptal.com/developers/keycode) of the key you want to use.

To swap a sound, change the `src` of the matching `<audio>` element.

### Add a theme

Create a class that overrides the variables from `:root` in `styles.css`:

```css
.sunset-theme {
    --bg-color: #2d1b2e;
    --btn-bg: linear-gradient(145deg, #ff7e5f, #feb47b);
    --btn-bg-active: linear-gradient(145deg, #feb47b, #ff7e5f);
    --text-color: #fff;
    --glow-color: #ffd166;
    --shadow-color: rgba(255, 126, 95, 0.4);
}
```

Then toggle that class on `<body>` in `script.js`.

## Deployment

The app is deployed on **Netlify** at <https://working-drum-kit.netlify.app/>.

The site is fully static, so any static host works: GitHub Pages, Netlify, Vercel or Cloudflare Pages.

**To host your own copy on GitHub Pages:**

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and the `/ (root)` folder, then click **Save**.
4. After a minute or two, the site is live at `https://<your-username>.github.io/js-drum-kit/`.

## Browser support

It works in current versions of Chrome, Edge, Firefox and Safari, on desktop and mobile. It needs:

- CSS custom properties
- Flexbox
- the HTML `<audio>` element

## Roadmap

These are known limitations and ideas for improvement:

- [ ] Replace the deprecated `KeyboardEvent.keyCode` with `KeyboardEvent.key`.
- [ ] Use `<button>` elements for the pads, so they can be reached with the Tab key and read by screen readers.
- [ ] Move playback to the Web Audio API, for lower latency and overlapping hits on the same pad.
- [ ] Remember the chosen theme between visits with `localStorage`.
- [ ] Add pad labels that match the sample names (hi-hat, mid tom, floor tom).

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a branch: `git checkout -b feature/your-feature`.
3. Commit your changes with a clear message.
4. Push the branch and open a pull request that describes what changed and why.

Please keep the project dependency-free, and test your change in at least one Chromium-based browser and one other browser.

## Acknowledgements

- The project is based on the classic **Drum Kit** exercise from Wes Bos's [JavaScript30](https://javascript30.com/) course.
- [@Siddhartha-singh01](https://github.com/Siddhartha-singh01) designed the dark **Neon** theme and contributed the glow effects and click/tap support ([#4](https://github.com/vincentmacode/js-drum-kit/pull/4)).

## License

This project is licensed under the [MIT License](LICENSE).
