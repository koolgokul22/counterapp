# Vue Counter App

**A counter built with Vue 3: increase, decrease and reset, with the count kept between 0 and 20.**

![Vue.js](https://img.shields.io/badge/Vue_3-4FC08D?logo=vuedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

**[Live demo](https://gokulscounterapp.netlify.app/)**

## Features

- Increase, decrease and reset buttons
- Count stays within 0 to 20, using `v-if` to switch buttons off at the limits
- Single-file component (`App.vue`) with the Options API

## Getting started

```bash
git clone https://github.com/koolgokul22/counterapp.git
cd counterapp
npm install
npm run serve                   # http://localhost:8080
```

| Command | What it does |
|---|---|
| `npm run serve` | Dev server with hot reload |
| `npm run build` | Production build into `dist/` |
| `npm run lint` | Lint and fix files |

## Project structure

```
src/App.vue     counter template, logic and styles
src/main.js     creates the Vue app
```
