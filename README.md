# Data Collection Suite — Portfolio Demo

Static demo page for resume/portfolio use. Embeds an unlisted YouTube walkthrough of the Data Collection Suite.

## Before deploying

1. Open `index.html`.
2. Replace `YOUR_VIDEO_ID` with your YouTube video ID.
   - From `https://www.youtube.com/watch?v=abc123xyz`, use `abc123xyz`.
3. Optionally edit the title, description, and bullet points.

## Deploy to GitHub Pages

```bash
cd /Users/rajnishkumar/FRENZ_project_codes/recruitment_material/data-collection-suite-demo

git init
git add .
git commit -m "Add Data Collection Suite portfolio demo page"

# Create an empty repo on GitHub first, then:
git remote add origin https://github.com/rajnish734/data-collection-suite-demo.git
git branch -M main
git push -u origin main
```

Then on GitHub: **Settings → Pages → Deploy from branch → main → / (root)**.

Your live URL will be:

`https://rajnish734.github.io/data-collection-suite-demo/`

Put that link on your resume.
