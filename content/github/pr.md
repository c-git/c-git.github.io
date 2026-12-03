+++
title = "Github PRs"
date = 2026-12-02
extra = { series = "GitHub" }
taxonomies = { tags = ["GitHub"] }
+++

# Rebase a PR where author has gone AWOL

From the PR page you can open up a codespace (was in the top right at this time in a drop down under an icon that looks like two angel brackets `< >`)

Then [install rust](@/github/codespaces/index.md#install-rust-only).

Then create a main branch from the upstream you want to rebase against

```sh
git fetch upstream main
git switch -c main upstream/main
```

Switch back to the previous branch, use `git branch` to see the list of branches.

Then Rebase (handling conflicts as needed) using

```
git rebase main
```

# How to push to your fork when working on a PR but you don't have commit access

```sh
git remote add my-fork <URL-of-your-fork>
git push my-fork
```
