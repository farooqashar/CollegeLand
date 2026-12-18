# College Land

A small Next.js app for browsing U.S. colleges and jumping to their websites. It loads the list of U.S. institutions from the public [Hipolabs Universities API](http://universities.hipolabs.com/) and lets you pick one from the list or at random.

Live site: https://college-land.vercel.app

## Features

- Landing page (`/`) with a link into the college list.
- College list (`/collegeMain`) fetched with Axios from `http://universities.hipolabs.com/search?country=United%20States`.
- "I am Feeling Lucky!" button that selects a random college.
- Detail view showing the selected college's country, country code, and a button to its website.

## Tech stack

- Next.js (pages router), React 18
- Material-UI v4 (`@material-ui/core`, `@material-ui/icons`, `@material-ui/lab`)
- Axios
- CSS Modules (`pages/app.module.css`)

## Running locally

Requires Node.js 20.9 or newer (`.nvmrc` pins 22).

```bash
npm install
npm run dev      # http://localhost:3000
```

Production build:

```bash
npm run build
npm start
```

## Project structure

```
pages/
  index.jsx            Landing page
  collegeMain.jsx      College list, API fetch, random pick
  collegeSelected.jsx  Selected college details
  app.module.css       Shared styles
public/                Favicon and static assets
```
