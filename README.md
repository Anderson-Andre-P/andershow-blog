<!---
Titulo: Andershow Blog
Nome do repositório: andershow-blog
Data do upload: 02.07.23
Cor do badge: 2563eb
-->

<h1 align="center" id="top">Andershow Blog</h1>

<p align="center">
  <a href="https://github.com/Anderson-Andre-P/andershow-blog">
    <img alt="Made by Anderson André" src="https://img.shields.io/badge/-Github-2563eb?style=for-the-badge&logo=Github&logoColor=white&link=https://github.com/Anderson-Andre-P" />
  </a>
  <a href="https://www.linkedin.com/in/anderson-andre-pereira/">
    <img alt="Anderson André" src="https://img.shields.io/badge/-Anderson%20André-2563eb?style=for-the-badge&logo=Linkedin&logoColor=white" />
  </a>
  <img alt="Repository size" src="https://img.shields.io/github/repo-size/Anderson-Andre-P/andershow-blog?style=for-the-badge&label=Repo%20Size:&labelColor=2563eb&color=2563eb">
</p>

<p align="center">
  <img alt="Upload date" src="https://img.shields.io/badge/andershow--blog-02.07.23-2563eb?style=for-the-badge&labelColor=2563eb">
  <img alt="GitHub last commit" src="https://img.shields.io/github/last-commit/Anderson-Andre-P/andershow-blog?style=for-the-badge&label=last%20commit:&labelColor=2563eb&color=2563eb">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-2563eb?style=for-the-badge&labelColor=2563eb&color=2563eb">
</p>

<p align="center">
  <a href="#about">About</a> &#xa0; | &#xa0;
  <a href="#technologies">Technologies</a> &#xa0; | &#xa0;
  <a href="#how-to-contribute">How to Contribute</a> &#xa0; | &#xa0;
  <a href="#executing-project">Executing Project</a> &#xa0; | &#xa0;
  <a href="#license">License</a> &#xa0; | &#xa0;
  <a href="https://github.com/Anderson-Andre-P" target="_blank">Author</a>
</p>

<p align="center"><b>English</b> &#xa0; | &#xa0; <a href="README-pt-BR.md">Português (Brasil)</a></p>

## About

Personal site, portfolio and blog of Anderson Eleutério, a mobile engineer
working mostly with Flutter. It brings together the projects (with case
studies), professional experience, LinkedIn recommendations and articles on
mobile development, web development and software architecture.

Site: [anderson-andre.netlify.app](https://anderson-andre.netlify.app)

It started from the
[tailwind-nextjs-starter-blog](https://github.com/timlrx/tailwind-nextjs-starter-blog)
template and was reshaped into a portfolio. What sets it apart from the
template:

- **Bilingual.** English (`en-US`, the default, no URL prefix) and Brazilian
  Portuguese (`pt-BR`, under `/pt-BR`). Every post, case study, bio and piece
  of interface text exists in both languages.
- **Portfolio first.** The home page shows featured projects, experience,
  recommendations and skills before the latest posts.
- **No paging.** The blog index has client-side search, topics, tag and
  reading-time filters and sorting, all kept in the URL so a filtered view can
  be shared.
- **Generated link previews.** A build script draws an Open Graph image for
  every page, post and project in each language.

The site is fully static: every page is generated at build time from the
files in `data/`. There is no database and no server-side code at runtime.

#### How it works

The content lives in `data/`, one folder per language. At build time, Next.js
reads it with `getStaticProps` / `getStaticPaths` and writes static HTML. A
few scripts run around `next build` to produce files the pages need.

```mermaid
flowchart LR
  A["data/blog/LOCALE/*.mdx"] --> B["gray-matter: frontmatter"]
  A --> C["mdx-bundler + remark/rehype"]
  B --> D["Lists, tags, filters, RSS"]
  C --> E["Post page"]
  F["data/*.js"] --> G["Home, projects, about"]
  H["generate-og-images.mjs"] --> I["public/static/images/og"]
  J["next build"] --> K["generate-sitemap.js"] --> L["public/sitemap.xml"]
```

**1. Build order.** `yarn build` runs three steps in sequence:

| Step | Command | Output |
| --- | --- | --- |
| Link preview images | `node ./scripts/generate-og-images.mjs` | `public/static/images/og/<locale>/...png` |
| Static site | `next build` | `.next/`, plus RSS feeds written as a side effect (see below) |
| Sitemap | `node ./scripts/generate-sitemap` | `public/sitemap.xml` |

All three outputs are in `.gitignore`. They are always rebuilt, never committed.

**2. Languages.** `next.config.js` declares the locales `en-US` (default) and
`pt-BR` with Next's own `localeDetection` turned off, because Next would also
send `pt-PT` browsers to Portuguese. Instead:

- `components/LocaleRedirect.js` runs once on the first page load. If the
  browser's first language is exactly `pt-br`, it moves the visitor to the
  same page under `/pt-BR`; any other language stays in English.
- The EN/PT switch (`components/LanguageSwitch.js`) links to the same page in
  the other language and stores the choice in the `NEXT_LOCALE` cookie for a
  year. When that cookie exists, the browser language is ignored.
- Interface text comes from `data/i18n.js` through `useT()` (`lib/i18n.js`).
- Translated data uses `{ 'en-US': '...', 'pt-BR': '...' }`. `localize()`
  (`lib/locales.js`) picks the value for the locale and falls back to English.

The list of locales is repeated in `next.config.js`, `lib/locales.js`,
`scripts/generate-sitemap.js` and `scripts/generate-og-images.mjs`. Keep them
in sync.

**3. Loading MDX.** `lib/mdx.js` does two kinds of reads:

- `getAllFilesFrontMatter(folder)` only parses the frontmatter with
  `gray-matter`. It skips drafts (`draft: true`), computes reading time
  (`readingMinutes`, from the raw Markdown, rounded, at least 1 minute) and
  sorts posts by `date`, then `lastmod`, then slug, so posts with the same date
  always come in the same order. This feeds every list, filter and feed.
- `getFileBySlug(folder, slug)` compiles one file with `mdx-bundler` (esbuild).
  The plugins, in order:

| Stage | Plugin | What it does |
| --- | --- | --- |
| remark | `remark-extract-frontmatter` (local) | Reads the YAML frontmatter |
| remark | `remark-toc-headings` (local) | Collects headings into a table of contents |
| remark | `remark-gfm` | Tables, task lists, strikethrough |
| remark | `remark-code-title` (local) | ` ```js:file.js ` shows `file.js` as a title above the block |
| remark | `remark-footnotes` | Footnotes, including inline ones |
| remark | `remark-math` | `$...$` math |
| remark | `remark-img-to-jsx` (local) | Local images become `<Image>` with their real width and height |
| rehype | `rehype-slug`, `rehype-autolink-headings` | Anchors on headings |
| rehype | `rehype-katex` | Renders math |
| rehype | `rehype-citation` | Citations from `data/references-data.bib` |
| rehype | `rehype-prism-plus` | Syntax highlighting |
| rehype | `rehype-preset-minify` | Minifies the output |

MDX files can use the components exported by `components/MDXComponents.js`
(`Image`, `TOCInline`, `Screenshots`, plus custom `a` and `pre`). The
`layout` field of the frontmatter picks the layout file in `layouts/`; posts
default to `PostLayout`.

**4. Frontmatter.** Fields the code reads:

| Field | Used for |
| --- | --- |
| `title`, `summary` | Lists, SEO, RSS, search |
| `date` | Sorting, RSS `pubDate`. ISO date, optionally with time |
| `lastmod` | Tie-breaker when two posts share a `date` |
| `tags` | Tag pages, topics, filters, RSS categories |
| `draft` | `true` hides the post from lists, tags, RSS and sitemap |
| `authors` | Files in `data/authors/<locale>/`. Defaults to `['default']` |
| `series` | Groups posts. Previous/next become the neighbouring parts |
| `images` | Ignored: the generated Open Graph image replaced it |
| `canonicalUrl` | Canonical link; the post is left out of the sitemap |
| `layout` | Layout file name; defaults to `PostLayout` |

A draft still gets a page (all files become paths), but it shows only
"Under Construction" instead of the content.

**5. Series and previous/next.** In `pages/blog/[...slug].js`, if a post has
`series`, previous and next are the neighbouring posts of the same series. At
either end of the series they fall back to the neighbouring posts of the full
list, so the first part still points to what came before it. The layout labels
them "previous/next part" or "older/newer" accordingly.

**6. Tags.** `lib/tags.js` turns every tag into a slug with `kebabCase`
(`State Management` -> `state-management`) and counts posts per tag, per
language. `/tags` lists them by count; `/tags/<slug>` lists the posts.
Portuguese posts use Portuguese tag names, so each language has its own tags.

**7. Blog index (search, filters, no pagination).** `layouts/ListLayout.js`
receives every post and filters them in the browser:

| Control | Rule |
| --- | --- |
| Search (`q`) | Case-insensitive text match in title, summary and tags |
| Topic (`topic`) | A post is in a topic if it has any of the topic's tags (`data/blogTopics.js`, tags in both languages) |
| Tag (`tag`) | Exact tag |
| Reading time (`length`) | short: under 5 min; medium: 5 to 10 min; long: over 10 min |
| Sort (`sort`) | newest (default), oldest, shortest, longest, title |
| View (`view`) | grid (default) or list, also saved in `localStorage` |

Non-default values are written to the query string with a shallow
`router.replace`, so a filtered view is a shareable link. Old numbered pages
(`/blog/page/:page`) redirect permanently to `/blog`. Tag pages use the same
layout with sort and view only.

**8. RSS feeds.** There is no separate script: the feeds are written during
`next build`, inside `getStaticProps`, by `lib/generate-rss.js`.

| Feed | Written by | File |
| --- | --- | --- |
| All English posts | any English post page | `public/feed.xml` |
| All Portuguese posts | any Portuguese post page | `public/feed.pt-BR.xml` |
| One tag, English | `/tags/<tag>` | `public/tags/<tag>/feed.xml` |
| One tag, Portuguese | `/pt-BR/tags/<tag>` | `public/pt-BR/tags/<tag>/feed.xml` |

**9. Sitemap.** `scripts/generate-sitemap.js` runs after `next build`. For
each locale it adds the top-level pages in `pages/`, every case study, every
published post that has no `canonicalUrl`, and every tag that has a feed in
`public/`. That last part is why it must run after the build.

**10. Link preview images.** `scripts/generate-og-images.mjs` draws
1200x630 PNG cards with [satori](https://github.com/vercel/satori) and
`@resvg/resvg-js`, using the Inter font and the profile photo: one general
card per locale, one per post and one per project.
`components/SEO.js` points the Open Graph and Twitter tags at them.

**11. Projects.** `data/projectsData.js` lists the projects (title, slug,
translated description, image or preview screens, links, `featured`).
Featured projects come first; the first one gets the large card on the home
page and on `/projects`. A project may have a case study in
`data/projects/<locale>/<slug>.mdx`. If the Portuguese one is missing, the
Portuguese page shows the English case study; with none at all, the page shows
only the data from `projectsData.js`.

**12. Comments.** Configured in `siteMetadata.comment`. The provider is
[Giscus](https://giscus.app/) (GitHub Discussions of this repository,
category `General`, discussions matched by post `title`). Utterances and
Disqus components are also there, chosen by `provider`. Giscus loads only
after the reader clicks "Load comments", follows the site's light/dark theme
and the page language (`en` / `pt`).

**13. Analytics.** `components/analytics/index.js` supports Plausible, Simple
Analytics, Umami, Google Analytics and PostHog. Each loads only in production
and only when its id is filled in `siteMetadata.analytics`. Today all of them
are empty, so **the site collects no analytics**. Turning one on also requires
adding its domain to the Content Security Policy in `next.config.js`, which
currently allows external scripts only from `giscus.app`.

**14. Newsletter.** There is none. The template's newsletter form is not part
of this project.

**15. Other details.**

- In the production client bundle, React is swapped for Preact
  (`next.config.js`) to ship less JavaScript.
- Images are served with `unoptimized`, because Netlify's image optimizer
  cannot load `sharp`'s native library in this setup. New images in `public/`
  should be added already optimized (WebP or JPG, around 1280px wide).
- Security headers (CSP, HSTS, `X-Frame-Options: DENY` and others) are set for
  every route in `next.config.js`.
- Old post URLs redirect permanently to the new slugs (`redirects()` in
  `next.config.js`).
- Light, dark or system theme with `next-themes`; animations respect the
  operating system's "reduce motion" setting.

#### Functionalities Implemented

| Section | What it does |
| --- | --- |
| **Home** | Intro, "open to work" badge, resume download (only when the PDF exists), featured projects, experience, recommendations, skills and the 3 latest posts |
| **Blog** | All posts with search, topics, tag, reading-time filters, sorting and grid/list view |
| **Post** | MDX article with code titles, syntax highlighting, math, citations, footnotes, reading time, series navigation and comments |
| **Tags** | Tags with post count; one page and one RSS feed per tag |
| **Projects** | Project grid and case-study pages with previous/next navigation |
| **About** | Bio from `data/authors/<locale>/default.md`, plus education and experience data |
| **Languages** | English and Portuguese, browser detection and a remembered EN/PT switch |
| **SEO** | Per-page meta tags, generated Open Graph images, sitemap and RSS |

#### Configuration files

| File | What it holds |
| --- | --- |
| `data/siteMetadata.js` | Site title, URL, descriptions, social links, resume PDFs, theme, analytics, comments |
| `data/i18n.js` | Every interface string, in both languages |
| `data/headerNavLinks.js` | Header menu (labels come from `i18n.js`) |
| `data/projectsData.js` | Projects shown on the home page and `/projects` |
| `data/experienceData.js`, `data/educationData.js`, `data/recommendationsData.js` | Home and About sections |
| `data/blogTopics.js` | Topics of the blog filter and the tags in each one |
| `data/authors/<locale>/default.md` | Author bio (frontmatter: name, avatar, occupation, links) |
| `data/references-data.bib` | Bibliography for citations in posts |

To change the resume, put the PDF in `public/static/files/` and set its path
in `resume`. A locale set to `null` uses the English PDF.

#### Writing a new post

Every post has one file per language, **with the same file name**:

- `data/blog/en-US/my-post.mdx` becomes `/blog/my-post`
- `data/blog/pt-BR/my-post.mdx` becomes `/pt-BR/blog/my-post`

```yaml
---
title: 'Post title'
date: 'YYYY-MM-DD'
lastmod: 'YYYY-MM-DD'
tags: ['Flutter']
draft: false
summary: 'Summary shown in lists, search and social previews.'
authors: ['default']
series: 'Optional series name'
---
```

Then:

1. Put images in `public/static/images/` and reference them as
   `/static/images/...`. In Markdown, a local image becomes a sized `<Image>`.
   If the reader has picked the dark theme, the site asks for a `-dark` copy of
   `.png` and `.jpg` images (`name-dark.png`), so add one or use a `.webp`.
2. If a new tag should appear under a topic, add it (in both languages) to
   `data/blogTopics.js`.
3. Run `yarn dev` and check both `/blog/my-post` and `/pt-BR/blog/my-post`.

`scripts/compose.js` (`node scripts/compose.js`) is the template's interactive
generator. It still creates the file in `data/blog/` (not in a locale folder),
so move the file into `en-US/` and `pt-BR/` afterwards.

Case studies follow the same rule in `data/projects/en-US/` and
`data/projects/pt-BR/`, and also need an entry with the same `slug` in
`data/projectsData.js`.

#### Project structure

```
components/   UI pieces: cards, SEO, language switch, comments/, analytics/, blog/
css/          Tailwind entry and Prism theme
data/         All content and configuration (blog/, projects/, authors/, *.js)
docs/         IMPROVEMENTS.md: pending improvements (in Portuguese)
layouts/      PostLayout, ProjectLayout, ListLayout, AuthorLayout
lib/          MDX loading, tags, RSS, i18n, remark plugins, utils
pages/        Next.js routes (index, blog, tags, projects, about, 404)
public/       Static files: images, favicons, resume PDF
scripts/      OG images, sitemap, dev server with content reload, post generator
```

#### Main Achievements

- [x] Bilingual site (English and Portuguese) with browser detection and a remembered choice
- [x] Portfolio home page with projects, experience, recommendations and skills
- [x] Case-study pages with English fallback
- [x] Blog search, topics and filters in the URL, replacing pagination
- [x] Post series with previous/next part navigation
- [x] Generated Open Graph images per page, post and project
- [x] RSS per language and per tag, and sitemap
- [ ] Portuguese resume (`resume['pt-BR']` is `null`)
- [ ] Skills cards in the dark theme (they use classes that do not exist)
- [ ] Language switch inside the mobile menu
- [ ] Automatic image optimization (blocked by `sharp` on Netlify)

The full list is in [docs/IMPROVEMENTS.md](docs/IMPROVEMENTS.md).

## Technologies

The project was developed using the following technologies and tools:

### Web

- [Next.js 12](https://nextjs.org/) (static generation, i18n routing)
- [React 17](https://react.dev/) and [Preact](https://preactjs.com/) (production client)
- [Tailwind CSS 3](https://tailwindcss.com/) with [@tailwindcss/typography](https://github.com/tailwindlabs/tailwindcss-typography) and [@tailwindcss/forms](https://github.com/tailwindlabs/tailwindcss-forms)
- [next-themes](https://github.com/pacocoursey/next-themes)
- [Framer Motion](https://www.framer.com/motion/)
- [Headless UI](https://headlessui.com/), [Heroicons](https://heroicons.com/) and [React Icons](https://react-icons.github.io/react-icons/)
- [Inter](https://rsms.me/inter/) through [@fontsource/inter](https://fontsource.org/fonts/inter)

### Architecture

Static site: content in MDX and JavaScript data files under `data/`, read at
build time by `lib/` and rendered by `pages/` and `layouts/`.

### Content

- [mdx-bundler](https://github.com/kentcdodds/mdx-bundler) and [esbuild](https://esbuild.github.io/)
- [gray-matter](https://github.com/jonschlinkert/gray-matter)
- [remark](https://github.com/remarkjs/remark) and [rehype](https://github.com/rehypejs/rehype) plugins (GFM, footnotes, math, KaTeX, citation, Prism, slug, autolink, minify)
- [reading-time](https://github.com/ngryman/reading-time)

### Build scripts

- [satori](https://github.com/vercel/satori) and [@resvg/resvg-js](https://github.com/yisibl/resvg-js) (Open Graph images)
- [globby](https://github.com/sindresorhus/globby) (sitemap)

### Services

- [Giscus](https://giscus.app/) (comments)
- [Netlify](https://www.netlify.com/) (hosting)

### Code quality

- [ESLint](https://eslint.org/) (`eslint-config-next`, Prettier plugin)
- [Prettier](https://prettier.io/) with `prettier-plugin-tailwindcss`

## How to Contribute

If you want to contribute to the project, you can follow these steps:

#### Step 1

Fork this repository and clone it to your local machine using the code below.

```bash
git clone https://github.com/Anderson-Andre-P/andershow-blog.git
```

#### Step 2

Create a new branch with a descriptive name for your contribution.

```bash
git checkout -b my-feature
```

#### Step 3

Implement your modifications or additions. Content goes in `data/`; any new
interface text goes in `data/i18n.js` in both languages.

#### Step 4

There are no automated tests. Run the linter and a full production build,
which also compiles every post and catches broken MDX.

```bash
yarn lint
yarn build
```

#### Step 5

Commit your changes and push them to your repository. Messages follow
Conventional Commits, `type: message` (the history uses `feat`, `fix` and
`content` for posts and case studies).

```bash
git commit -m "content: add post about offline sync"
```

#### Step 6

Open a pull request against this repository, describing your changes and providing additional information if needed.

After your pull request is merged, you can delete your feature branch.

## Executing Project

Before running, you need [Git](https://git-scm.com), [Node.js](https://nodejs.org/)
and [Yarn 1](https://classic.yarnpkg.com/) installed. The `packageManager` field
in `package.json` pins `yarn@1.22.22`; no Node version is pinned.

```bash
# Cloning the repository
$ git clone https://github.com/Anderson-Andre-P/andershow-blog.git

# Accessing the project directory
$ cd andershow-blog

# Installing the dependencies
$ yarn install

# Running the project (http://localhost:3000)
$ yarn dev
```

No environment variables are needed. The only one the code reads is
`NEXT_PUBLIC_DISQUS_SHORTNAME`, used only if the comment provider is switched
to Disqus.

### Scripts

| Command | What it does |
| --- | --- |
| `yarn dev` | Development server |
| `yarn start` | Development server that also reloads the page when a file in `data/` changes (`scripts/next-remote-watch.js`) |
| `yarn build` | Open Graph images, production build (with RSS feeds) and sitemap |
| `yarn og` | Only the Open Graph images |
| `yarn serve` | Serves the production build |
| `yarn analyze` | Production build with the bundle analyzer |
| `yarn lint` | ESLint with automatic fixes on `pages`, `components`, `lib`, `layouts` and `scripts` |

### Deploying

The site is hosted on [Netlify](https://www.netlify.com/) at
[anderson-andre.netlify.app](https://anderson-andre.netlify.app). There is no
`netlify.toml` in the repository: the build settings live in the Netlify
dashboard. The build command is `yarn build`. If the address changes, update
`siteUrl` in `data/siteMetadata.js`, since the sitemap, RSS, canonical links
and preview images all use it.

## Contact

If you have any questions or suggestions about the project, open an
[issue](https://github.com/Anderson-Andre-P/andershow-blog/issues) or get in touch. Thank you for your
interest and support for the project!

- [LinkedIn](https://www.linkedin.com/in/anderson-andre-pereira/)

## License

This project is licensed under the MIT License. Be sure to read the
[LICENSE](LICENSE) file for more details. The copyright notice in it belongs
to Timothy Lin (2021), because the site is based on his
[tailwind-nextjs-starter-blog](https://github.com/timlrx/tailwind-nextjs-starter-blog)
template, also MIT. Thanks to him for the starting point.

<a href="#top">Back to top</a>
