# avinsit123.github.io

Personal site. Plain HTML + one stylesheet: no build step, no dependencies.

## Files

- `index.html` — Home: summary, experience, projects, skills, education
- `about.html` — About: photo, "Now", bookshelf
- `blog.html` — Blog: list of posts
- `posts/<slug>/index.html` — one folder per post (old-site URLs like `/posts/Linkedin1` keep working)
- `photo.jpg`, `images/` — About-page photo and post images
- `style.css` — all styling, shared by every page
- `resume.pdf` — linked from the "Resume" button (phone number removed)
- `.nojekyll` — tells GitHub Pages to serve files as-is

## Common updates

- **New blog post:** copy `posts/UdacityPost/` to `posts/<new-slug>/` and replace the title, date and article text. Then in `blog.html`, copy one `<li>` to the top of the list and point it at the new folder.
- **"Now" section:** edit the list in `about.html` and bump the "Updated" date.
- **Photo:** replace `photo.jpg` (portrait, 4:5 works best).
- **New job / bullet:** edit the matching `<article class="entry">` in `index.html`.
- **New resume:** replace `resume.pdf` (keep the filename).
- **Social links:** the footer is repeated at the bottom of every page (including posts); find-and-replace across files.

Preview by opening any `.html` file in a browser. Pushing to the default branch redeploys in ~1 minute.
