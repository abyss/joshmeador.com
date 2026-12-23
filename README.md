# joshmeador.com

Website for **Josh Meador**, Comedy Mentalist. Built and managed by [Mindreeder Consulting](https://consult.mindreeder.com).

---

## Tech Stack

- **[Hugo](https://gohugo.io)** — static site generator
- **[Tailwind CSS](https://tailwindcss.com)** — styling, built by Hugo (needs [Node.js](https://nodejs.org/))
- **[GitHub Pages](https://pages.github.com)** — hosting, deployed automatically on push to `main`

---

## Updating Content

Most content changes require editing a file and pushing to `main`. The site rebuilds and deploys automatically within ~1 minute.

### Upcoming Shows

Edit `data/schedule.yaml`. Each entry:

```yaml
- date: "May 1, 2026"
  venue: "Hubbard Inn"
  city: "Chicago, IL"
  time: "7:00 PM"
  type: "Dinner Show"
  label: '"Totally Mental!" Show'
  url: ""        # add a ticket URL to make the type badge a clickable link
```

Remove the entry when a show has passed. Leave `url` empty if there are no tickets to link.

### Client Reviews

Edit `data/reviews.yaml`. Each entry:

```yaml
- quote: "The review text goes here."
  name: "Reviewer Name"
  event_type: "Event Type"
  stars: 5
```

### Social Media Links

Edit `data/social.yaml`. Changes apply everywhere the icons appear (nav, contact, footer):

```yaml
instagram: "https://instagram.com/mentalmeador"
youtube:   "https://youtube.com/@mentalmeador"
facebook:  "https://facebook.com/mentalmeador"
linkedin:  "https://linkedin.com/in/mentalmeador"
```

### Page Copy & Section Text

Each section has its own content file under `content/sections/`. The body is plain Markdown; frontmatter holds structured fields like bullet points and button labels.

| Section | File |
|---|---|
| What to Expect | `content/sections/expect.md` |
| Private Parties | `content/sections/private-parties.md` |
| Corporate Events | `content/sections/corporate-events.md` |
| Theater & Stage | `content/sections/theater-stage.md` |

### Hero, Reviews, Schedule & Contact Copy

Short strings (headlines, subheadings, email address, URLs) live in `content/_index.md`.

---

## Local Development

Requires [Hugo](https://gohugo.io/installation/) (extended edition, v0.173.0, the version that the deploy workflow uses) and [Node.js](https://nodejs.org/).

```bash
npm install
hugo server
```

Open [http://localhost:1313](http://localhost:1313). The site hot-reloads on save.

To build the static output:

```bash
hugo
```

Output is written to `public/` (git-ignored).

---

## Deployment

Pushing to `main` triggers a GitHub Actions workflow (`.github/workflows/deploy.yml`) that builds the site and deploys it to GitHub Pages. No manual steps required.

---

*This site was built and is managed by [Mindreeder Consulting](https://consult.mindreeder.com).*
