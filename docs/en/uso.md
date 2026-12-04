# Usage and Operation

You've got Git installed. Now you're going to learn how to use it. Every command is typed in the terminal, **inside your project folder**.

!!! tip "How to read the code blocks"
    Everything after a hash sign `#` is a **comment**: an explanation for you. The computer ignores it, so you can copy it without any problem.

## 1. Create or get a repository

First you need a **repository**, that is, a folder watched by Git. There are two ways:

=== "Create a new repository"

    If you're starting a project from scratch:

    ```bash
    mkdir my-project    # Create a folder called my-project
    cd my-project       # Go into that folder
    git init            # Tell Git to start watching it
    ```

    Git creates a hidden folder inside called `.git`. That's where it will keep the whole history. **Don't delete it or touch it.**

=== "Clone an existing repository"

    If the project already exists on GitHub (for example, a teammate created it), you download it with `git clone`:

    ```bash
    git clone git@github.com:username/my-project.git   # Download the project
    cd my-project                                      # Go into the folder
    ```

    You get the whole project, **with all its history**.

## 2. Saving changes: `status`, `add` and `commit`

Saving a version in Git always takes two steps: **choosing** which changes to save (`add`) and **saving** them with a note (`commit`). Remember the parcel example: first you put things in the box and then you seal it.

### Check the status

`git status` tells you the state of your files. Use it whenever you're unsure: it doesn't change anything, it just tells you.

```bash
git status
```

![Output of the git status command](img/terminal-status.svg)

* In **green**: changes already in the box that will be saved in the next snapshot.
* In **red**: changes or new files you haven't put in the box yet.

### Stage changes

With `git add` you choose which changes go into the box:

```bash
git add file.txt      # Add one specific file
git add docs/         # Add a whole folder
git add .             # Add all changes (the dot means "everything here")
```

### Commit changes

With `git commit` you seal the box and save the snapshot. After `-m` you write, in quotes, a short sentence explaining what you did:

```bash
git commit -m "Add the home page"
```

!!! tip "Write messages people can understand"
    In a month you won't remember what you did. "Add the home page" helps; "changes" doesn't help at all.

### See the differences before committing

If you want to see exactly which lines you've changed before saving:

```bash
git diff             # Changes NOT in the box yet
git diff --staged    # Changes ALREADY in the box
```

Lines you added appear with `+` (in green) and lines you removed with `-` (in red).

## 3. View the history

The history is the list of all the snapshots (commits) you've saved:

```bash
git log                          # Full history, with author and date
git log --oneline                # Short version: one line per commit
git log --oneline --graph --all  # History as a drawing, with all branches
git show a3f9c21                 # Details of one specific commit
```

![History as a graph with git log](img/terminal-log.svg)

Each commit has a **code** (for example `a3f9c21`), which works like its ID card. You'll use it to refer to that commit. The names in brackets tell you where each branch is and where you are (`HEAD`).

!!! tip "To get out of the history"
    If the history is long, the terminal lets you move around with the arrow keys. To exit, press the ++q++ key.

## 4. Working with branches

A **branch** is a parallel copy of your project for trying things out without breaking the good version. It's like writing a rough draft on a separate sheet: if it turns out well, you copy it into the final version; if not, you throw it away and nothing has happened.

The main branch is called `main`. Usually you create a new branch for each thing you want to do and, when it works, you **merge** it (combine it) into `main`.

![Diagram of creating and merging branches](img/ramas.svg)

```bash
git branch                       # Show the branches (yours has a *)
git switch -c feature/login      # Create a branch called feature/login and switch to it
# ... work as usual here: edit, add and commit ...
git switch main                  # Go back to the main branch
git merge feature/login          # Combine the branch's changes into main
git branch -d feature/login      # Delete the branch, it's no longer needed
```

??? note "In other tutorials you'll see `git checkout`"
    `git checkout -b branch` does the same as `git switch -c branch`. It's the old way; today `switch` is recommended because its name makes it clearer what it does ("switch branch").

### Resolving conflicts

Sometimes Git can't combine two branches by itself. This happens when **both have changed the same line** of a file: Git doesn't know which one to keep, so it asks you. This is called a **conflict**, and it's normal: you haven't broken anything.

Git marks both versions in the file like this:

```text
<<<<<<< HEAD
Title: Git Guide
=======
Title: Git Manual
>>>>>>> feature/login
```

* What's between `<<<<<<<` and `=======` is **your version** (from the branch you're on).
* What's between `=======` and `>>>>>>>` is **the other branch's version**.

To resolve it:

1. Open the file, leave the text you want and **delete the three marker lines** (`<<<<<<<`, `=======` and `>>>>>>>`).
2. Put the fixed file in the box: `git add file.md`
3. Save the merge: `git commit`

!!! tip "Visual Studio Code helps you"
    VS Code shows conflicts with buttons: **Accept Current Change** (keep yours), **Accept Incoming Change** (keep the other branch's) and **Accept Both Changes** (keep both).

## 5. Working with remote repositories (GitHub)

So far everything was on your computer. To work as a team, we use a copy on the Internet (on GitHub) that acts as a **meeting point**: each person **uploads** their changes (`push`) and **downloads** everyone else's (`pull`).

![Collaborative workflow between two teammates and GitHub](img/flujo-colaborativo.svg)

### Link a local repository to GitHub

If you created the project on your computer with `git init` and now want to upload it to GitHub:

1. On GitHub, click **New repository** and create an empty one (without ticking the README option).
2. Copy these commands, replacing the address with your repository's:

```bash
git remote add origin git@github.com:username/my-project.git   # Connect your folder to GitHub
git branch -M main                                             # Make sure your branch is called main
git push -u origin main                                        # Upload your work for the first time
```

You only need to type all that the first time. From then on, `git push` and `git pull` are enough.

### Everyday syncing

```bash
git pull         # Download your teammates' changes and combine them with yours
git push         # Upload your commits to GitHub
git fetch        # Just check for new changes, without combining them yet
git remote -v    # Show which online repository you're connected to
```

!!! warning "Always `pull` before you `push`"
    Get into the habit of running **`git pull` when you start working and before uploading your changes**. If your teammate has uploaded something you don't have, GitHub won't let you upload yours and you'll see the error *"Updates were rejected"*. You fix it by running `git pull` and then `git push` again.

## 6. Undoing changes

Everyone makes mistakes. Find what happened to you in the table:

| This happened to me... | Solution |
| :--- | :--- |
| I broke a file and want it back as it was in the last snapshot | `git restore file.txt` |
| I put a file in the box (`add`) by mistake | `git restore --staged file.txt` |
| I made a mistake in the last commit message (and haven't uploaded it yet) | `git commit --amend -m "correct message"` |
| I want to undo the last commit but keep my changes | `git reset --soft HEAD~1` |
| I want to cancel a commit I already uploaded to GitHub | `git revert a3f9c21` |

!!! danger "Be careful with `git reset --hard`"
    This command deletes the changes you haven't saved **and they cannot be recovered**. If a commit is already on GitHub, always use `git revert`: instead of erasing history, it creates a new commit that undoes the old one, so your teammates don't run into problems.

## 7. Ignoring files with `.gitignore`

There are files you **never want to save** in Git: passwords, temporary files, folders that are generated automatically... For that, you create a file called `.gitignore` in the main project folder and write in it what Git should ignore, one thing per line:

```gitignore
# Folders of downloaded programs and libraries
venv/
node_modules/

# Folder MkDocs generates when building the website
site/

# Passwords and keys (they must never be uploaded!)
.env
*.key

# Files the operating system creates on its own
.DS_Store
Thumbs.db
```

The asterisk `*` means "anything": `*.key` ignores every file that ends in `.key`.

## 8. Other utilities

### Save changes temporarily (`stash`)

Imagine you're in the middle of something and need to switch branches urgently, but your work isn't ready for a commit. `stash` keeps it in a temporary "drawer":

```bash
git stash         # Put your unfinished work in the drawer and leave the folder clean
git stash list    # Show what's in the drawer
git stash pop     # Take out the last thing you put in the drawer
```

### Version tags (`tag`)

A tag is an easy-to-remember name for an important commit, for example the first finished version:

```bash
git tag -a v1.0 -m "First finished version"   # Create the v1.0 tag
git push origin v1.0                          # Upload it to GitHub
```

### Publish this documentation on GitHub Pages

This very website is published with a single command:

```bash
mkdocs gh-deploy
```

MkDocs builds the website and uploads it to GitHub, which publishes it online for free.

[Next: Conclusions :material-arrow-right:](conclusiones.md){ .md-button }
