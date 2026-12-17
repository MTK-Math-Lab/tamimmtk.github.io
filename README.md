# Md. Tamim Khandakar: academic portfolio

Personal website for GitHub Pages. It is a single `index.html` page, plus `cv.pdf`, `photo.jpg` and a `certificates` folder.

## Put it online

1. Sign in to GitHub. Create a new **public** repository named exactly `YOUR-USERNAME.github.io`, using your own GitHub username.
2. Unzip the download first. In the new repository, click **Add file > Upload files**. Drag in `index.html`, `cv.pdf`, `photo.jpg`, `README.md` and the whole `certificates` folder, then click **Commit changes**. Keep the folder name, because the page links to `certificates/...`.
3. Go to **Settings > Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, choose the **main** branch and the **/ (root)** folder, then click **Save**.
4. Wait a minute or two, then open `https://YOUR-USERNAME.github.io`.
       
## Common edits

- **New paper:** in `index.html`, find `const pubs=[` and copy one `{t:..., a:..., v:..., s:..., ok:...}` entry. Set `ok:true` for accepted papers and `ok:false` for papers under review.
- **Research interests:** edit the list under `const interests=[`.
- **New certificate:** add the image to `certificates/`, then add `links:[['Presentation certificate','certificates/your-file.jpg']]` to that paper's entry.
- **New photo:** replace `photo.jpg` with a square image of the same name.
- **Updated CV:** upload a new file named `cv.pdf` so it replaces the old one.
- **Google Scholar, LinkedIn or GitHub links:** search for `Add more links here` near the bottom of `index.html`, remove the `<!--` and `-->` around the example buttons, and put your real URLs in.
- **Vegetation simulation:** the hero animation is a Klausmeier-type model running in the browser. Its parameters are on the line that starts with `const W=cv.width`.
                                      .
