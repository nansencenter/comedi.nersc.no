# comedi.nersc.no

Static website of the COMEDI project. Plain HTML, CSS and JavaScript, no frameworks and no dependencies.
The content lives in `data/`, and `compile.py` (Python 3) writes it into the pages.

## Set up your clone

    git clone git@github.com:nansencenter/comedi.nersc.no.git
    cd comedi.nersc.no
    git config core.hooksPath .githooks

That last line only has to be run once. The pages are then rebuilt every time you commit, so you never have
to run a build yourself. Everything below ends with a commit, and *Sending your changes* at the end says how
to get those commits onto the website.

## Updating the work progress

Open `data/progress.csv` and set the `status` of your rows to `planned`, `progress` or `done`.
Set `demo_done` to `yes` once the demonstration has been run. Commit.

Rows marked `via` are waiting for a shared interface. Change those in `data/interfaces.csv` instead, and
every row that depends on that interface follows.

## Adding a news item or a project output

1. Create a folder `data/news/<date>-<shortname>/`, or `data/outputs/<date>-<shortname>/` for a deliverable.
   `<date>` is `YYYY`, `YYYY-MM` or `YYYY-MM-DD`, e.g. `data/news/2026-11-05-kickoff/`.
2. Put the images (and any PDF) in that folder, and write `article.html` next to them:

   ```html
   <h1>Kick-off meeting in Bergen</h1>
   <p>Partners met at NERSC to plan the first year of work.</p>
   <img src="meeting.jpg" alt="Partners at the kick-off meeting">
   <p>The rest of the article, any HTML.</p>
   ```

   The `<h1>` is the title, the first `<p>` is the summary shown in the lists, and the first `<img>`
   (optional) is the thumbnail. Keep images to around 1600 px wide.
3. Add the folder name as a new line in `data/news/list.txt` (or `data/outputs/list.txt`). Commit.

Entries are sorted by date: the news and outputs pages list them all, and the home page shows the three
newest news items.

## Editing the pages themselves

Edit the HTML by hand, except the regions between `<!-- build:NAME -->` and `<!-- /build:NAME -->`, which
`compile.py` writes.

To preview, run `python3 -m http.server` in the repo and open <http://localhost:8000>.

## Sending your changes

Committing only changes your own copy of the site. To get your change published:

    git push

Then open a pull request on GitHub: go to the repository, click **Contribute → Open pull request**, and say
in a line what you changed. I review it, merge it, and update the live site.

If `git push` is refused, you do not have write access to the repository. Click **Fork** on GitHub, point
your clone at the fork and push there instead:

    git remote set-url origin git@github.com:<your-username>/comedi.nersc.no.git
    git push

then open the pull request from your fork. Or simply email me the change and I will make it.

## Contact

Yue Ying, NERSC — <yue.ying@nersc.no>
