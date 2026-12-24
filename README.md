# civicrm-code-age

How old is the code in [CiviCRM core](https://github.com/civicrm/civicrm-core)? This repo blames every
code line of civicrm-core, including the SVN history back to 2004, and renders the result as a static page:

- the age mix of the codebase on the first of every month since 2006 and today,
- survival curves: how long lines that reached `master` in a given year stay unchanged, with their half-life,
- the lines alive per year of last change,
- per area (`CRM/Contribute`, `ext/afform`, `templates/CRM/Event`, …) the share of each age band, the
  median year and a per-file drill-down.

The last two show the code on one date: today, or any monthly snapshot picked with the time slider or in
the age mix charts. The URL keeps the month (`#2014-01`).

Three more pages attribute the code and what broke in it:

- **Releases** (`releases.html`): per release what it brought in, how much of it is still there and how long it was worked on, newest
  first and paged, with the upcoming release candidate and unreleased `master`; its authors and areas, and who changed or removed
  most lines in it; and the lines brought in and removed per month. `releases.html#6.18` opens a release.
- **People** (`people.html`): who wrote the code alive today, ranked by lines still there, brought in, changed or
  removed, gone or recent; per person the years they were active, their areas down to files and their releases.
  `people.html#Name` opens a person.
- **Bugs** (`bugs.html`): the regressions since 4.0 that were fixed, by the release that brought the cause and by part of
  the code, each with links to the issue, the causing change and the fix. The chart shows the last 24 releases, those since 5.0 or all,
  as numbers, per 100 pull requests or per 1,000 lines, with a moving average and an outlook for releases younger than a year.
  A table shows the security releases with their advisories, the regressions they caused, how fast those were reported and where
  they were fixed. Below that, what was wrong with the bugs that never worked, as shares by reason and part of the code.

## View

**https://jfilter.github.io/civicrm-code-age/**, or locally:

```sh
python3 -m http.server -d docs 8000
# open http://localhost:8000
```

`docs/data.json`, `docs/history.json` and `docs/who.json` are committed; the pages load them with `fetch`,
so they need a web server rather than `file://`. `history.json` holds the per-file counts of every snapshot as changes against
the one before, about 1.2 MB compressed, and loads after the page has rendered.

## Reproduce

```sh
./analyze.py                                   # civicrm-core from GitHub, branch master
./analyze.py ~/src/civicrm-core master         # or fetch from a local clone
./analyze.py --jobs 4                          # parallel blames, default: CPU count
./analyze.py --until 2013-06                   # stop early, without the branch tip
```

Needs `git` and Python 3.11+, nothing else. A run follows the code from one snapshot per month since
`--first-year` (default 2006) to the branch tip and takes about 25 minutes on 10 cores without a cache. It keeps a bare clone
in `cache/repo.git`, fetches the branch into it on every run, never writes to the source clone, and
overwrites `docs/data.json`, `docs/history.json`, `docs/who.json` and the link preview image `docs/og.png`.

Blame results are cached per month in `cache/<key>/` (`--cache` to move it), keyed by the blame code, the
file filter and `ignore-revs.txt`, and committed, about 40 KB per month. A run blames only the months that are
not cached yet; a change to the blame, the filter or the ignore list starts a fresh key, deletes the old one
and blames everything again. Results blamed by different git versions can mix in the cache; blame changes
rarely enough between versions that this does not move the numbers.

[`.github/workflows/update.yml`](.github/workflows/update.yml) runs the analysis every day, commits the
blame results and the data files, and rebuilds the page. Start it by hand under Actions → Update data. A run
deletes cached steps it no longer uses, such as the step from the last first of the month to an earlier tip.

## Method

- **Line age** is when the change that produced a line reached `master`: the committer date of the
  first-parent commit that merged it. Author dates are not used, so work on branches and in pull requests
  counts with its merge date, as SVN branches merged with `svn merge` always did. A 2008 line edited by one
  character in 2023 counts as 2023.
- **Line tracking.** The first snapshot takes each line's age from `git blame -w -C`. From then on
  `analyze.py` follows every line from month to month. A line that `git diff -w` shows unchanged keeps its
  year. Changes are measured between snapshots, so a change reverted within the same month
  leaves no trace, while a revert in a later month counts as a change in that month. A changed or new line keeps an old year only when `git blame -w -C` over that month traces it to a
  line that disappeared in the same month, as in moves, splits, renames and the ignored reformatting commits;
  a copy of code that is still there counts as new. A year's code therefore never grows after the year ends, and `analyze.py`
  stops with an error if it would. Blaming each snapshot on its own does not hold that: what `-C` recognises
  as moved depends on the surrounding lines, so an old line can change year when its neighbours are edited.
- **History before 2013.** civicrm-core's history starts on 2013-02-28 with "Import from SVN". `analyze.py`
  fetches the archive [civicrm/civicrm-svn](https://github.com/civicrm/civicrm-svn) and grafts its `master`
  tip under the import commit (`git replace --graft`). That tip differs from the import by 57 lines.
- **Mechanical commits** listed in [`ignore-revs.txt`](ignore-revs.txt) are skipped via
  `--ignore-revs-file`: mass reformatting (including the April 2012 CRM-9979 runs and their reverts), short
  array syntax, licence, copyright and version headers, type hints and phpcs clean-ups.
- **Snapshots** are the last first-parent commit before the first of each month. Each month blames only the
  files that changed since the previous snapshot, and only over that month (`git blame <previous>..<snapshot>`),
  so a run costs about as much as the history it covers once. A line from before the month points to the
  commit where blame stopped: the previous snapshot, or for branches merged that month the commit they started
  from, whose line is mapped to the previous snapshot through `git diff -w`. Survival relates a cohort's lines at each snapshot to its size on the January 1st after
  its year, which holds everything that reached `master` during that year; a changed line counts as gone.
- **Scope** is code only: `*.php`, `*.tpl`, `*.js`, `*.ts`, `*.html`, `*.css`, `*.scss`. Excluded are
  data and generated code (`sql/`, message templates in `xml/templates/` and their per-version copies in
  `CRM/Upgrade/*.msg_template/`, `DAO/` classes, `*.civix.php`,
  `CRM/Core/I18n/SchemaStructure*.php`, JSON, minified files) and the bundled
  code listed below. Files with third-party licence headers that remain make up about 0.2 % of today's lines.
- **Releases.** A line belongs to the first release, in version order, whose branch forked from `master` at or
  after the commit that brought the line in. Releases are the tags `X.Y.0` and the monthly `4.7.x`, release
  branches without such a tag as release candidates `X.Y (rc)`, and before 4.3 the SVN branches `vX.Y`. The time a
  release was worked on runs from the previous branch to its own.
- **Authors** are the commit authors blame names; a moved or reformatted line keeps its author, a copy keeps
  the author of the original. When blame cannot place the original, the copy counts in the totals but under
  no person, as does the project account `info@civicrm.org` (version bumps, the APIv4 import). On the release and people pages a copy also keeps the year and release of the original; on the
  code age page it is new code of the year it was made. Identities with the same e-mail address or full name are one author, and so is
  an address whose local part spells a full name. [`mailmap`](mailmap) joins identities that share neither,
  each backed by the GitHub account whose pull requests carry their commits.
- **Lines changed or removed** are the lines that vanish between two snapshots, as in the monthly totals: a moved
  line does not count, and code added and deleted again within one month leaves no trace (in 2014 a commit added
  275,642 lines of `node_modules` and another deleted them the same day). Per file and month they go to the commits that
  deleted lines in that file (`git log --no-merges -w --numstat`), in proportion to those deletions; where no such
  commit exists, as in a merge's conflict resolution, they count under no person.

- **Regressions** are the issues labelled "regression" on [lab.civicrm.org](https://lab.civicrm.org/dev/core/-/issues) with a
  merged fix. The causes were searched for automatically in the issues, diffs and history by two independent passes, and a third
  where they differed; of 69 causes known before, 68 agree. Single entries can be wrong.
  For 4.0 to 4.7 they are fixed bugs from [issues.civicrm.org](https://issues.civicrm.org/jira/browse/CRM) whose text says that it
  worked before, so the two periods cannot be compared. Regressions from security releases are also searched for in the pull
  requests that fixed them, because many have no labelled issue. Those without one count only in the table of security releases.
  The bugs page is manual work: the maintainer updates the separate dataset behind `docs/bugs.json` by hand from time to time.
  It is not part of the daily update.

## Excluded bundled code

Third-party libraries and CMS modules that were once checked in. Lines count the analysed file types in
the largest January 1st snapshot; for comparison, CiviCRM's own code had 280,675 lines on 2009-01-01.

| Path | Contents | In the repository | Lines (snapshot) |
|---|---|---|---|
| `packages/` | Third-party libraries: Dojo, FCKeditor, TinyMCE, PEAR modules (DB, HTML, Auth, Mail, …), PHPIDS, dompdf, ezc, Smarty, SimpleTest, Selenium | 2005 – Feb 2013, then its own repository | 541,063 (2009) |
| `packages.orig/` | Unpatched upstream copies of libraries in `packages/` | 2006 – Jan 2013 | 33,801 (2012) |
| `PEAR/` | PEAR libraries, superseded by `packages.orig/` | 2004 – 2006 | 9,711 (2006) |
| `js/calendar*.js`, `js/lang/calendar-*.js` | jscalendar date picker with its translations | 2005 – 2009 | 6,262 (2008) |
| `extern/contactserialize.php` | SugarCRM serializer under the SugarCRM Public License | 2005 – 2007 | 2,377 (2006) |
| `tools/extensions/*/packages/` | Google Checkout SDK inside a sample payment extension | until 2015 | 2,261 (2015) |
| `mockups/` | Design mockups, partly saved web pages with copies of jQuery plugins | 2008 – 2012 | 13,081 (2011) |
| `drupal/`, `joomla/`, `WordPress/`, `standalone/`, `mambo/`, `modules/` | CMS integration modules, in their own repositories since 2013 | 2004 – 2013 | 3,075 (`joomla/`, 2013) |
| `l10n/` | Translations | 2005 – 2009 | no code files |

## Limitations

- Code imported from other repositories counts with its import date because its earlier history is not
  linked: APIv4 (2019), civicrm-setup (2020), Flexmailer (2020), RiverLea (2022) and the schema conversion
  to `*.entityType.php` (2024). These areas look younger than they are.
- `ignore-revs.txt` covers commits with 800 or more changed lines that are mechanical by subject or by
  diff (85 % or more of the changed lines are licence, copyright or version headers), not every small one.
  Lines such a commit adds rather than rewrites still count for it.

## Files

| Path | Purpose |
|---|---|
| `analyze.py` | Fetch, graft SVN history, blame each month in parallel, follow lines from snapshot to snapshot, write the data files |
| `.github/workflows/update.yml` | Daily run that commits the cache and the data files and rebuilds the page |
| `ignore-revs.txt` | Mechanical commits skipped by blame, each with date and subject |
| `mailmap` | Author identities joined by hand, in git's mailmap format |
| `docs/index.html`, `releases.html`, `people.html`, `bugs.html` | The pages; no build step, no dependencies besides Google Fonts |
| `docs/common.js`, `who.js`, `style.css` | Shared helpers, release and author totals, styles |
| `cache/<key>/` | Blame results per month, so a run only blames new months |
| `docs/data.json` | Generated: per file and per snapshot, lines per year from 2004 |
| `docs/history.json` | Generated: per-file counts of every snapshot as changes against the one before |
| `docs/who.json` | Generated: lines alive and brought in per release, author and year; lines changed or removed per release, author and year |
| `docs/bugs.json` | Regressions with cause, fix and releases, and shares of the bugs that never worked, updated by hand |
| `docs/og.png` | Generated: link preview image, the age mix of every snapshot |

## License

[AGPL-3.0](LICENSE)
