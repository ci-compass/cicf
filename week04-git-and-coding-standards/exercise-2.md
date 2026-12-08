# CICF Week 4 Exercise 2 — Resolving a Merge Conflict

In this exercise you will create a merge conflict and resolve it.

## Setup

If you don't already have the `~/test` repository from the tutorial, create one:

    mkdir ~/test
    cd ~/test
    git init
    echo "Test Repository" > README.md
    git add README.md
    git commit -m "Initial commit"

Make sure you are on the `main` branch:

    cd ~/test
    git checkout main

## Steps

1. Edit `README.md` so the first line says `Test Repository - Main Version`. Save, then commit:

        echo "Test Repository - Main Version" > README.md
        git add README.md
        git commit -m "Add title on main"

2. Create a new branch called `experiment` and switch to it:

        git checkout -b experiment

3. Edit `README.md` so the first line says `Test Repository - Experiment Version`. Save, then commit:

        echo "Test Repository - Experiment Version" > README.md
        git add README.md
        git commit -m "Update title on experiment"

4. Switch back to `main` and make a conflicting change:

        git checkout main
        echo "Test Repository - Updated Version" > README.md
        git add README.md
        git commit -m "Update title on main"

5. Now merge the `experiment` branch:

        git merge experiment

Git will report a conflict because both branches changed the same line.

6. Open `README.md`. You will see conflict markers that look like this:

    ```
    <<<<<<< HEAD
    Test Repository - Updated Version
    =======
    Test Repository - Experiment Version
    >>>>>>> experiment
    ```

    The section between `<<<<<<< HEAD` and `=======` is what is on your current branch (`main`).
    The section between `=======` and `>>>>>>> experiment` is what is on the branch being merged.

7. Edit the file to resolve the conflict. Remove the conflict markers and keep whichever version you prefer, or combine them into something new. For example:

    ```
    Test Repository - Merged Version
    ```

8. Save the file, then tell Git the conflict is resolved:

        git add README.md
        git merge --continue

    You will be asked to write a commit message for the merge commit. Save and close the editor.

9. Verify the merge by looking at the history:

        git log --graph --oneline

    You should see the two branches joining together at the merge commit.
