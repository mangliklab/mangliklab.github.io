---
name: update-lab-website
description: Update the Manglik Lab website (mangliklab.com, GitHub repo mangliklab/mangliklab.github.io). Use when asked to add a new paper or preprint (a DOI, bioRxiv, journal, or PubMed link), refresh the publication list, add, edit, or remove a lab member (someone joined or left the lab, a new photo, bio, email, or a LinkedIn, Google Scholar, ORCID, X/Twitter, or Bluesky link), or check that this computer is set up to update the website.
---

# Updating the Manglik Lab website

The site is Jekyll with the Minimal Mistakes theme, built by GitHub Pages from the
`master` branch of `mangliklab/mangliklab.github.io` and served at
https://mangliklab.com. **Pushing to `master` publishes the change within about a
minute.**

## Who you're helping

The person asking may be the lab manager, who isn't technical. Work so they never
need to know about git, files, or code:

- **Use plain language.** Say "publish to the website", not "push to master"; "the
  list of lab members", not "authors.yml". Ask one question at a time.
- **Do every technical step yourself:** pulling, editing, running scripts,
  committing, pushing. Never ask them to run a command or edit a file.
- **Before publishing, describe the change in a sentence or two** in terms of what
  visitors will see (who appears where, which paper is added) and ask: "Should I
  publish this to the website?" Only push after a clear yes.
- **After publishing,** give them the link to the page and tell them that if they
  still see the old version, pressing Cmd+Shift+R (Ctrl+Shift+R on Windows)
  refreshes it.
- **If something goes wrong that you can't fix safely** (a login or permission
  error, a git conflict, a failed site build, anything unexpected), stop. Don't
  force anything: never force-push, reset, or discard changes you didn't make.
  Explain in a sentence what happened, say nothing on the website has changed if
  that's true, and suggest they contact whoever maintains the website (currently
  Matthew Howard) or a repo admin (Aashish Manglik or Daniel Hogan).

## Before every update

1. Make sure you're in the repo (the folder `mangliklab.github.io`). If there's no
   copy on this computer, stop and say the computer needs setting up (see "Checking
   this computer is set up").
2. Run `git status` and `git pull`. If there are uncommitted changes you didn't
   make, or the pull fails, don't proceed; follow "If something goes wrong" above.

## Checking this computer is set up

When asked (or when a first update fails), check each of these and report in plain
language what's missing:

- `git --version` works.
- `gh auth status` shows a GitHub account that is logged in. To confirm it can
  publish, `gh api repos/mangliklab/mangliklab.github.io --jq .permissions.push`
  should print `true`.
- `python3 --version` works, and the publication script's environment exists. If
  it doesn't, create it (this is safe to do yourself):
  `python3 -m venv ~/.venvs/labsite && ~/.venvs/labsite/bin/pip install pyyaml`

Fixing missing software or logging in to GitHub is for whoever maintains the
website; don't try to install system software or enter passwords.

## Where things live

| What | File |
|---|---|
| Members, current and former | `_data/authors.yml` (rendered by `_pages/members.md`) |
| Publication list | `_data/publications.json`: **generated, never edit by hand** |
| Publication curation | `_data/publication_overrides.yml` |
| Publication fetcher | `scripts/fetch_publications.py` |
| Photos | `assets/images/` |

## Adding a new paper or preprint

Papers come from PubMed (searched on Aashish's full name), preprints also from
Europe PMC, and PDB codes from RCSB. Lab members are bolded automatically.

1. Run the fetcher from the repo root and note its log:
   `~/.venvs/labsite/bin/python scripts/fetch_publications.py`
2. Check whether the paper is now in `_data/publications.json` (match on DOI). If
   it is, go to step 4.
3. If it's missing, find out why and fix it in `_data/publication_overrides.yml`,
   then run the fetcher again:
   - **Too new for PubMed** (published in the last few weeks): add its DOI under
     `include_dois:`. Details come from Crossref until PubMed has it.
   - **On PubMed but the lab isn't named** (e.g. consortium authorship): add the
     PMID under `include:`.
   - **A preprint that was published** but still shows as `unlinked` in the log:
     add `preprint_pmid: published_pmid` under `supersedes:`. Preprints from
     Europe PMC have IDs like `PPR1357416`.
   - **A paper that shouldn't be listed** (duplicate, wrong person): add its PMID
     (or `PPR…` ID) under `exclude:`. Never delete entries from the JSON.
4. Compare the new list with the old one and tell the person what changed (new,
   removed, merged papers, and which authors are bolded):

   ```bash
   git show HEAD:_data/publications.json > /tmp/pubs_before.json
   python3 - <<'EOF'
   import json
   old = {p["pmid"]: p for p in json.load(open("/tmp/pubs_before.json"))}
   new = {p["pmid"]: p for p in json.load(open("_data/publications.json"))}
   for k, p in new.items():
       if k not in old:
           print("NEW ", p["year"], p["journal"], "|", p["title"][:70], "| bold:", p["lab_authors"])
   for k, p in old.items():
       if k not in new:
           print("GONE", p["year"], p["journal"], "|", p["title"][:70])
   print(len(old), "->", len(new), "papers")
   EOF
   ```

   A preprint that "disappears" while its published version appears is expected:
   the published paper carries a bioRxiv link instead. There's no automatic
   update, so each run also picks up any other papers published since the last
   one; mention those too.
5. If a lab member isn't bolded, either they're missing from `_data/authors.yml`
   or PubMed spells their name differently. Add that exact spelling (as it
   appears in `authors` in the JSON, e.g. `Del Torrent CL`) under
   `lab_author_names:`.

## Adding, editing, or removing members

Everything is in `_data/authors.yml`. Each person is one entry keyed
`lastname-firstname`. Keep the file's existing formatting.

```yaml
lastname-firstname:
  name:     First Last
  bio:      Postdoctoral Scholar          # role line, shown in bold
  fullbio:  "Paragraph shown on the Members page."
  avatar:   /assets/images/lastname-firstname.jpg
  member:   true
  current:  true
  start:    2026
  email:    first.last@ucsf.edu
  gscholar: https://scholar.google.com/citations?user=...
  website:  https://example.com/
  twitter:  handle                     # no @
  bluesky:  name.bsky.social             # no @
  orcid:    https://orcid.org/0000-0000-0000-0000
  linkedin: https://www.linkedin.com/in/...   # their name links here
```

LinkedIn, Google Scholar, ORCID, X/Twitter, and Bluesky show as icons next to the
person's name; email and website show as text under their role.

- **Grouping is automatic from `bio`:** text containing "Postdoc" goes under
  Postdocs, "Graduate student" under Graduate students, everything else under
  Staff. The PI (bio mentions "Professor") stays at the top. So write the role
  plainly, e.g. `Graduate student, Biophysics` or `Postdoctoral Scholar`.
- **Order within a group is tenure, longest first** (by `start` year,
  alphabetical within a year). Place a new person accordingly; a new student
  usually goes last among the students. Dates of current members aren't shown on
  the site.
- **Photos:** ask the person to save the photo (e.g. in Downloads) and tell you
  its name. Make it a square-ish JPEG about 500 px and under 300 kB, saved as
  `assets/images/lastname-firstname.jpg`. On a Mac:
  `sips -s format jpeg -Z 500 "<photo>" --out assets/images/lastname-firstname.jpg`
  If it's far from square, tell them it may look cropped oddly. Without a photo,
  use `/assets/images/gpcr.png` (the receptor placeholder).
- **Don't guess** emails, profile links or handles, years, or bios. Ask for anything you
  don't have, or leave the field out.
- **Someone leaving:** set `current: false`, add `end: <year>` and
  `next: <where they went>`, and move the entry to the top of the section under
  `## Former members` (most recent leavers first). Former members show only their
  role, years, and next position.
- Changing someone's name or adding a person can change who's bolded on the
  Publications page: run the fetcher afterwards and include
  `_data/publications.json` in the commit.

## Publishing

1. Describe the change to the person in plain words and ask before publishing.
2. Commit only the files you changed, with a short message saying what was added
   or changed, then `git push origin master`.
3. Confirm it's live: wait about a minute, then fetch the page with a
   cache-busting query, e.g.
   `curl -s "https://mangliklab.com/publications/?nc=$RANDOM" | grep -c "<title text>"`.
   `gh run list --repo mangliklab/mangliklab.github.io --limit 1` shows the
   GitHub Pages build ("pages build and deployment"). If the build failed, say so
   and follow "If something goes wrong" above.
4. Give the person the page link and mention the Cmd+Shift+R refresh.

## Optional: previewing locally

`bundle exec jekyll serve` serves the site at http://localhost:4000 if Ruby and
the `github-pages` gem are installed. Setting that up can be fiddly; for changes
that only touch data files, it's fine to skip the preview and check the live
site after publishing.
