<p align="center">
  <a href="https://roadmap.sh">
    <img src="https://roadmap.sh/manifest/apple-touch-icon.png" alt="roadmap.sh logo" width="100" height="100">
  </a>
</p>

# My roadmap.sh projects

Small projects I build to practice specific concepts. Some are command-line tools, some have a web interface. I keep them here so the implementations and what I learned are in one place.

These are learning projects, separate from the products I ship. They are my implementations of project ideas from [roadmap.sh](https://roadmap.sh/projects), not official roadmap.sh projects.

## Implemented

| Project | What it does | What I practiced | Project brief |
| --- | --- | --- | --- |
| [Cookie consent](projects/cookie-consent) | Shows a dismissible cookie popup and remembers acceptance | DOM events, localStorage, Flexbox, spacing, and fixed positioning | [Brief](https://roadmap.sh/projects/cookie-consent) |
| [Unit converter](projects/unit-converter) | Converts length, weight, and temperature with a pencil-style interface | DOM events, input handling, conversion formulas, and CSS | [Brief](https://roadmap.sh/projects/unit-converter) |
| [GitHub activity CLI](projects/github-activity-cli) | Prints a user's public GitHub activity | HTTP requests, JSON, CLI arguments, and API errors | [Brief](https://roadmap.sh/projects/github-user-activity) |
| [GitHub trending CLI](projects/github-trending-cli) | Finds recently created repositories with the most stars | Query parameters, date ranges, argparse, and API limits | [Brief](https://roadmap.sh/projects/github-trending-cli) |
| [Task tracker CLI](projects/task-tracker-cli) | Adds, updates, lists, and marks tasks stored in JSON | CRUD, file persistence, identifiers, and timestamps | [Brief](https://roadmap.sh/projects/task-tracker) |
| [URL shortener](projects/url-shortener) | Stores a URL behind a short code and redirects visitors | Flask routes, SQL, persistence, request validation, and redirects | [Brief](https://roadmap.sh/projects/url-shortening-service) |
| [Blog post page](projects/blog-post-page) | Presents a personal article with semantic HTML and images | Article structure, navigation, figures, and CSS | [Brief](https://roadmap.sh/projects/blog-post-page) |

## Structure

```text
projects/
  cookie-consent/
  unit-converter/
  github-activity-cli/
  github-trending-cli/
  task-tracker-cli/
  url-shortener/
  blog-post-page/
assets/
```

Each project has its own setup instructions and a short learning note. Existing standalone GitHub repositories stay available; this repository collects the implementations without removing them.

## Adding the next project

Create a folder under `projects/`, include the implementation and dependencies, and add a README covering what it does, how to run it, what I practiced, and what remains rough. Add it to the table above.

Project logos can live under `assets/<project-name>/` when I make them. No placeholder logos are included for now.
