# comedi.nersc.no

Static website of the COMEDI project. Plain HTML, CSS and JavaScript, with no frameworks and no
dependencies. The pages are compiled from `data/` by `compile.py` (Python 3) — see *Compiling the pages*.

## Adding a news item or a project output

1. Create a folder `data/news/<date>-<shortname>/` (or `data/outputs/<date>-<shortname>/` for a deliverable).
   `<date>` is `YYYY`, `YYYY-MM` or `YYYY-MM-DD`, e.g. `data/news/2026-11-05-kickoff/`.
2. Put the images (and any PDF) in that folder, and write `article.html` next to them:

   ```html
   <h1>Kick-off meeting in Bergen</h1>
   <p>Partners met at NERSC to plan the first year of work.</p>
   <img src="meeting.jpg" alt="Partners at the kick-off meeting">
   <p>The rest of the article, any HTML.</p>
   ```

   The `<h1>` is the title, the first `<p>` is the summary shown in the lists, and the first `<img>` (optional)
   is the thumbnail. Keep images to a sensible size (around 1600 px wide).
3. Add the folder name as a new line in `data/news/list.txt` (or `data/outputs/list.txt`), then commit.
   `compile.py` sorts the list by date and writes the entries into the pages: the news and outputs pages list
   every entry, the home page shows the three newest news items, and "Read more" opens `news/<folder>.html`.

## Updating the work progress

The work progress table is built from `data/progress.csv`. One row per task, i.e. one innovation in one MFC
with one data assimilation system:

    innovation,mfc,software,kind,interface,source,demo,status,demo_done,note

Day to day only two columns change:

* `status` — `planned`, `progress` or `done`. `in progress` and `ongoing` also count as `progress`;
  `finished`, `complete` and `completed` count as `done`; an empty cell counts as `planned`.
  `via <something>` means the task follows the status of the interface named in its `interface` column,
  so it is updated in `data/interfaces.csv` instead of here.
* `demo_done` — `yes` or `no`, whether the demonstration has been run.

`data/interfaces.csv` holds one row per shared interface (`interface,status,note`) with the same status
values. Every `via` task in `progress.csv` follows the interface listed there, which is why those cells
change colour on their own when an interface is finished.

The grid itself — which innovations are rows, which MFCs and software are columns — lives in
`data/innovations.json` and only changes when the work plan does.

Edit the CSV, then commit (see below): the pages are rebuilt at commit time, so the new status is in the
HTML that visitors get. Nothing is read from the CSV in the browser. The "last updated" date under the
table is the date of the last commit touching `data/progress.csv`.

## Compiling the pages

The pages are plain HTML that visitors get complete, with nothing fetched in the browser. `compile.py` (Python 3,
no extra packages) builds them from `data/`: the news and outputs lists and their article pages (`news/`,
`outputs/`), the home page's latest news and task count, and the work progress table and summary (from
`innovations.json`, `progress.csv`, `interfaces.csv`). It only rewrites the regions between
`<!-- build:NAME -->` and `<!-- /build:NAME -->`; edit everything else in the pages by hand as usual.

A pre-commit hook runs it and adds the compiled files to each commit. Enable it once per clone:

    git config core.hooksPath .githooks

Or run `./compile.py` yourself after changing `data/`. To preview, run `python3 -m http.server` in the repo and
open http://localhost:8000 (opening the files directly also works now).
