# Kolade Adebiyi — Data Portfolio

A static portfolio site built with the Massively HTML5 UP template. It highlights selected data science and business intelligence projects and links to their GitHub repositories.

## Publish with GitHub Pages

The portfolio is designed for the GitHub Pages address `https://Koladeadebiyi.github.io`. First create a **public** GitHub repository named `Koladeadebiyi.github.io` under the `Koladeadebiyi` account. Leave it empty when creating it; this project already contains the site files.

From PowerShell, open this project folder and run:

```powershell
git init -b main
git add .
git commit -m "Add data portfolio site"
git remote add origin https://github.com/Koladeadebiyi/Koladeadebiyi.github.io.git
git push -u origin main
```

If Git says a remote named `origin` already exists, check it with `git remote -v` before changing anything.

Then enable Pages on GitHub:

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. Wait for the Pages deployment to finish. The site will be available at `https://Koladeadebiyi.github.io`.

Future changes go live after you commit and push them to `main`. The linked project repositories also need to be public if you want visitors to open them.

## Customize

Edit `index.html` to update the introduction, project names and descriptions, or social links. Replace the sample project images in `images/` if you have project-specific screenshots; keep the existing asset paths or update the corresponding image references in the HTML.
