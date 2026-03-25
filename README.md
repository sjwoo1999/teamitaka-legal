# TeamItaka Legal Pages

Static legal pages for App Store / Play Store submission.

## Files
- `index.html`
- `privacy.html`
- `terms.html`

## Deploy with GitHub Pages
1. Create a new GitHub repository, for example `teamitaka-legal`.
2. In Terminal:
   ```bash
   cd /Users/_woo_s.j/Desktop/woo/workspace/teamitaka-legal
   git add .
   git commit -m "init: legal pages"
   git branch -M main
   git remote add origin <YOUR_GITHUB_REPO_URL>
   git push -u origin main
   ```
3. In GitHub: `Settings -> Pages`
4. Set Source to `Deploy from a branch`
5. Choose branch `main` and folder `/ (root)`
6. Save and wait 2-5 minutes

## Expected URLs
- `https://<your-account>.github.io/<repo>/`
- `https://<your-account>.github.io/<repo>/privacy.html`
- `https://<your-account>.github.io/<repo>/terms.html`
