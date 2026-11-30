# Updating the lab website

You can update https://mangliklab.com by asking Claude in plain English. You don't
need to know anything about code.

## How to make a change

1. Open **Claude** on your computer and go to the **Code** tab.
2. Open the **mangliklab.github.io** folder (it's set up on your computer already).
3. Type what you want, for example:
   - *"Add this new paper: https://www.biorxiv.org/content/10.64898/..."*
   - *"Jane Smith joined the lab as a postdoc in 2027. Her email is
     jane.smith@ucsf.edu."*
   - *"Sam Lee left the lab in 2027 and is now a scientist at Genentech."*
   - *"Add a photo for Jane Smith. It's called jane.jpg in my Downloads folder."*
4. Claude makes the change and tells you what will appear on the website, then
   asks **"Should I publish this?"** Check the names and spelling, then say yes,
   or tell it what to fix.
5. The website updates within about a minute. If you still see the old version,
   press **Cmd+Shift+R** (Ctrl+Shift+R on Windows) to refresh.

Nothing goes on the website until you say yes.

## Good to know

- **Papers aren't added automatically.** When a paper or preprint comes out, send
  Claude the link. Claude also adds any other new lab papers it finds at the same
  time, and tells you which.
- **Photos:** save the photo somewhere easy, like Downloads, and tell Claude the
  file name. A clear, roughly square headshot works best.
- **If Claude says something went wrong** or it can't publish, don't worry: it
  won't have changed the website. Contact whoever looks after the website
  (currently Matthew Howard).

---

## Setting up a new computer (for whoever looks after the website)

1. Install **Claude Desktop** and sign in.
2. Make sure the person has a **GitHub account with write access** to
   `mangliklab/mangliklab.github.io` (a repo admin, Aashish or Daniel Hogan,
   can add them).
3. Install **git**, the **GitHub CLI** (`gh`), and **Python 3**, then log in to
   GitHub with `gh auth login`.
4. Copy the website to the computer:
   `gh repo clone mangliklab/mangliklab.github.io`
5. Open that folder in Claude Desktop's Code tab and ask: *"Check that this
   computer is set up to update the website."* Claude checks everything and
   finishes the setup it can do itself.
