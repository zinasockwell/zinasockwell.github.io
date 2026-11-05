# AGENTS.md

Rules for any AI agent working in this repository (zina.github.io, Zina Sockwell's personal GitHub Pages site).

## Purpose

A personal home page for Zina Sockwell: professional, stylish, and easy to navigate. The site is public once pushed.

## Never publish

Do not commit, push, or copy into any public file:

- Source documents: the CV PDF (`Sockwell, Zina_27.pdf`) and the headshot (`20230711_082429_195.jpg`) stay out of the published site unless Zina explicitly asks for them.
- Credentials, tokens, passwords, API keys, or `.env` contents of any kind.
- Home address, date of birth, government IDs, financial details, or health information.
- Private information about other people (coworkers, classmates, employers' internal data, fund members, donors, or clients) beyond names and roles already on the CV.
- Confidential Columbia Business School, Intuit, or LEO Impact Fund material, internal documents, or unreleased program details.
- Anything that impersonates another person or organization.

## Ask Zina first

Stop and ask before doing any of the following:

- Pushing, committing to a remote, force-pushing, or creating a GitHub repository or branch.
- Adding a photo, a new section, new contact details, a new external link, analytics, tracking scripts, or third-party embeds.
- Changing the domain, DNS, GitHub Pages settings, or repository visibility.
- Adding a claim about Zina's accomplishments, dates, numbers, or titles that is not in the CV. Always check against the CV first.
- Adding a dependency, framework, or build step.
- Changing wording in a way that alters meaning (for example, rewording a metric or job title).

Local, reversible edits to the files in this folder (creating or editing HTML, CSS, or Markdown) do not need approval.

## Content accuracy

- The CV is the source of truth. Copy facts exactly: titles, dates, figures ($1M, $150K+, 30%, 60+ hours, ~15 capstone projects), and names.
- Keep the CV's section order: Professional Summary, Experience, Education, Additional Information.
- When in doubt, quote the CV rather than paraphrase.

## Style

Written content (site copy, commit messages, summaries to Zina):
- Plain, direct English. Short sentences. No hype words such as "passionate", "visionary", "world-class", or "game-changing".
- Use the CV's own phrasing where it exists.
- Use sentence case for headings and UI labels.

Design:
- Professional but stylish. Generous whitespace, one sans-serif face for headings and body text, with size and weight creating the hierarchy.
- Light spring palette: mint-cream background, chartreuse accents, soft lilac, sky, and blush tints, deep green for links and focus states, and plum for small labels. Keep contrast readable (WCAG AA for body text). Chartreuse is for accents only, never body text.
- Simple navigation: one top bar with section links, and tiles on the home page that jump to each section.
- Mobile first. No horizontal scrolling at phone width.
- Semantic HTML (`header`, `nav`, `main`, `section`, `footer`), alt text on any image, visible focus styles, and `prefers-reduced-motion` respected.
- Inline CSS in `index.html` unless the site grows. Avoid external scripts.

## Files

- `index.html`: the home page. Single file, no build step.
- `AGENTS.md`: this file.
- The CV PDF and headshot are source material. Do not link to them from the site.

## Git

- Do not push anything until Zina says so.
- The folder is not currently a git repository. Do not run `git init` without asking.
- Commit messages and pull request descriptions end with the attribution lines given in the session instructions.

## Never publish
- Phone number, home address, personal email
- Grades, salary, visa status, date of birth
- Anything in private/: add it to .gitignore first
## Ask me first
- Before any git push or change on GitHub
- Before deleting or overwriting a file
## Style
- Plain HTML and CSS, clean and minimal
- Portfolio as a gallery page that links to each project
## When you finish
- Tell me what you changed and what you skipped