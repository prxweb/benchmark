# Benchmark Construction Corporation — design preview

A single-page design preview built by **[Parallex Web Studio](https://parallexweb.com)**
for Benchmark Construction Corporation (Notre-Dame-de-Grâce, Montréal).

> This is a **sample / design preview**, not the business's official or live
> website, and it is not affiliated with or endorsed by Benchmark Construction
> Corporation. The site says so in a modal on load and in the footer.

**Live:** https://parallellife.github.io/benchmark/

## What's in here

- `index.html` — the entire site: markup, inline CSS and inline JS, no build step.
  Bilingual (EN default / FR) via a `data-i18n` dictionary in the inline script.
- `photos/` — web-optimized project photography supplied by the business,
  plus `hero.jpg`.
- `Logo.png`, `emblem.png` — brand marks, used **as-is**. Both carry a large
  transparent canvas margin; it's discounted in CSS by the `.logo-crop` /
  `.emblem-crop` boxes rather than by editing the files.

Client reviews are reproduced verbatim and each stays in the language its author
wrote it in — the language toggle does not translate them.

## Tooling

`npm install` once (for `sharp`), then:

```
node serve.mjs        # static server — picks a free port, writes .devport
node qa.mjs           # assertion-first QA harness (PASS/FAIL/SKIP)
node screenshot.mjs   # screenshots via Playwright/Edge (reads .devport)
node prep-assets.mjs  # asset pipeline (photos, hero crop, logo inspection)
```

`qa.mjs` covers console errors, broken images, horizontal overflow at six
viewports in both languages, disclaimer-modal fit, hamburger-menu reachability
and the gallery lightbox.

## Credits

Project photography supplied by the business. Supporting photography by
Yasemin K., Mockup Photos and Ally Griffin on [Unsplash](https://unsplash.com).
