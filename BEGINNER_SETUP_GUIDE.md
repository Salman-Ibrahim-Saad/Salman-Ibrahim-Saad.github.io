# Beginner Setup Guide

This guide assumes you have no prior website or coding experience.

## What the main files mean

- `_quarto.yml`: the main website settings file. It controls the website title, navigation menu, theme, and links.
- `index.qmd`: the homepage.
- `about.qmd`: the About page.
- `research.qmd`: the Research page.
- `projects.qmd`: the Projects page.
- `publications.qmd`: the Publications page.
- `teaching.qmd`: the Teaching page.
- `cv.qmd`: the CV page.
- `contact.qmd`: the Contact page.
- `styles.scss`: design settings for light mode.
- `styles-dark.scss`: design settings for dark mode.
- `assets/images/`: folder for images.
- `assets/cv/`: folder for your CV PDF.
- `.github/workflows/publish.yml`: a GitHub automation file that builds and publishes the website.

## Step 1: Create the website repository

1. Go to GitHub.
2. Click the `+` button near the top-right.
3. Click `New repository`.
4. Repository name: `Salman-Ibrahim-Saad.github.io`
5. Set the repository to `Public`.
6. Do not add README, .gitignore, or license yet.
7. Click `Create repository`.

## Step 2: Upload the website files

1. Open the new repository.
2. Click `uploading an existing file`.
3. Drag all files and folders from this package into the upload area.
4. Scroll down.
5. Write a commit message such as `Initial academic website`.
6. Click `Commit changes`.

## Step 3: Wait for the website to build

1. In the repository, click the `Actions` tab.
2. You should see a workflow named `Quarto Publish`.
3. Wait until it shows a green check mark.
4. This may take a few minutes.

## Step 4: Turn on GitHub Pages

1. Open repository `Settings`.
2. Click `Pages` in the left sidebar.
3. Under `Build and deployment`, choose `Deploy from a branch`.
4. Branch: `gh-pages`.
5. Folder: `/ (root)`.
6. Click `Save`.

## Step 5: Open the website

After a few minutes, open:

`https://salman-ibrahim-saad.github.io`

## Step 6: Replace the CV later

To replace the CV:

1. Prepare your final public CV PDF.
2. Rename it exactly: `Salman-Ibrahim-Saad-CV.pdf`.
3. Upload it to `assets/cv/`.
4. Replace the old file.
5. Commit the change.

## Step 7: Update text later

To update a page:

1. Click the file name, for example `about.qmd`.
2. Click the pencil icon.
3. Edit the text.
4. Scroll down.
5. Click `Commit changes`.
6. Wait for GitHub Actions to rebuild the website.
