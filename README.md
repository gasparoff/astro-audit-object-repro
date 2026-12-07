# Astro dev toolbar audit: `<object>` with `title` reproduction

1. `npm install`
2. `npm run dev` and open the page
3. Open the Audit app in the dev toolbar

Both `<object>` elements are reported as "Required attributes missing", although one has a `title` and the other an `aria-label`.
