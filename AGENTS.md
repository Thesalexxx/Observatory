# AGENTS.md — The Observatory

This file is the product and engineering guide for anyone (human or AI) changing this repository. Read it before editing the app.

## 1. What we are making

The Observatory is a personal science-discovery desk: a quiet, curious place to encounter a good idea, follow it to its source, and keep useful paths close.

It should feel like opening an observatory window, not opening another productivity dashboard.

The site is also the browser homepage and the content surface inside a small native Android WebView wrapper. The website is the product; the Android app is a lightweight window onto the live website.

## 2. Product compass

The experience should be:

- **Minimal:** only show what earns its place. Keep the interface legible, calm, and uncluttered.
- **Engaging:** make discovery rewarding. A good surprise, a sharp introduction, or an unexpectedly useful link is better than a wall of options.
- **Frictionless:** obvious actions, short paths, sensible defaults, immediate feedback, and no needless setup.
- **Fun and amusing:** use personality, subtle wit, small moments of delight, and occasional surprise. Be playful without turning every sentence into a joke.
- **Creative, not generic:** prefer specific editorial choices and distinctive details over familiar AI/SaaS patterns.
- **Scientifically serious:** curiosity can be playful; claims, sources, and descriptions must remain accurate.

### The engagement rule

Optimize for **voluntary return because the experience is interesting and useful**, not for time-on-site, compulsive checking, or endless consumption.

Do not add dark patterns, artificial urgency, streak pressure, manipulative notifications, infinite-scroll traps, or gamification whose only purpose is to keep someone clicking. Delight should respect the reader's attention.

## 3. Voice and content

Write like a scientifically literate human with taste:

- Clear, concrete, curious, warm, and occasionally witty.
- Intelligent without sounding pompous; playful without sounding childish.
- Prefer a strong specific sentence to generic motivational copy.
- Do not use filler such as “Unlock your potential”, “In today's fast-paced world”, or empty AI-style enthusiasm.
- Never pretend the app is an AI assistant or give it a generic chatbot personality.
- Avoid invented facts, fake activity, fake live data, and unsupported claims.

For resources and discoveries:

- Link directly to the useful thing: recent articles, paper lists, subject feeds, datasets, documentation, or the actual resource.
- Do not use publisher “About”, mission, marketing, or generic homepage pages when a useful content page exists.
- Distinguish primary research, review articles, preprints, research discovery tools, reference material, and science journalism. They are not interchangeable.
- Keep descriptions short and tell the reader what they will find there.
- Treat news and explainers as routes into research, not substitutes for checking the original paper.
- Prefer stable canonical URLs. Avoid tracking parameters in saved defaults.
- Do not add piracy/shadow-library destinations or questionable download mirrors.

## 4. Experience and interaction principles

- The first screen should offer a clear reason to stay: one interesting discovery and a small number of useful next steps.
- Keep navigation shallow. Common actions should be visible and self-explanatory.
- Make interactions feel responsive: useful hover/focus states, immediate save/edit feedback, and no needless confirmation dialogs.
- Prefer progressive disclosure over showing every control at once.
- Keep Quick Access curated and compact. The Reference Library can be broader because it is searchable and categorized.
- Preserve the distinction between discovery, research literature, reference tools, and journalism.
- Empty states should be helpful and human, not generic.
- Do not add features merely because other dashboards have them. Every feature must solve a real reader problem.
- A “Rabbit Hole” is an editorial path, not an algorithmic recommendation feed. Add one only when there are genuine, useful connections; label primary research, explainers, and related discoveries honestly.
- “Take a detour” should move to a meaningfully different subject, not simply reshuffle the same field.
- Keep “Recently encountered” and keyboard shortcuts quiet and discoverable. Current shortcuts are N (next), D (detour), S (save), and / (reference search); shortcuts must never intercept typing in form fields.

## 5. Visual direction

- Preserve the existing Observatory identity: editorial minimalism, current typography, muted earthy palette, spacing, layout philosophy, and restrained visual language.
- Dark mode is the default. Preserve a clear, usable light mode too.
- Do not redesign the app into a generic SaaS dashboard, card grid, admin panel, or template-looking landing page.
- Avoid gratuitous gradients, glassmorphism, oversized decorative icons, emoji decoration, badges, and visual noise.
- Use motion sparingly and purposefully. Respect `prefers-reduced-motion`.
- Maintain readable contrast, keyboard access, visible focus, semantic HTML, and usable mobile layouts.
- Make visual changes in context; do not introduce a new design system for a small feature.

## 6. Technical boundaries

### Website

- `index.html` at the repository root is the deployed website entry point. **Do not move it.**
- The website is intentionally a small, single-file HTML/CSS/vanilla-JavaScript app.
- Do not introduce a framework, bundler, dependency, backend, database, account system, or API requirement without a clear user-approved reason.
- Keep the site fast, static, inexpensive to host, and easy to maintain.
- Keep user data local. The current app uses browser storage; do not silently change its storage model or imply that data syncs between devices. The copy/paste backup is a manual transfer path, not synchronization.
- Preserve existing features unless a change is explicitly intended: discovery, subject selection, Reading Shelf, Quick Access, Reference Library, and theme preference.

### State and migrations

- Stable IDs are part of the stored-data contract. Do not casually rename or reuse existing IDs.
- Default Quick Access and Reference Library entries are seeded into local storage. When changing defaults, increment `DEFAULT_COLLECTION_VERSION` and implement a one-time migration.
- A migration must preserve user-created entries, user-customized links, saved reading items, history, and explicit theme preference.
- A user's removed default entry should not reappear on every page load. New defaults should be added only through a deliberate versioned migration.
- Test migration from the previous collection version, including at least one custom item and a customized built-in URL.
- `DISCOVERY_COLLECTION_VERSION` controls the saved discovery deck. Bump it when the curated discovery set changes so old decks are rebuilt once; preserve saved items and history for IDs that still exist.
- `referenceExpandedCategories` stores the user's open Reference Library groups. Keep it separate from the seeded reference list so category display preferences survive resource edits.
- The “Transfer data” feature exports a versioned `the-observatory-backup` JSON payload and restores it from pasted text. Keep the payload format stable; make a deliberate format-version change if its structure changes. Import replaces the current local state only after confirmation.

### Android wrapper

- The Android project lives in `android/`. It is a native Android shell containing a WebView, not a second implementation of the website.
- The APK loads the deployed URL: `https://thesalexxx.github.io/Observatory/`. It does not bundle `index.html`.
- The wrapper enables JavaScript and DOM storage so the website works, but it does not expose a JavaScript bridge.
- Observatory navigation stays inside the WebView; external destinations are handed to the appropriate Android app/browser.
- Website-only changes normally do **not** require an APK rebuild. The app reads the live deployed HTML when opened/refreshed.
- If the site host or path changes, update `HOME_URL`, `SITE_HOST`, and `SITE_PATH` in `MainActivity.java` together.
- Rebuild the APK when native wrapper code, Android resources, or Android build configuration changes.

## 7. Repository and deployment map

```text
.
├── index.html                     # Live website; must remain at repository root
├── AGENTS.md                      # Product and engineering rules
├── README.md                      # Project overview and maintainer guide
├── .nojekyll                      # GitHub Pages static-site marker
├── .github/
│   └── workflows/
│       ├── deploy.yml             # Publishes root index.html to GitHub Pages
│       └── build-android.yml      # Builds the native Android APK
└── android/                       # Native WebView wrapper project
    ├── README.md
    └── app/
```

- `deploy.yml` copies only the root `index.html` into the Pages artifact. Keep Android sources and repository documentation out of the deployed site.
- `build-android.yml` builds the debug APK when Android sources or that workflow change, and can also be run manually.
- Keep workflow files inside `.github/workflows/`. Do not leave duplicate workflow copies at the repository root.

## 8. Working rules

Before changing something:

1. Inspect the existing implementation and follow its established patterns.
2. Identify the smallest change that solves the actual problem.
3. Consider the website and Android wrapper together only when the change crosses that boundary.
4. Preserve user data and backwards compatibility.

After changing something:

- Check HTML structure and JavaScript syntax.
- Check responsive layout, keyboard/focus behavior, and both themes when UI changes.
- Check links and labels when resource defaults change.
- Exercise local-storage migrations when defaults or stored data change.
- Run the Android CI build when native Android code or build configuration changes.
- Verify that the GitHub Pages workflow still publishes the root website.
- Report what was changed and what was actually tested. Never claim an unrun test passed.

When in doubt, choose the smaller, clearer, more distinctive solution. The goal is not to make The Observatory look busy. The goal is to make the next interesting thing feel close.
