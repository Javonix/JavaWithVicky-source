# JavaWithVicky

**Learn. Practise. Crack Your Interview.**

A static, responsive senior Java interview preparation portal.

## Files

- `index.html` — page structure and navigation
- `styles.css` — visual styling, responsive layout and animations
- `questions.js` — interview question bank, Java coding tasks and 90-day roadmap
- `app.js` — routing, mock interviews, local progress and interactive components
- `.nojekyll` — ensures GitHub Pages serves the static files without Jekyll processing

## Run locally on Windows

Extract the ZIP into a folder, such as `D:\JavaWithVicky`. You can open index.html directly to preview the interface. For consistent browser storage and clipboard support, run a local HTTP server instead.

With Python installed, open CMD in the extracted folder:

```bat
cd /d D:\JavaWithVicky
py -m http.server 8000
```

Then visit http://localhost:8000. Stop the server with Ctrl+C.

## Deploy on GitHub Pages

1. Create a new empty public GitHub repository called JavaWithVicky. If you use GitHub Free, a public repository is required for GitHub Pages; the deployed site and source will be public. Review the files, including the personalized name, before publication.
2. Open the extracted folder in CMD and run:

```bat
git init
git add .
git commit -m "Initial JavaWithVicky website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/JavaWithVicky.git
git push -u origin main
```

3. On GitHub, open the repository, then Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch, branch main, folder /(root), then Save.
5. After deployment completes, open the URL shown in Settings > Pages. It will normally be https://YOUR_USERNAME.github.io/JavaWithVicky/.

Official guide: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Important limitations

This is the source of the hosted website, not a Spring Boot or React application. It uses HTML, CSS and plain JavaScript; no dependency install or database is required.

Progress, study preferences, drafts and saved questions are stored locally in the browser. Progress on the original ChatGPT site does not automatically move to another domain. Mock results use simple keyword matching rather than live AI grading; coaching prompts can be copied into ChatGPT. The Java editor does not compile or run code; use an IDE to run the sample tests.

The exported source has no API key or server-side access controls. Before making it public, review the default profile name in app.js and index.html. The source and question bank will be visible to visitors after public deployment.

## Update

After editing a file, commit and push it to the configured Pages branch:

```bat
git add .
git commit -m "Update website"
git push
```
