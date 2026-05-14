# CLAUDE.md — react-practice

## Project Overview

A minimal React learning project bootstrapped with [Create React App](https://github.com/facebook/create-react-app). The app currently renders a simple "Hello World" page and serves as a starting point for React experimentation.

- **Owner:** Nay Zaw Aung (NayZaw)
- **Language:** JavaScript (JSX)
- **Framework:** React 18
- **Toolchain:** Create React App (react-scripts 5.0.1)

---

## Repository Structure

```
react-practice/
├── public/                  # Static assets served without processing
│   ├── index.html           # HTML shell; React mounts into <div id="root">
│   ├── favicon.ico
│   ├── logo192.png
│   ├── logo512.png
│   ├── manifest.json        # PWA manifest
│   └── robots.txt
├── src/
│   ├── App.js               # Root component — edit this to build features
│   ├── App.css              # Styles scoped to App component
│   ├── App.test.js          # Unit tests for App (see Known Issues below)
│   ├── index.js             # ReactDOM entry point; mounts App in StrictMode
│   ├── index.css            # Global styles
│   ├── logo.svg             # React logo SVG
│   ├── reportWebVitals.js   # Web Vitals measurement utility
│   └── setupTests.js        # Jest setup — imports @testing-library/jest-dom matchers
├── package.json
├── package-lock.json
└── CLAUDE.md                # This file
```

---

## Development Commands

| Command           | Description                                          |
|-------------------|------------------------------------------------------|
| `npm start`       | Start dev server at http://localhost:3000 (hot reload) |
| `npm test`        | Run tests in interactive watch mode                  |
| `npm run build`   | Production build output to `build/`                  |
| `npm run eject`   | Eject CRA config (one-way, irreversible)             |

> **Never run `npm run eject`** unless you have a specific reason. It exposes the full Webpack/Babel config and cannot be undone.

---

## Key Files

### `src/index.js`
Entry point. Creates a React root and renders `<App />` inside `React.StrictMode`. Do not add feature code here — keep it as the mount point only.

### `src/App.js`
The root component. Currently renders a `<div className="App">` containing `<p>Hello World</p>`. This is the primary file to modify when adding new UI or routing.

```jsx
const App = () => {
  return (
    <div className="App">
      <p>Hello World</p>
    </div>
  );
}
```

### `src/App.css`
Contains `.App`, `.App-logo`, `.App-header`, `.App-link` classes and a spin keyframe animation. Update or replace as the UI evolves.

### `src/setupTests.js`
Imports `@testing-library/jest-dom` so custom DOM matchers (e.g. `toBeInTheDocument`) are available in all test files automatically.

---

## Code Conventions

- **Functional components** using arrow function syntax (not class components).
- **ES module** imports/exports throughout.
- **React 18 `createRoot` API** — do not use the legacy `ReactDOM.render`.
- `React.StrictMode` is enabled; avoid side effects in render cycles.
- Component filenames use **PascalCase** (e.g. `App.js`).
- CSS files are co-located next to the component they style (e.g. `App.css` alongside `App.js`).
- No TypeScript — plain `.js` / `.jsx` files only (can be added later without ejecting via `react-scripts`).

---

## Testing

- Framework: **Jest** + **React Testing Library**
- Test files: `*.test.js` co-located with the component under test
- Run a single test file: `npm test -- --testPathPattern=App`
- Test utilities provided by `@testing-library/react` (`render`, `screen`) and `@testing-library/user-event`

### Known Issue: Stale Test

`src/App.test.js` currently asserts the presence of a "learn react" link, which was removed when `App.js` was updated to display "Hello World". The test will **fail** until it is updated:

```js
// Current (broken):
const linkElement = screen.getByText(/learn react/i);

// Fix — update to match actual rendered content:
const element = screen.getByText(/hello world/i);
```

---

## Branch & Workflow Conventions

- **Default branch:** `main`
- **Feature branches:** `claude/add-claude-documentation-3w0h6` (AI-assisted work) and similar namespaced branches
- Commit messages have been written in Japanese (e.g. `HelloWorld を表示するよう修正`); either language is acceptable
- No CI/CD pipeline is configured yet

---

## Dependencies

| Package                        | Version   | Purpose                          |
|-------------------------------|-----------|----------------------------------|
| `react`                        | ^18.3.1   | UI library                       |
| `react-dom`                    | ^18.3.1   | DOM renderer                     |
| `react-scripts`                | 5.0.1     | CRA build toolchain              |
| `@testing-library/react`       | ^13.4.0   | Component testing utilities      |
| `@testing-library/jest-dom`    | ^5.17.0   | Custom DOM matchers for Jest     |
| `@testing-library/user-event`  | ^13.5.0   | User interaction simulation      |
| `web-vitals`                   | ^2.1.4    | Performance metrics              |

---

## What to Do Next

This is a blank-slate practice project. Common next steps:

1. **Fix the stale test** in `src/App.test.js` (see Known Issues above).
2. **Add a router** (`react-router-dom`) if building multiple pages.
3. **Add state management** if needed (React context, Zustand, Redux, etc.).
4. **Configure linting** beyond the default `react-app` ESLint config.
5. **Add TypeScript** by renaming files to `.tsx` / `.ts` — CRA supports this without ejecting.
