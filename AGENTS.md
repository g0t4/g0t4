# AGENTS.md — Notes for AI assistants updating this README

This repo has one job: my GitHub profile README (`README.md`). The main recurring
task is keeping the **## Courses:** list up to date as I publish new Pluralsight
courses. This doc explains exactly how to do that, with working commands.

## The courses section conventions

- The list is a markdown **table**, newest courses at the **top**, sorted by
  publish date descending. One row per course:

  ```md
  | [Course Title](https://app.pluralsight.com/library/courses/<slug>) | [repo](https://github.com/g0t4/<repo>) | <Level> | <duration> | <Mon> <DD>, <YYYY> |
  ```

  A template row lives at the bottom of `README.md` under `## template:`.
- Course links use the `https://app.pluralsight.com/library/courses/<slug>` form
  (newer entries). Older entries use `https://www.pluralsight.com/courses/<slug>`
  or `/library/courses/<slug>/table-of-contents` — leave those alone unless asked.
- If there's no **public** companion repo, put `—` in the Repo cell instead of
  the repo link. Never link a private repo.
- One repo may cover multiple courses (e.g. all six Bash series courses link to
  `https://github.com/g0t4/course-bash`).
- Editions are separate rows, sorted by date like everything else, with the
  edition in the title, e.g. `Getting Started with Jenkins (3rd Edition)`. Past
  editions you can't view anonymously get a trailing `*` on the title (see the
  footnote under the table). Hand-maintained A Cloud Guru links go in the title
  cell as `(also on [...](...))`.
- Duration/dates in the list are informational; the API provides them (see below).

## How to get the authoritative course list (no browser needed)

The author profile page is a JS app and its HTML has no course titles, but there
is a public JSON endpoint that powers it:

```sh
curl -s https://app.pluralsight.com/profile/data/author/wes-mcclure/all-content \
  | jq -r '.[] | select(.type == "course")
      | "\(.displayDate[:10])\t\(.title)\t\(.contentUrl)\t\(.level)\t\(.duration)\t\(if .isRetired then "RETIRED" else "" end)"' \
  | sort -r
```

Fields per course: `title`, `id`, `status` (`published`/`retired`), `level`,
`duration` (HH:MM:SS), `displayDate`, `authors` (handles), `contentUrl`
(slug path, prepend `https://app.pluralsight.com`), `isRetired`, `isNew`.

Notes:
- The list includes retired/old courses; the README deliberately omits most
  retired ones (except past editions kept for reference). Only add courses that
  are already in the README or newly published (check `displayDate` vs. the top
  of the current list).
- `duration` is HH:MM:SS — the README abbreviates to e.g. `1h 39m`.
- `level` may disagree with what's written in the README; trust the API.
- The profile page's embedded JSON (`window.detailsPayload` in the page HTML)
  also lists content IDs but not titles/slugs — the endpoint above is better.

## How to find the companion repo for a course

Course repos live one directory up, under `~/repos/github/g0t4/course-*`, and on
GitHub under `g0t4`. **Never link private repos** — Wes sometimes has a private
authoring repo (often named `private-*` or `*-private`) alongside the public one.

```sh
# public course repos with creation date + visibility, newest first
gh repo list g0t4 --limit 500 --json name,createdAt,isPrivate,description \
  --jq '.[] | select(.name | startswith("course")) |
        "\(.createdAt[:10])\t\(.isPrivate)\t\(.name)\t\(.description)"' | sort
```

Cross-reference by dates: the public repo is usually created a few weeks/months
*before* the course's `displayDate` (authoring lead time). If ambiguous:

```sh
# list top-level dirs in the repo to sanity-check it matches the course topics
gh api repos/g0t4/course-<name>/git/trees/HEAD?recursive=1 --jq '.tree[].path'

# repo READMEs often map chapters/dirs to course sections
gh api repos/g0t4/course-bash/readme --jq .content | base64 -d
```

## Update workflow (what to do when asked)

1. Fetch the course JSON (above). Identify courses newer than the top entry in
   `README.md`, plus any README entries missing their Pluralsight link.
2. `gh repo list` to find public companion repos; verify when in doubt by looking
   inside the repo (tree/README). Mark unambiguous-no-public-repo courses
   `—`.
3. Edit `README.md`: add new rows at the top of the table; fill
   in missing links; keep the footnote intact.
4. Show the diff (`git diff`) for review.
5. Commit **only** `README.md` (and `AGENTS.md` if changed) with:

   ```sh
   git add README.md
   git commit --author="Clanker Mode <wes.mcclure+clanker_mode@gmail.com>" \
     -m "Short message describing the course update"
   ```

   Never `git add -A` / `git commit -a`. Wes reviews and pushes himself — do not
   push.

## Common mistakes (check before committing)

- **Sort order**: after editing, confirm dates descend top to bottom. Fixing a
  wrong date means *moving* the line too, not just editing the date.
- **Table shape**: every row has exactly 5 cells (Course, Repo, Level, Length,
  Published). No stray spaces inside `[Title ]`, and never a `|` inside a title.
- **Date source**: the list is ordered by the API `displayDate` (original publish
  date). Pluralsight can later mark a course "updated" for new content, so a
  README date that differs from the API may be that update date, not a typo
  (e.g. Python Functions and Modules: Jul 11, 2025 vs. an earlier Jun 09, 2026).
  Use the API date for ordering and entries; mention any mismatch to Wes.
- **Repo choice**: one repo can back several courses (both Ansible admin courses
  use `course-ansible-admin`; the testing course's lab is in `testing_lab/`), and
  a similarly named repo may be an unused stub. Check the tree and `pushed_at`
  before swapping a repo link. Don't change an existing link without evidence.
- **Private repos**: `isPrivate: true` repos (e.g. `course-alert-fatigue`) mean
  `—` in the Repo cell, even if the name matches the course perfectly.
- **WIP entries**: if the API shows the course `published`, drop `WIP` and fill in
  level, duration and date.
- **Retired courses** (e.g. xAI Grok) already in the README stay; don't remove them.
- **Verify before committing**: re-run the API command and compare every touched
  line (title, slug, level, duration, date) against it.
- **Public file**: this repo is a public profile. Don't put secrets, private repo
  names or personal details in `AGENTS.md`.

## Misc gotchas

- `pluralsight.com` serves an error page for unknown slugs rather than 404ing
  cleanly in some cases; the JSON endpoint is the reliable source of truth.
- Course "WIP" status sometimes precedes publication (e.g. "Explore DevOps AI
  Tools"); once published, drop the WIP prefix and add the link.
- A Cloud Guru (learn.acloud.guru) mirrors some Docker courses — those sub-links
  are hand-maintained; leave them alone.
