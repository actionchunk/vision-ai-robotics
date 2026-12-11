# Vision AI for Robotics/Industrial Application: course website

Website for **Vision AI for Industrial Applications** (Vision AI for Robotics/Industrial Application), BITS Pilani,
Second Semester 2026-27.

**Live site:** https://actionchunk.github.io/vision-ai-robotics/

The site is built with [Just the Class](https://github.com/kevinlin1/just-the-class), a Jekyll
template for course websites. You never need to install anything: edit files on GitHub, click
**Commit changes**, and the site updates itself in about two minutes.

---

## How to edit anything (the 30-second version)

1. Open the file on GitHub (the list below says which file).
2. Click the **pencil icon** (Edit this file).
3. Make your change. Keep the indentation (spaces at the start of lines) exactly as it is.
4. Click **Commit changes…**, then **Commit changes**.
5. Wait about 2 minutes and refresh the site. To watch progress, open the **Actions** tab:
   a green tick means it worked, a red cross means something is wrong (see *If the site breaks*).

Every page on the site also has an **Edit this page on GitHub** link at the bottom.

## Where things live

| To change… | Edit this file |
|:--|:--|
| Room, lecture times, Google Classroom link, GitHub Classroom link, YouTube playlist | [`_data/course.yml`](_data/course.yml) |
| Lecture dates, topics, readings, **slides** and **video** links | [`_data/schedule.yml`](_data/schedule.yml) |
| Lab and exam dates shown on the schedule | `events:` under each week in [`_data/schedule.yml`](_data/schedule.yml) |
| Module titles, learning outcomes | [`_data/modules.yml`](_data/modules.yml) |
| Lab demo and hardware videos | [`_data/videos.yml`](_data/videos.yml) |
| A lab's page (E1–E6) | [`labs/e1.md`](labs/e1.md) … [`labs/e6.md`](labs/e6.md) |
| Hardware pages | [`hardware/index.md`](hardware/index.md), [`hardware/getting-started.md`](hardware/getting-started.md), [`hardware/simulation.md`](hardware/simulation.md) |
| Submissions, syllabus, resources | [`submissions.md`](submissions.md), [`syllabus.md`](syllabus.md), [`resources.md`](resources.md) |
| Home page text | [`index.md`](index.md) |
| Instructor and TA names | files in [`_staffers/`](_staffers) |
| Announcements | files in [`_announcements/`](_announcements) |

## Common tasks

### Fill in a lecture date

In `_data/schedule.yml`, find the lecture (search for `number: 7`) and change `date: "TBA"` to,
for example, `date: "Wed 20 Jan"`. You can also set a week's `dates:`, e.g. `dates: "18–22 Jan"`.

### Add slides to a lecture

**Option A: Google Slides or Google Drive (easiest).**
Share the file as *Anyone with the link can view*, copy the link, and paste it into the lecture:

```yaml
    - number: 7
      ...
      slides: "https://docs.google.com/presentation/d/XXXXXXXX/view"
```

**Option B: upload a PDF to this repository.**
1. Go to the [`assets/slides`](assets/slides) folder, click **Add file → Upload files**, and upload
   e.g. `L07.pdf`. Commit.
2. In `_data/schedule.yml` set `slides: "/assets/slides/L07.pdf"` (starting with `/assets/`).

Keep PDFs under about 20 MB each. Large files are better on Google Drive.

### Add a lecture recording or lab demo video

Upload to YouTube (Public or Unlisted), copy the link from the address bar, and either:

- for a lecture: set `video: "https://www.youtube.com/watch?v=XXXXXXXXXXX"` on that lecture in
  `_data/schedule.yml` (it appears on the Schedule and Videos pages), or
- for a demo: set `url:` on the matching entry in `_data/videos.yml`, or add a new entry:

```yaml
- section: lab-demo          # lab-demo, hardware or case-study
  title: "E2 demo: sorting parts"
  url: "https://www.youtube.com/watch?v=XXXXXXXXXXX"
```

### Turn on submission links

In `_data/course.yml`, replace `"#"` with the real link, e.g.
`classroom: "https://classroom.google.com/c/XXXXXX"`. Links left as `"#"` show "(coming soon)".

### Post an announcement

In [`_announcements/`](_announcements), click **Add file → Create new file**, name it like
`2027-01-11-first-lab.md`, and write:

```markdown
---
title: First lab moved to Thursday
date: 2027-01-11
---

The E1 session moves to Thursday 14 January, 2–5 pm, in the robotics lab.
```

The two newest announcements show on the home page.

### Add a page

Create a new `.md` file at the top level with this header, then write in Markdown:

```markdown
---
layout: page
title: Projects
nav_order: 11
---

# Projects

Text here.
```

`nav_order` sets its position in the left menu.

## If the site breaks

Almost always it is a YAML file (`_data/*.yml`) with a missing quote or wrong indentation.

1. Open the **Actions** tab and click the failed run (red cross). The error usually names the file and line.
2. Check that line: text with a colon `:` must be inside quotes `"..."`, and indentation must use spaces, not tabs.
3. If stuck, open the file's **History**, view the last working version and copy it back.

## One-time setup: switch on GitHub Pages

This only needs doing once, by the repository owner:

1. Go to **Settings → Pages** in this repository.
2. Under **Build and deployment → Source**, choose **GitHub Actions**.
3. Go to the **Actions** tab, open **Deploy site to GitHub Pages**, and click **Run workflow** (or just push any change to `main`).
4. After about two minutes the site is live at https://actionchunk.github.io/vision-ai-robotics/

## Previewing on your own computer (optional)

Not needed for normal edits. If you want to preview locally, install Ruby, then:

```bash
bundle install
bundle exec jekyll serve
```

and open http://localhost:4000/vision-ai-robotics/

## Credits

Template: [Just the Class](https://github.com/kevinlin1/just-the-class) by Kevin Lin (MIT licence,
see `LICENSE-just-the-class`), built on [Just the Docs](https://github.com/just-the-docs/just-the-docs).
Robot images on the Hardware page are from the [LeRobot documentation](https://huggingface.co/docs/lerobot).
