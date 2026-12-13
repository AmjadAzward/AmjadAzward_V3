<div align="center">

<img src="./assets/banner.svg" alt="Amjad Azward — Portfolio V3, Software Engineering and Data Science" width="100%" />

<br />

[![Live on Vercel](https://img.shields.io/badge/Vercel-Live_Deployment-08111f?style=for-the-badge&logo=vercel)](https://amjadazward-v3.vercel.app/)
[![React](https://img.shields.io/badge/React_19-087ea4?style=for-the-badge&logo=react&logoColor=white)](#tech-stack)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](#tech-stack)
[![Vite](https://img.shields.io/badge/Vite_8-5545dc?style=for-the-badge&logo=vite&logoColor=white)](#tech-stack)
[![Pages](https://img.shields.io/badge/Pages-7-00856a?style=for-the-badge)](#explore-the-portfolio)

</div>

---

> [!IMPORTANT]
> **[Open the live portfolio on Vercel](https://amjadazward-v3.vercel.app/)**
>
> Start with [Projects](https://amjadazward-v3.vercel.app/portfolio) to explore my work, or visit [About](https://amjadazward-v3.vercel.app/about) for my education and experience.

## Overview

I’m Amjad Azward, a software developer studying computer science with data science. This third edition of my portfolio brings together projects ranging from a visual mind map editor to a healthcare data warehouse.

## Explore the portfolio

| Page | What you’ll find |
| --- | --- |
| [Home](https://amjadazward-v3.vercel.app/) | An introduction and shortcuts to my work |
| [About](https://amjadazward-v3.vercel.app/about) | My degree, internships and freelance experience |
| [Skills](https://amjadazward-v3.vercel.app/skills) | Languages, frameworks, databases and cloud tools |
| [Projects](https://amjadazward-v3.vercel.app/portfolio) | Software, data engineering and computer vision projects |
| [Certifications](https://amjadazward-v3.vercel.app/certifications) | Professional credentials |
| [Services](https://amjadazward-v3.vercel.app/services) | Development services I offer |
| [Contact](https://amjadazward-v3.vercel.app/contact) | Ways to reach me |

## Selected projects

- **Mind Map Builder** lets users arrange ideas visually and draw connections between them.
- **Detectify** uses YOLOv5 to identify objects in images.
- **MedSynora** brings clinical data together in a healthcare data warehouse.

## Color palette

| Color | Swatch | Where it appears |
| --- | --- | --- |
| Midnight | ![08111f](https://img.shields.io/badge/-%2308111f-08111f?style=flat-square) | Monogram background |
| Sky blue | ![249fff](https://img.shields.io/badge/-%23249fff-249fff?style=flat-square) | Browser icon accent |
| Indigo | ![5545dc](https://img.shields.io/badge/-%235545dc-5545dc?style=flat-square) | Banner gradient |
| Cyan | ![70e6ff](https://img.shields.io/badge/-%2370e6ff-70e6ff?style=flat-square) | Orbit lines and version label |
| Frost | ![f7f9fc](https://img.shields.io/badge/-%23f7f9fc-f7f9fc?style=flat-square) | Initials and title |

## Tech stack

React 19 and TypeScript power the interface. TanStack Start and Router generate the portfolio pages, Tailwind CSS 4 handles styling, and Vite 8 builds the site for Vercel.

## Run locally

With Bun installed, run the following commands.

```sh
git clone https://github.com/AmjadAzward/AmjadAzward_V3.git
cd AmjadAzward_V3
bun install --frozen-lockfile
bun run dev
```

Open [localhost on port 8080](http://localhost:8080). To check a change and build the production site, run these commands.

```sh
bun run typecheck
bun run lint
bun run build
```

## Maintenance

- Edit [portfolio data](./src/data/portfolio.ts) to update projects, skills and experience.
- Update [page components](./src/routes) and [shared styles](./src/styles.css) for layout changes.
- Keep the SVG, ICO and Apple touch icons in [public](./public) in sync.
- Replace the empty placeholder at `public/cv.pdf` with a current CV before sharing the download link.

Vercel builds the connected GitHub repository with `vite build` and serves `dist/client`. The [deployment configuration](./vercel.json) directs unmatched paths to the app shell.

---

<div align="center">

Designed and developed by **Amjad Azward**

[LinkedIn](https://www.linkedin.com/in/amjadazward) · [GitHub](https://github.com/AmjadAzward) · [Email](mailto:amjadazward693@gmail.com)

</div>
