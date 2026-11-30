# Cities Comparing Research Platform

**[Open Cities Comparing Research Platform](https://leonardocamargorossato.github.io/CitiesComparing-ResearchPlatform/)**

V0 of a local/static research platform for organizing and presenting research in Econophysics, Visual Analytics and Data Science.

## Live Research Platform

https://leonardocamargorossato.github.io/CitiesComparing-ResearchPlatform/

Repository: https://github.com/LeonardoCamargoRossato/CitiesComparing-ResearchPlatform

## Stack

- React
- Vite
- React Router (`HashRouter`)
- lucide-react icons
- CSS

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

The Vite `base` is configured as `/CitiesComparing-ResearchPlatform/` and routing uses `HashRouter`, matching the GitHub Pages project-site path.

## Deployment

GitHub Actions builds the Vite application and deploys `dist/` to the repository's standard GitHub Pages project site.

The expected public routes retain hash-based navigation, for example:

```text
https://leonardocamargorossato.github.io/CitiesComparing-ResearchPlatform/#/research
https://leonardocamargorossato.github.io/CitiesComparing-ResearchPlatform/#/toolkit
https://leonardocamargorossato.github.io/CitiesComparing-ResearchPlatform/#/notebooks
https://leonardocamargorossato.github.io/CitiesComparing-ResearchPlatform/#/about
```

## Pages

- Home
- Research Hub
- Interactive Notebooks
- Analysis Toolkit
- Python Engine / API
- About

## Assets to add manually

Place the following files in the existing folders:

```text
public/assets/images/Graphical_Abstract.png
public/assets/docs/Dissertacao_Econofisica_LeonardoRossato.pdf
public/assets/docs/Apresentacao_Streamlit_App_VisualAnalytics.pdf
```

The folders are already included in this project. The source code references these exact relative paths.

## V0 architecture

V0 is a local/static frontend architecture. The Python computational backend will be integrated in future versions.

The current Python Engine / API page is documentation-only; no backend is required for V0 navigation or build.

## Related Portfolios

**Personal Technical Portfolio:** https://leonardocamargorossato.github.io/LCR-SolutionsArchitecture-IA-Quantum/#/

**Cities Comparing Research Platform:** https://leonardocamargorossato.github.io/CitiesComparing-ResearchPlatform/
