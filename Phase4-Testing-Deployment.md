# Phase 4: Testing and Deployment

**Objective:** Test the website locally and deploy it to GitHub Pages for free hosting.

**Automated Actions for Copilot in VS Code:**
1. **Add Assets and Test Locally:**
   - Add trip-themed images to `assets/` (e.g., download free images from Unsplash).
   - In VS Code, open `index.html` in a browser (use Live Server extension) to test forms and data persistence. Verify that submissions appear on the dashboard and participant count updates.

2. **Deploy to GitHub Pages:**
   - Prompt Copilot: "Generate commands to initialize Git, create GitHub repo, and enable Pages."
   - In terminal (via VS Code): `git init; git add .; git commit -m "Initial trip site"; git branch -M main`
   - Create a new public repository on GitHub (e.g., `trip-planner-site`).
   - `git remote add origin https://github.com/yourusername/trip-planner-site.git; git push -u origin main`
   - In GitHub repo settings: Go to Pages, set source to "Deploy from a branch", select main branch, and save. The site will be live at `https://yourusername.github.io/trip-planner-site` (deployment takes 1-5 minutes).

3. **Update README.md:**
   - Add deployment instructions and a link to the live site.

**Expected Outcome:** A functional trip website where participants submit ideas/preferences, and the organizer views them. Hosting is free forever. Share the URL for collaboration!

If issues arise, debug by checking console logs in the browser.