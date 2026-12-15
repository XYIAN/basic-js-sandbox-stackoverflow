# basic-js-sandbox-stackoverflow

A scratch React (JavaScript) project where I wrote small, self-contained examples to answer questions on Stack Overflow.

**Status: frozen, not maintained.** This is a time capsule from late December 2023 to early January 2024 (first commit 2023-12-27, last commit 2024-01-02). It was bootstrapped with Create React App, which has since been deprecated, and its dependencies are intentionally left as they were. The source code is untouched.

## Stack (as it was)

- Create React App (`react-scripts` 5.0.1)
- React 18.2
- Syncfusion `@syncfusion/ej2-react-charts` ^24.1 (used for the sparkline example)

## Examples

| Path | What it is |
| --- | --- |
| `src/components/dynamicHeader/` | A sticky header that changes its background and text color depending on which page section is scrolled under it (scroll listener plus `data-color` attributes). Rendered by `src/App.js`. |
| `src/components/example/QuoteOfTheDay.jsx` | Fetches and shows a random quote from a public quotes API. That API is a third-party service and may no longer respond. |
| `src/components/example/MapExample.jsx` | Renders a list of radio buttons from an array with `.map()`, plus a "not listed" option. |
| `src/components/example/example.jsx` | Empty file. |
| `src/sparkline/` | A reusable wrapper around the Syncfusion `SparklineComponent` with a tooltip. |

The Stack Overflow questions these were written for are not recorded in this repo, so no links are given.

## Running it (may no longer work)

```sh
npm install
npm start
```

Only `DynamicHeader` is mounted in `src/App.js`; the other examples are components you would import there to try them. A current Node version may need legacy OpenSSL or peer-dependency flags with these old dependencies, and I have not tried to make that work.
