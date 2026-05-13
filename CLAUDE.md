# CLAUDE.md

## Project Overview

This is a React 18 practice project bootstrapped with [Create React App](https://github.com/facebook/create-react-app). It is a minimal JavaScript (not TypeScript) single-page application, currently displaying a "Hello World" message.

## Tech Stack

| Layer | Choice |
|---|---|
| UI framework | React 18.3.1 |
| Build tool | react-scripts 5.0.1 (CRA / webpack) |
| Testing | Jest + @testing-library/react + @testing-library/jest-dom |
| Styling | Plain CSS files (no CSS-in-JS, no modules) |
| Language | JavaScript (JSX) — no TypeScript |

## Repository Structure

```
react-practice/
├── public/               # Static assets served as-is
│   ├── index.html        # HTML shell; React mounts into #root
│   ├── manifest.json     # PWA manifest
│   └── robots.txt
├── src/
│   ├── index.js          # Entry point — createRoot + React.StrictMode
│   ├── index.css         # Global styles (body, code fonts)
│   ├── App.js            # Root component
│   ├── App.css           # App-level styles
│   ├── App.test.js       # Tests for App component
│   ├── reportWebVitals.js
│   └── setupTests.js     # Imports @testing-library/jest-dom matchers
├── package.json
└── CLAUDE.md             # This file
```

## Development Commands

```bash
npm start        # Dev server at http://localhost:3000 (hot reload)
npm test         # Jest in watch mode
npm run build    # Production build → build/
npm run eject    # One-way: eject CRA config (avoid unless necessary)
```

## Code Conventions

### Component Style
Use arrow function components assigned to `const`:

```js
const MyComponent = () => {
  return <div>...</div>;
};

export default MyComponent;
```

### Styling
Each component has a corresponding `.css` file imported at the top of the `.js` file. Global styles live in `src/index.css`.

```js
import './MyComponent.css';
```

Class names use PascalCase for the root element (e.g., `.App`) and kebab-case or camelCase for child elements.

### File Naming
- Components: `PascalCase.js` (e.g., `App.js`)
- Styles: same name as the component with `.css` extension (e.g., `App.css`)
- Tests: same name as the component with `.test.js` extension (e.g., `App.test.js`)

### Entry Point Pattern
`src/index.js` uses the React 18 `createRoot` API and wraps the app in `React.StrictMode`:

```js
const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

Do not remove `React.StrictMode` — it helps catch side-effect and lifecycle bugs during development.

## Testing

Tests use React Testing Library. Run once (no watch):

```bash
CI=true npm test
```

Test files live alongside the components they test (`App.test.js` next to `App.js`). Use `screen` queries and `@testing-library/user-event` for interactions.

## ESLint

ESLint is configured via `package.json` using the `react-app` preset. CRA runs it automatically during `npm start` and `npm run build`. No separate config file is needed.

## Git Branch

Active development branch: `claude/add-claude-documentation-urNB2`

Commit messages have been written in Japanese (e.g., `"HelloWorld を表示するよう修正"`). Follow the existing language convention of the repository when writing commit messages.

## What to Avoid

- Do not `eject` unless absolutely necessary — it is irreversible and removes the managed CRA upgrade path.
- Do not add TypeScript unless the project is explicitly converted (requires CRA TypeScript template or manual setup).
- Do not introduce CSS-in-JS libraries or CSS Modules without agreeing on a new styling convention first.
- Do not remove `React.StrictMode` from `src/index.js`.
