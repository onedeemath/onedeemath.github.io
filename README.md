# OneDeeMath

**OneDeeMath** is the personal academic website of **Wandi Yusuf Kurniawan**.

It serves as a public hub for academic background, research, projects, publications, teaching activities, selected professional work, and other academic materials.

The website is organized around:

> **Mathematics × Data Science × Software Engineering**

with **education as the primary long-term application direction** and healthcare as a supporting interdisciplinary domain.

The site is available in **English and Indonesian**.

---

## What is on this website?

The main sections include:

- **About** — personal profile, academic interests, awards, associations, and selected background information.
- **Education** — Diploma, Bachelor's, and Master's study, including selected academic records and D3 → S1 course equivalence.
- **Research** — research journey, research areas, research process, and future directions.
- **Projects** — selected academic, software, data science, and research projects.
- **Publications** — journal articles, conference papers, and other scholarly outputs.
- **Teaching** — teaching-assistant, practicum-assistant, tutoring experience, learning resources, and course-related materials.
- **CV** — a concise academic and professional curriculum vitae.

Supporting pages include academic records, credentials, awards, academic service, supervision resources, and other selected academic materials.

There is also a **hidden gem that can be discovered independently while exploring the website**.

---

## Bilingual structure

English and Indonesian pages are maintained as corresponding page pairs.

The source generally follows a language-first structure such as:

```text
_pages/
├── en/
└── id/
```

Collections may use a similar structure:

```text
_collection/
├── en/
└── id/
```

Each bilingual page normally defines its language and corresponding translated page in the front matter:

```yaml
lang: en
translation_url: /id/example/
```

and:

```yaml
lang: id
translation_url: /example/
```

The global language switch in the masthead uses these values to move between the English and Indonesian versions of the same page.

---

## Technology

OneDeeMath is built using:

- [Jekyll](https://jekyllrb.com/)
- [GitHub Pages](https://pages.github.com/)
- [Academic Pages](https://academicpages.github.io/)
- [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/)
- Markdown
- YAML
- Liquid
- HTML
- SCSS
- JavaScript

The site began from the **Academic Pages** template and has since been customized for OneDeeMath's bilingual academic structure, navigation, collections, and content.

---

# Working with the website

## 1. Clone the repository

```bash
git clone https://github.com/onedeemath/onedeemath.github.io.git
cd onedeemath.github.io
```

If you are working from another fork or repository, replace the repository URL accordingly.

---

## 2. Install Ruby and dependencies

The website requires Ruby and Bundler.

### Ubuntu / Debian / WSL

```bash
sudo apt update
sudo apt install ruby-dev ruby-bundler build-essential gcc make
```

Node.js may also be useful depending on the local environment:

```bash
sudo apt install nodejs
```

### macOS

Using Homebrew:

```bash
brew install ruby
brew install node
gem install bundler
```

---

## 3. Install project dependencies

From the repository directory:

```bash
bundle install
```

If your system does not allow Bundler to write to the global Ruby directory, install gems locally:

```bash
bundle config set --local path 'vendor/bundle'
bundle install
```

---

## 4. Run the website locally

The recommended command is:

```bash
bundle exec jekyll serve --livereload
```

Alternatively:

```bash
bundle exec jekyll serve -l -H localhost
```

Then open:

```text
http://localhost:4000
```

Most Markdown, HTML, CSS, and content changes are rebuilt automatically.

Changes to configuration files such as:

```text
_config.yml
```

may require stopping and restarting Jekyll.

---

# Using Docker

If Docker is installed, the website can be run without installing the full Ruby environment directly on the host machine.

From the repository directory:

```bash
docker compose up
```

The website should then be available at:

```text
http://localhost:4000
```

If file-permission problems occur on Linux, permissions may need to be adjusted for the local development environment.

---

# Using VS Code Dev Containers

If the repository includes a Dev Container configuration and you use Visual Studio Code:

1. Open the repository in VS Code.
2. Install the **Dev Containers** extension.
3. Press `F1`.
4. Select:

```text
Dev Containers: Reopen in Container
```

VS Code will prepare the development environment using the repository's container configuration.

After the environment is ready, the website can be previewed locally at:

```text
http://localhost:4000
```

---

# Editing content

Most public content is written in Markdown.

For example:

```text
_pages/en/
_pages/id/

_publications/en/
_publications/id/

_portfolio/en/
_portfolio/id/
```

Page URLs are normally controlled through front matter rather than the physical source filename:

```yaml
---
title: Example Page
permalink: /example/
lang: en
translation_url: /id/example/
---
```

This allows the source tree to remain organized without requiring the public URL structure to match the folder structure exactly.

---

## Navigation data

Navigation and section cards are primarily configured through YAML files under:

```text
_data/
```

For example:

```text
_data/navigation.yml
_data/section-navigation.yml
_data/ui-text.yml
```

When adding a bilingual page, check both the English and Indonesian navigation entries where applicable.

---

## Language consistency

English and Indonesian pages should be **semantically equivalent**, but they do not need to be literal word-for-word translations.

Examples of preferred terminology include:

| English | Indonesian |
|---|---|
| Mathematics | Matematika |
| Data Science | Sains Data |
| Mathematical Data Science | Sains Data Matematis |
| Software Engineering | Rekayasa Perangkat Lunak |
| Diploma (D3) | Diploma III (D3) |
| Bachelor (S1) | Sarjana / Strata 1 (S1) |
| Master (S2) | Magister / Strata 2 (S2) |
| credits | SKS |
| Telkom University | Universitas Telkom |

Official names of conferences, awards, publications, organizations, technical methods, and other proper names may remain in their official or commonly used language.

---

# Adding files

Public downloadable materials such as PDFs or other documents can be stored in the appropriate public file directory used by the website.

Before publishing a file, check that it does not expose:

- student identifiers;
- private academic records;
- internal administrative numbers;
- private correspondence;
- confidential supervision material;
- raw student scores;
- personal contact information that is not intended to be public.

---

# Public-data rule

Only information suitable for public academic presentation should be committed to this repository.

Do **not** publish:

- private supervision records;
- raw student grades or scores;
- private feedback;
- confidential research material;
- private chat screenshots;
- unnecessary administrative identifiers;
- sensitive third-party information.

Academic records displayed on the website should be curated and public-safe.

---

# Deployment

The website is deployed through **GitHub Pages**.

After committing changes:

```bash
git add .
git commit -m "Update website content"
git push
```

GitHub Pages will build and deploy the website automatically according to the repository configuration.

Build status can be checked from the repository's **Actions** or **Pages** settings.

---

# Template acknowledgement

OneDeeMath is based on the open-source **Academic Pages** template, which itself is derived from the **Minimal Mistakes Jekyll Theme**.

For documentation about the original template, see:

- https://academicpages.github.io/
- https://github.com/academicpages/academicpages.github.io
- https://mmistakes.github.io/minimal-mistakes/

OneDeeMath contains substantial customization in its bilingual structure, navigation, academic sections, collections, content organization, and visual presentation.
