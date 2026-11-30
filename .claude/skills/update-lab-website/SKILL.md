---
name: update-lab-website
description: Update the Manglik Lab website (mangliklab.com, GitHub repo mangliklab/mangliklab.github.io). Use when asked to add a new paper or preprint (a DOI, bioRxiv, journal, or PubMed link), refresh the publication list, or add, edit, or remove a lab member (someone joined or left the lab, a new photo, bio, email, or Google Scholar link).
---

# Updating the Manglik Lab website

The site is Jekyll with the Minimal Mistakes theme, built by GitHub Pages from the
`master` branch of `mangliklab/mangliklab.github.io` and served at
https://mangliklab.com. **Pushing to `master` publishes the change within about a
minute**, so show the person what will change and get a clear yes before pushing.

## Getting set up

1. Work in a clone of the repo. If there isn't one:
   `git clone https://github.com/mangliklab/mangliklab.github.io.git`
2. Run `git pull` on `master` before changing anything.
3. Pushing needs GitHub access with write permission to the repo (e.g. `gh auth
   login`). Without it, prepare the edits and tell the person exactly which file
   to change and what to paste, so they can do it in GitHub's web editor.
4. The publication script needs Python 3 with PyYAML. Use a virtual environment
   outside the repo, for example:
   `python3 -m venv ~/.venvs/labsite && ~/.venvs/labsite/bin/pip install pyyaml`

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
   it is, you're done with step 3.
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
4. Compare the new list with the old one and report what changed (new, removed,
   merged papers, and which authors are bolded):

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
   the published paper carries a bioRxiv link instead.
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
  twitter:  handle
```

- **Grouping is automatic from `bio`:** text containing "Postdoc" goes under
  Postdocs, "Graduate student" under Graduate students, everything else under
  Staff. The PI (bio mentions "Professor") stays at the top. So write the role
  plainly, e.g. `Graduate student, Biophysics` or `Postdoctoral Scholar`.
- **Order within a group is tenure, longest first** (by `start` year,
  alphabetical within a year). Place a new person accordingly; a new student
  usually goes last among the students. Dates of current members aren't shown on
  the site.
- **Photos:** square headshot, about 500 px, under 300 kB, saved in
  `assets/images/` and named `lastname-firstname.jpg`. Without one, use
  `/assets/images/gpcr.png` (the receptor placeholder).
- **Don't guess** emails, Scholar links, years, or bios. Ask for anything you
  don't have, or leave the field out.
- **Someone leaving:** set `current: false`, add `end: <year>` and
  `next: <where they went>`, and move the entry to the top of the section under
  `## Former members` (most recent leavers first). Former members show only their
  role, years, and next position.
- Changing someone's name or adding a person can change who's bolded on the
  Publications page: run the fetcher afterwards and include
  `_data/publications.json` in the commit.

## Publishing

1. Show the person a summary of the change (and the diff for `authors.yml`) and
   ask before pushing.
2. Commit only the files you changed, with a short message saying what was added
   or changed, then `git push origin master`.
3. Confirm it's live: wait about a minute, then fetch the page with a
   cache-busting query, e.g.
   `curl -s "https://mangliklab.com/publications/?nc=$RANDOM" | grep -c "<title text>"`.
   `gh run list --repo mangliklab/mangliklab.github.io --limit 1` shows the
   GitHub Pages build ("pages build and deployment").
4. Tell the person that if they still see the old version, a hard refresh
   (Cmd+Shift+R) clears it; browsers keep the old page for up to 10 minutes.

## Optional: previewing locally

`bundle exec jekyll serve` serves the site at http://localhost:4000 if Ruby and
the `github-pages` gem are installed. Setting that up can be fiddly; for changes
that only touch data files, it's fine to skip the preview and check the live
site after pushing.

## Monthly automation

`.github/workflows/publications.yml` runs the fetcher on the 1st of each month and
opens a pull request; merging it publishes the new papers. It can also be run
from the Actions tab ("Refresh publications"). Opening that pull request requires
a repo admin (Aashish or Daniel Hogan) to enable Settings → Actions → General →
"Allow GitHub Actions to create and approve pull requests".
