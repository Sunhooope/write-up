# Write Up

Static Mega Goal writing and mastery demo for GitHub Pages. `index.html` opens
the existing platform file without removing or renaming it.

## Security and privacy

- Role buttons only change the demo interface. There is no authentication,
  server-side authorization, encryption, or shared database.
- Workspace data is stored in this browser's `localStorage`. Do not enter real,
  identifiable, or sensitive student information.
- Backup imports are size-limited and validated before replacing browser data.
- Tailwind CSS is generated and served locally; the app does not load executable
  scripts, fonts, or styles from third-party CDNs at runtime.

This static site is not suitable for real student records. Real deployment
requires authenticated accounts and access checks enforced by a backend.

## Rebuild the stylesheet

After editing Tailwind classes, regenerate the committed stylesheet with the
fixed Tailwind CLI version:

```sh
npx --yes tailwindcss@3.4.17 --input tailwind.input.css --output tailwind.css --minify --content '*.html'
```

GitHub Pages is configured to publish the repository root from `main`.
