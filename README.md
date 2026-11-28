# Student Portfolio

A static, three-page personal portfolio for the SITE 1101 individual project. It includes a home introduction, an interactive learning journey, and cards for a hardware logic gates circuit, Hour of Code, and robotics.

## Run locally

Open `index.html` in a browser, or use VS Code's Live Server extension to preview the pages while editing.

## Project structure

```text
index.html          Home
about.html          Learning journey
projects.html       Project cards
css/style.css       Shared layout, responsive styles, and avatar animation
js/main.js          Navigation, project-image fallback, and journey scrolling
images/             Profile and project artwork
```

The About journey uses the mouse wheel or regular page scrolling to move its landscape sideways. The student avatar stays centered and walks while the milestones pass by.

## Personalize before publishing

- The Home page uses `images/profile.jpg` for the student portrait.
- The Projects page uses `images/project1.png` for the hardware logic gates circuit, `images/project2.jpg` for the Hour of Code workshop, and `images/project3.jpg` for the LEGO Mindstorms EV3 line-following robot.
- Update the first-person descriptions and course notes to match your own experience.
- The footer links to this repository: `M-Ismayilzada/Personal-Website-Project-4-SITE-1101`. Update that URL if you publish the site under a different repository.

This is a static site and does not require a build step or package installation.