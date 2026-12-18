# The Observatory

*A small window onto big ideas.*

The Observatory is a minimalist science-discovery homepage and personal research link library. It is designed to make it easy to encounter something interesting, follow the original source, and keep useful references within reach.

**Live site:** https://thesalexxx.github.io/Observatory/  
**Repository:** https://github.com/Thesalexxx/Observatory

## The experience

- **Discovery:** a curated science feature with context and a link to the original source.
- **Rabbit holes:** optional, hand-picked paths from an idea to deeper research and unexpected connections.
- **Detours and recent paths:** cross-subject discovery and a small history of what you have encountered.
- **Data transfer:** copy a local JSON backup and paste it into another Observatory installation.
- **Subjects:** narrow discovery by scientific area.
- **Reading Shelf:** keep discoveries worth returning to.
- **Quick Access:** a compact set of frequently used research and science-reading destinations.
- **Reference Library:** searchable, categorized links to journals, paper feeds, databases, reference works, and science journalism.
- **Themes:** dark by default, with a light option.
- **Keyboard shortcuts:** N for another discovery, D for a detour, S to save, and / to search references.

The guiding idea is simple: make curiosity easy to act on. The interface should feel minimal, engaging, a little amusing, and distinctly human—not like a generic AI dashboard. It should earn repeat visits through good discoveries and useful details, never through manipulative engagement tricks.

## Project structure

```text
.
├── index.html                     # The live website; keep it at the root
├── AGENTS.md                      # Product principles and coding guidance
├── README.md                      # This file
├── .nojekyll
├── .github/
│   └── workflows/
│       ├── deploy.yml             # GitHub Pages deployment
│       └── build-android.yml      # Android APK build
└── android/                       # Native Android WebView wrapper
    ├── README.md
    └── app/
```

The website is intentionally a single HTML file with inline CSS and vanilla JavaScript. There is no frontend framework, bundler, backend, account system, or app-side analytics.

## Website development

The root `index.html` is the source of truth for the website. GitHub Actions deploys that file to GitHub Pages when changes are pushed to `main`.

Keep the file at the repository root: `.github/workflows/deploy.yml` copies it into the Pages artifact. The Android source and repository documentation are not part of the deployed website.

When changing default Quick Access or Reference Library entries:

- Prefer direct article lists, recent-paper pages, subject feeds, and useful databases over generic publisher homepages.
- Keep research publications, discovery tools, reference material, and science journalism clearly differentiated.
- Preserve stable IDs and increment the collection version when default data changes. The migration must preserve user-created entries and customizations.

Most website changes do **not** require an Android rebuild. The APK opens the live website, so it receives the deployed HTML when the app loads or refreshes.

## Android app

The native Android app is a small WebView wrapper around the live website. It keeps Observatory pages inside the app and sends external links to the Android browser or relevant app. Its WebView storage is local to that app installation and is separate from browser storage or other devices. Use **Transfer data** to manually move a backup between installations; there is no cloud sync.

See [android/README.md](android/README.md) for the wrapper details and APK build instructions.

## Deployment

- **Website:** push a change to `index.html` on `main`; the **Deploy The Observatory** workflow publishes it to GitHub Pages.
- **Android APK:** changes under `android/` or to `.github/workflows/build-android.yml` trigger **Build Observatory Android App**. The workflow uploads a debug APK artifact named `observatory-android-debug-apk` (retained for 14 days). It can also be started manually from the Actions tab.

The APK is built for personal sideloading; this workflow does not publish to Google Play.

## Product and contribution principles

Read [AGENTS.md](AGENTS.md) before making changes. It defines the product direction, visual constraints, interaction principles, data-migration rules, and the boundary between the website and Android wrapper.

The short version: **minimal, curious, frictionless, characterful, and scientifically careful.** Prefer one thoughtful improvement over five generic features.
