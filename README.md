# UI Project

A responsive React landing-page concept for exploring prospective customer segments in a digital banking platform.

## Features

- Prospective customer segmentation hero section
- Horizontally scrollable customer audience cards
- Audience category labels and card navigation controls
- Remix Icons integration
- Tailwind CSS 4 styling

## Tech Stack

- React 19
- Vite 8
- Tailwind CSS 4
- Remix Icon
- ESLint

## Getting Started

### Prerequisites

- Node.js 20 or newer
- npm

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

Open the local URL displayed by Vite in your browser.

### Production Build

```bash
npm run build
```

The optimized build is created in the `dist` directory.

### Preview the Production Build

```bash
npm run preview
```

### Lint

```bash
npm run lint
```

## Project Structure

```text
src/
  components/
    Section1/
      Navbar.jsx
      HeroText.jsx
      LeftContent.jsx
      RightCard.jsx
      RightCardContent.jsx
      RightContent.jsx
      Page1Content.jsx
      Section1.jsx
      Arrow.jsx
    Section2/
      Section2.jsx
  App.jsx
  index.css
  main.jsx
```

## Customization

Customer cards are configured in `src/App.jsx`. Each card supports an image URL, a category label, and a background color.

## License

No license has been specified for this project.
