# How to update this site

Everything is done on github.com in your browser. After any change, the live site updates by itself, usually within a few minutes (up to 10).

## What's where

| To change | Open |
|---|---|
| Name, intro, homepage photo, skills, email, LinkedIn, resume | `_config.yml` |
| A project's text | `_projects`, then the project's file |
| A project's photos and videos | `media`, then the folder with the same name |
| The About page | `about.md` (its photo goes in `media/about`) |

You can ignore `_includes`, `_layouts`, `assets` and `index.html`. They control the design.

## Edit text

1. Open the file and click the pencil icon.
2. Type your changes. Click **Preview** to check the text (photos and videos won't show there, only on the site).
3. Click **Commit changes**. That is GitHub's word for save.

At the top of each project, between the two `---` lines, keep the quotation marks. Don't use double quotes inside them; use single quotes instead. Leave a line as `""` to hide it.

- `cover`: file name of the main photo or video
- `cover_whole`: add `cover_whole: true` to show a tall photo in full instead of cropping it
- `under_cover`: optional photos or videos shown side by side right under the main one, like `under_cover: ["one.mp4", "two.mp4"]`
- `under_cover_caption`: optional caption for those
- `document`: optional PDF in the project's media folder, shown as a big link under the main photo
- `document_text`: the words for that link
- `same_size`: add `same_size: true` to show every photo and video in the text at one size (best for tall ones), or `same_size: "4/5"` to choose the shape
- `order`: 1 comes first

Below the second `---`, just write. Leave a blank line between paragraphs.

- `## Heading` makes a heading
- `**bold**` makes bold text
- `- item` makes a bullet
- `[words](https://address)` makes a link

## Add photos and videos

1. Open `media`, then the project's folder.
2. Click **Add file**, then **Upload files**. Drag the files in and click **Commit changes**.
3. In the project's text file, on a line of its own, write:

       ![Your caption](climb.mp4)

Photos and videos work the same way. Put two on back-to-back lines to show them side by side. To use one as the main image, put its file name in `cover`.

Rules for files:

- The name must match exactly, including capitals. No spaces: use `rover-side.jpg`, not `rover side.jpg`.
- Use `.jpg` or `.png` photos and `.mp4` videos. Straight-from-iPhone `.mov` and `.heic` files won't play or show for many visitors.
- 25 MB per file at most. Short clips load faster.
- Phone photos and videos often contain the location where they were taken. Remove it before uploading.

## Add a project

1. Open `_projects/new-project.md`, click the pencil, and copy everything. Cancel.
2. Go back to `_projects`, click **Add file**, then **Create new file**. Name it something like `battle-robot.md`.
3. Paste, fill it in, and delete the line `published: false`. Commit.
4. For its media, open the `media` folder, click **Add file**, then **Create new file**, and type `battle-robot/readme.txt` as the name. Add any word as the content and commit. That creates the folder, and you can now upload into it.

The folder and the project file must have the same name.

## Good to know

- Each `## Heading` in a project becomes a link in the menu on the left.
- Your email, LinkedIn and resume links appear once you fill them in.
- Everything in this repository is public, including projects marked `published: false` and older versions of files. Don't upload anything confidential.
- If the site doesn't update, open the **Actions** tab. A red mark means the last change has a mistake, most often a missing quotation mark.
