# Juan Zavaleta — Personal website

Responsive static portfolio for GitHub Pages, built with HTML, CSS, and JavaScript. No build step, database, paid hosting, or API keys.

## Publish from Windows

1. Create a NEW public GitHub repository named `firestorm12344.github.io` under `Firestorm12344`. This is separate from the existing profile repository `Firestorm12344`.
2. Clone the new repository:

```powershell
git clone https://github.com/Firestorm12344/firestorm12344.github.io.git
cd firestorm12344.github.io
code .
```

3. Copy the contents of the extracted website folder here: `index.html`, `.nojekyll`, `assets/`, and this README. The index must be at the repository root, not inside a second enclosing folder.
4. Publish the files:

```powershell
git add .
git commit -m "Add personal portfolio website"
git push -u origin main
```

If the empty repository's initial branch is not `main`, run `git branch -M main` before pushing.

5. In GitHub, open Settings → Pages. Select `Deploy from a branch`, then `main` and `/(root)`; save.
6. Your intended public address is `https://firestorm12344.github.io/`. It becomes available after successful deployment; this package has not been published automatically.

Official guidance: https://docs.github.com/en/pages/quickstart

## Local preview

Double-click `index.html`, or run:

```powershell
python -m http.server 8000
```

Open http://localhost:8000. Stop the server with Ctrl+C.

## Edit content

- Name, introduction, research, skills, and contact: `index.html`.
- Project data: the `projects` array at the bottom of `index.html`.
- Colors, layout, responsive breakpoints: the `<style>` section.
- CV: replace `assets/Juan_Arturo_Zavaleta_Cavero_CV.pdf` with the updated PDF using the same name. The included file is the original academic CV, not an expanded Data/Cloud CV.
- No unverified live-demo URLs are included. AirLima is described as in development.
- Illustrations are decorative and are not screenshots or measured project results.
- The website and included CV will be public when deployed.

## Features

- Mobile navigation and responsive layouts.
- Project filtering across Biomedical, Data & AI, and Software & Cloud.
- Accessible project-detail dialogs with keyboard dismissal and focus restoration.
- CSS animations with reduced-motion support.
- Local CV links and verified publication/repository links supplied in the conversation.
- No contact form pretending to send messages: contact uses email and LinkedIn.
