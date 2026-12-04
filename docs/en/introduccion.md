# Introduction and Git Architecture

## What is version control?

Imagine you're working on a school assignment. Every time you make an important change, you save a new copy "just in case". Your folder ends up looking like this:

```text
final_assignment.docx
final_assignment_v2.docx
final_assignment_v2_GOOD.docx
final_assignment_v2_GOOD_really.docx
```

It's a mess: you don't know what changed in each copy, they take up space and, if you work with a classmate, it's easy for one of you to delete the other's work.

A **version control system** solves this. It's a program that:

* **Keeps a history** of every change, like a photo album of your project.
* Lets you **go back** to any earlier version.
* Records **who** changed **what** and **when**.
* Allows **several people** to work on the same thing without getting in each other's way.

With Git you have **a single folder** and, inside it, the whole history of changes.

### Types of version control systems

You don't need to memorise these; they're just here to show where Git fits:

| Type | How it works (in simple terms) | Examples |
| :--- | :--- | :--- |
| **Local** | The history is only on your computer. If it breaks, you lose it. | RCS |
| **Centralised** | There is a single "boss" computer (server) with the history. If it goes down, nobody can work. | Subversion (SVN), CVS |
| **Distributed** | **Everyone has a full copy** of the history. If one computer fails, the others still have everything. | **Git**, Mercurial |

## What is Git?

**Git** is a free version control program. It was created by **Linus Torvalds in 2005** (the same person who created Linux) and today almost every IT company in the world uses it.

Why is it so popular?

* :material-lightning-bolt: **It's fast:** it works on your own computer, without waiting for the Internet.
* :material-source-branch: **You can try things without fear:** you can create a "test copy" (branch) in a second.
* :material-shield-check: **It's safe:** Git gives each version a unique code, like a fingerprint. If someone tried to secretly change the history, Git would notice.
* :material-lan-disconnect: **It works offline:** you can save versions on the train or without Wi-Fi.
* :material-license: **It's free and open source.**

## Key concepts

These are the words you'll hear most often. Don't worry if you don't understand them all yet; you'll see them in practice later on.

| Word | What it means (with an example) |
| :--- | :--- |
| **Repository** (or "repo") | Your project folder, watched by Git. Inside it there is a hidden folder called `.git` where the history is stored. |
| **Commit** | A "snapshot" of your project at a specific moment, with a note explaining what you did. Like a save point in a video game. |
| **Branch** | A parallel copy of the project to try something without touching the good version. The main branch is called `main`. |
| **HEAD** | A marker that says "you are here": which branch and which snapshot you're working on right now. |
| **Remote** | A copy of your repository stored on the Internet (for example, on GitHub). It's usually called `origin`. |
| **Clone** | Downloading a repository from the Internet to your computer. |
| **Merge** | Combining the changes from one branch into another. |

## The three main states of Git

This is the most important idea in Git. Your changes go through **three areas** before they are saved. Think of it as **sending a parcel**:

1. **Working directory**: your normal folder, where you write and edit files. It's like your **desk**, where you get things ready.
2. **Staging area**: an in-between area where you choose which changes you want to save. It's like **putting things in the box** before closing it.
3. **Local repository** (the `.git` folder): where Git stores the snapshots (commits) forever. It's like **sealing the box and adding a label** with the date and a note.

Why does the in-between area exist? So you can choose: if you've changed five files but only three are ready, you put just those three in the box.

## Workflow diagram

This picture shows the path your changes follow, from your computer to the Internet:

![Git architecture and workflow](img/arquitectura.svg)

The everyday cycle is:

1. **Edit** your files in your folder (working directory).
2. **Choose** which changes to save with `git add` → they go to the staging area.
3. **Save** the snapshot with `git commit` → it's now in your history.
4. **Upload** your snapshots to the Internet with `git push` → your teammates can now see them.
5. **Download** what your teammates have done with `git pull`.

## Lifecycle of a file

Git gives each file a "label" depending on its state:

![Lifecycle of a file in Git](img/ciclo-vida.svg)

* **Untracked**: a new file that Git isn't watching yet. Git knows it exists, but doesn't save it.
* **Unmodified**: a file Git is watching that you haven't touched since the last snapshot.
* **Modified**: you've changed the file, but haven't put it in the box yet.
* **Staged**: the change is already in the box and will be included in the next snapshot.

??? note "Are Git and GitHub the same thing? No."
    * **Git** is the **program** you install on your computer. It keeps the history in your folder.
    * **GitHub** is a **website** where you can upload your repositories to keep them online, share them and work as a team.

    A comparison: Git is like the camera and GitHub is like an online album where you share the photos. There are other websites similar to GitHub, such as **GitLab** or **Bitbucket**, and they all use Git.

If you want to learn more later on, there is a free official book: [Pro Git](https://git-scm.com/book/en/v2).

[Next: Installation :material-arrow-right:](instalacion.md){ .md-button }
