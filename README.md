# Savio DCosta | Software Engineering Portfolio

My portfolio covers backend services and cross-platform web and mobile applications. It includes my work on Nike’s Transportation Management Portal, a connected motorcycle app at Lightning Motorcycles, and an accessibility-focused resource app at Santa Clara University’s Frugal Innovation Hub. It also lists my technical skills, projects, and education.

[Visit the portfolio](https://saviodcosta.github.io/) · [View my resume (PDF)](src/assets/Savio_DCosta_Resume.pdf)

## Run locally

Install Node.js LTS, which includes npm. From the repository root, run:

```sh
npm ci
npm start
```

Open [localhost:3000](http://localhost:3000) to preview the site. On Windows, reopen Git Bash after installing Node.js so it picks up the updated PATH. Run `node -v` and `npm -v` to confirm both are available.

## Update portfolio content

- Edit the bio, skills, experience, education, and projects in [`src/data/constants.js`](src/data/constants.js).
- Replace [`src/assets/Savio_DCosta_Resume.pdf`](src/assets/Savio_DCosta_Resume.pdf) to update the **View Resume (PDF)** button and the resume link in this README.

## Build and deploy

Run `npm run build` to generate the production site in `build/`. Run `npm run deploy` to rebuild and publish it to the `gh-pages` branch.
