# Robot Operating System Laboratory — course website

Jekyll site for **25PC2RA203 Robot Operating System Laboratory**, B.Tech. IV Semester, CSE
(Robotics & Artificial Intelligence), VNR VJIET. It is built from the Kinematics and
Dynamics of Robots Laboratory site, `kinematics-dynamics-robots-lab`: the same layout, type
and week-by-week schedule of experiments, with colours of its own. It deploys on GitHub
Pages with no build configuration.

Live at `https://uhvardhan.github.io/robot-operating-system-lab/`

---

## Deploy

1. Create a **new public repository** named `robot-operating-system-lab` under your
   account. Leave it empty: no README, `.gitignore` or licence.
2. Double-click `publish-ros-lab.sh`, which sits next to this folder in `Course Websites`.
   The first run connects the folder to the repository and pushes everything; later runs
   push only what changed. Or drag the folder's contents into the repository's
   **Add file → Upload files** page.
3. Repository → **Settings** → **Pages** → Source: **Deploy from a branch** → `main` / `/ (root)`
   → **Save**. Until this is saved, the address shows "File not found", even though the
   files are on GitHub.
4. Wait for the first build (about a minute), then open the URL above.

If you name the repository something else, change `baseurl` in `_config.yml` to match —
it must be `/your-repo-name`, with a leading slash and no trailing slash — and `REMOTE` in
`publish-ros-lab.sh`. Every link on the site is built from `baseurl`, so a mismatch breaks
navigation and CSS.

## Run it locally

Optional — only needed if you want to preview before pushing.

```bash
gem install bundler
bundle install
bundle exec jekyll serve --livereload
# http://127.0.0.1:4000/robot-operating-system-lab/
```

## Where things live

| I want to change… | Edit |
| --- | --- |
| Course code, scheme, timings, venue, assessment, instructors | `_data/course.yml` |
| The course description on the home page | `index.md` |
| The week-by-week schedule: dates, experiments and files | `_data/schedule.yml` |
| Announcements on the home page | `_data/updates.yml` |
| The nav bar | `_data/nav.yml` |
| Institute name, logo, semester label, `baseurl` | `_config.yml` |
| Colours, type, spacing | `assets/css/style.css` |

In normal use you edit YAML and `index.md`, not markup.

## Before you go live

- [ ] Search the project for `PLACEHOLDER` and fill in each one — timings and venue in
      `_data/course.yml`.
- [ ] Read over the course description in `index.md`, drafted from the R25 syllabus.
- [ ] Set the date on the welcome entry in `_data/updates.yml` to the day the site goes live.

## The schedule

`_data/schedule.yml` has one entry per week: Weeks 1–17, Dec 7, 2026 to Apr 3, 2027, the
same weeks as on the Kinematics and Dynamics of Robots sites. Each week is a row on the
Schedule page, with the columns Week, Date, Experiment, Files and Additional Resources.
There is no key under the table. For now each week has only its dates. On phones the table
turns into a list, one block per week.

Once the timetable is out, replace a week's span with each batch's date, for example
`dates: ["Dec 8 (Batch 1)", "Dec 10 (Batch 2)"]`.

## Adding an experiment and its files

Drop the files in `assets/files/`, then fill in the week in `_data/schedule.yml`:

```yaml
- week: 2
  dates: ["Dec 14–20, 2026"]
  experiment: "Experiment 1: Workspace Setup and Turtlesim"
  files:
    - name: "Instructions"
      url: "/assets/files/Experiment%201%20-%20Workspace%20Setup%20and%20Turtlesim.pdf"
    - name: "Code"
      url: "/assets/files/experiment_1.py"
  resources: []
```

`files` fills the Files column and `resources` fills Additional Resources. Write a space in
a file name as `%20` and an `&` as `%26`. When the two batches do different experiments in
the same week, put `<br>` between them in `experiment`.

## Adding an update

Newest first in `_data/updates.yml`:

```yaml
- date: "14 Dec"
  body: >-
    Experiment 1 instructions are on the [Schedule](/schedule/) page.
```

Write internal links starting with `/` — the layout rewrites them to include `baseurl`.

## Structure

```
_config.yml           site config, institute block
_data/                course.yml, schedule.yml, updates.yml, nav.yml
_layouts/             default, page, home
_includes/            head, masthead, nav, footer
assets/css/style.css  all styling, no framework
assets/images/        logo, favicon, instructor photos
assets/files/         experiment instructions, code, data
```

## Notes on the design

The same as the Kinematics and Dynamics of Robots sites: IBM Plex throughout (Condensed for
headings, Sans for body, Mono for codes, dates and labels), the Updates panel at the top of
the home page, and a thin strip under the masthead. The colours are this course's own, one
for each cycle of experiments. Teal marks Cycle I, the ROS 2 framework and communication:
nodes passing messages. Amber marks Cycle II, simulation and autonomy: a robot finding its
own way. The strip runs from teal to amber, from the framework to autonomy. Links and the
Updates panel take the teal. Every text colour clears 4.5:1 contrast on every background it
sits on.
