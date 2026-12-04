# Conclusions and Best Practices

With Git, folders full of copies like `final_assignment_v2_GOOD.docx` are a thing of the past. You have a single folder with the whole history, you can go back whenever you want and you can work as a team without losing anything.

## Main proven advantages

* :material-history: **You know what happened at every moment:** every change is recorded with its author, date and a note explaining it.
* :material-account-group: **Teamwork without the mess:** everyone works on their own computer and then the changes are combined.
* :material-source-branch: **You can try things without fear:** branches let you experiment without breaking what already works.
* :material-backup-restore: **Mistakes can be fixed:** you can go back to any earlier version in seconds.
* :material-rocket-launch: **Publishing is easy:** with GitHub Pages you can put your project online for free, like this website.

## Benefits for companies

Git isn't just for programmers. In a company it makes a real difference:

| Situation | Without Git | With Git |
| :--- | :--- | :--- |
| **Backups** | You have to remember to make them by hand | Every commit is a copy, and it's also on GitHub |
| **Teamwork** | Sending files by email or USB | Everyone works on the same shared project |
| **Something stops working** | Nobody knows what was changed | You find the exact change and undo it |
| **Knowing who did what** | Impossible | Every change has an author and a date |
| **Price** | — | Free |

## Recommended best practices

These habits will save you a lot of trouble:

* **Make small, frequent commits:** it's better to save each step separately than everything at once at the end of the day.
* **Write clear messages:** they should explain what you did. Avoid messages like *"changes"* or *"stuff"*.
* **Use `.gitignore`:** so you never upload passwords or junk files.
* **One branch per task:** don't work directly on `main`; that way the good version is always safe.
* **Sync often:** run `git pull` when you start and before every `git push`.

### Commit message convention

Many teams start the message with a word that shows **what kind of change** it is. That way a quick look at the history tells you everything:

| Word | When to use it | Example |
| :--- | :--- | :--- |
| `feat:` | You add something new | `feat: add login screen` |
| `fix:` | You fix a bug | `fix: fix broken link in the menu` |
| `docs:` | You change the documentation | `docs: complete installation section` |
| `style:` | You change the look or formatting, not what it does | `style: adjust YAML indentation` |
| `refactor:` | You reorganise the code without changing what it does | `refactor: split validation functions` |
| `chore:` | Maintenance tasks | `chore: update .gitignore` |

## Essential commands cheat sheet

The commands you'll use most, in a single table:

| Command | What it's for |
| :--- | :--- |
| `git init` | Start using Git in a folder. |
| `git clone <address>` | Download a project from GitHub. |
| `git status` | See the state of your files. |
| `git add <file>` | Choose which changes to save (put them in the box). |
| `git commit -m "message"` | Save the snapshot with a note. |
| `git diff` | See which lines you've changed. |
| `git log --oneline` | See a short version of the history. |
| `git switch -c <branch>` | Create a new branch and switch to it. |
| `git merge <branch>` | Combine another branch into yours. |
| `git pull` | Download your teammates' changes. |
| `git push` | Upload your changes to GitHub. |
| `git restore <file>` | Undo the changes to a file. |
| `git revert <code>` | Cancel a commit that's already been pushed. |
| `git stash` | Put unfinished work in a temporary drawer. |

## Final conclusion

Git is an essential tool in IT, and not only for programming: system administrators use it to keep their scripts and configuration files, and documentation teams use it to write guides like this one. The commands take a little getting used to at first, but after a few days of practice they become second nature, and the peace of mind of never losing your work is more than worth it.

[Back to home :material-home:](index.md){ .md-button .md-button--primary }
