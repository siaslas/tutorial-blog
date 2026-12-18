# Tutorial Blog

An Astro learning project with page routes, layouts, and blog content. The existing homepage is a tutorial scaffold.

## Setup and usage

Requires Git, Node.js compatible with the checked-in Astro 5 dependency, and npm. Use Node.js 22.12+ for this checkout.

```bash
git clone https://github.com/siaslas/tutorial-blog.git
cd tutorial-blog
npm ci
npm run dev
```

Open the URL printed by Astro, normally <http://localhost:4321>. Edit routes in `src/pages/` and keep assets referenced by those pages alongside the project.

```bash
npm run build
npm run preview
```

The build writes `dist/`; preview serves that output locally. This repository does not define a deployment workflow; publish the generated `dist/` with a static host of your choice.
