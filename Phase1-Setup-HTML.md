# Phase 1: Project Setup and HTML Creation

**Objective:** Set up the project structure and create all HTML files for the trip planning website.

**Automated Actions for Copilot in VS Code:**
1. Create the following files and folders in the `trip-planner-site` directory:
   - `index.html` (Homepage)
   - `ideas.html` (Ideas submission page)
   - `preferences.html` (Preferences registration page)
   - `dashboard.html` (Organizer view)
   - `styles.css` (Shared styles - placeholder for now)
   - `script.js` (JavaScript - placeholder for now)
   - `assets/` folder (for images later)
   - `README.md` (Deployment instructions later)

2. Generate HTML Files:
   - For each HTML file, start with a comment like `// Create index.html for the trip homepage` and let Copilot generate the code. Include navigation, forms, and placeholders.

   - **index.html (Homepage):**
     ```html
     <!DOCTYPE html>
     <html lang="en">
     <head>
         <meta charset="UTF-8">
         <meta name="viewport" content="width=device-width, initial-scale=1.0">
         <title>Trip Planner</title>
         <link rel="stylesheet" href="styles.css">
     </head>
     <body>
         <header>
             <h1>Welcome to Our Trip!</h1>
             <nav>
                 <a href="index.html">Home</a>
                 <a href="ideas.html">Share Ideas</a>
                 <a href="preferences.html">Preferences</a>
                 <a href="dashboard.html">Organizer Dashboard</a>
             </nav>
         </header>
         <main>
             <section id="overview">
                 <h2>Trip Details</h2>
                 <p>Destination: [Trip Location]</p>
                 <p>Dates: [Start - End]</p>
                 <p>Participants: <span id="participant-count">0</span></p>
             </section>
         </main>
         <script src="script.js"></script>
     </body>
     </html>
     ```

   - **ideas.html (Ideas Page):**
     ```html
     <!DOCTYPE html>
     <html lang="en">
     <head>
         <meta charset="UTF-8">
         <meta name="viewport" content="width=device-width, initial-scale=1.0">
         <title>Share Ideas</title>
         <link rel="stylesheet" href="styles.css">
     </head>
     <body>
         <header>
             <h1>Share Your Trip Ideas</h1>
             <nav>
                 <a href="index.html">Home</a>
                 <a href="ideas.html">Share Ideas</a>
                 <a href="preferences.html">Preferences</a>
                 <a href="dashboard.html">Organizer Dashboard</a>
             </nav>
         </header>
         <main>
             <form id="idea-form">
                 <label for="name">Your Name:</label>
                 <input type="text" id="name" required>
                 <label for="idea">Idea (e.g., activity or destination):</label>
                 <textarea id="idea" required></textarea>
                 <button type="submit">Submit Idea</button>
             </form>
             <div id="ideas-list"></div>
         </main>
         <script src="script.js"></script>
     </body>
     </html>
     ```

   - **preferences.html (Preferences Page):**
     ```html
     <!DOCTYPE html>
     <html lang="en">
     <head>
         <meta charset="UTF-8">
         <meta name="viewport" content="width=device-width, initial-scale=1.0">
         <title>Food & Drink Preferences</title>
         <link rel="stylesheet" href="styles.css">
     </head>
     <body>
         <header>
             <h1>Register Preferences</h1>
             <nav>
                 <a href="index.html">Home</a>
                 <a href="ideas.html">Share Ideas</a>
                 <a href="preferences.html">Preferences</a>
                 <a href="dashboard.html">Organizer Dashboard</a>
             </nav>
         </header>
         <main>
             <form id="pref-form">
                 <label for="name">Your Name:</label>
                 <input type="text" id="name" required>
                 <label for="food">Food Preferences:</label>
                 <input type="text" id="food" placeholder="e.g., Vegetarian, Allergies">
                 <label for="drink">Drink Preferences:</label>
                 <input type="text" id="drink" placeholder="e.g., Non-alcoholic, Coffee">
                 <button type="submit">Submit Preferences</button>
             </form>
             <div id="prefs-list"></div>
         </main>
         <script src="script.js"></script>
     </body>
     </html>
     ```

   - **dashboard.html (Organizer Dashboard):**
     ```html
     <!DOCTYPE html>
     <html lang="en">
     <head>
         <meta charset="UTF-8">
         <meta name="viewport" content="width=device-width, initial-scale=1.0">
         <title>Organizer Dashboard</title>
         <link rel="stylesheet" href="styles.css">
     </head>
     <body>
         <header>
             <h1>Organizer View</h1>
             <nav>
                 <a href="index.html">Home</a>
                 <a href="ideas.html">Share Ideas</a>
                 <a href="preferences.html">Preferences</a>
                 <a href="dashboard.html">Organizer Dashboard</a>
             </nav>
         </header>
         <main>
             <h2>Submitted Ideas</h2>
             <div id="dashboard-ideas"></div>
             <h2>Food & Drink Preferences</h2>
             <div id="dashboard-prefs"></div>
         </main>
         <script src="script.js"></script>
     </body>
     </html>
     ```

**Next Steps:** Proceed to Phase 2 for styling.