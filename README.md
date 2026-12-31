# Aria

<img src="./thumbnail.png" style="width:100%; height:auto" />

The Aria template for DevDojo.

A refined personal portfolio and blog: Inter, hairline rules, a day/night toggle, a project grid, and five ready-to-edit posts.

Four pages: Home, Posts, Projects and About.

It is written in the HTML syntax of
[DevDojo Framework](https://github.com/thedevdojo/framework).

## What is in it

```
public/              served as it is: js, favicon.svg, robots.txt
src/
  pages/             one file for each page
    post/[post.slug].html           one page for each entry of post
  components/
    layouts/main.html              the page frame: head, nav, footer
    sections/                      the sections pages are made of
    home/                          smaller parts the sections use
    about-experience.html, button-secondary.html, button.html and the rest  parts every page shares
  data/
    collections/*.json             experiences, menu, post, projects
  css/site.css       the theme: colours, type and motion
template.json        how DevDojo lists the template
thumbnail.png        the picture DevDojo shows for it
```

A section is a file in `src/components/sections/`. It names what it takes in
`<Props />`, and the `.yml` beside it says how DevDojo's editor shows those
fields.

## Running it

With the `devdojo` command from DevDojo Framework:

```bash
devdojo serve
```

serves the site at `http://localhost:8000` and reloads the page as you edit.

```bash
devdojo lint .
```

checks every page and prints anything that does not compile.
