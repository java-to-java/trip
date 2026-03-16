# Phase 2: Styling with CSS

**Objective:** Add responsive CSS styling to make the website visually appealing and functional on all devices.

**Automated Actions for Copilot in VS Code:**
1. Open `styles.css` and prompt Copilot: "Create responsive CSS for a trip-themed website with navigation, forms, and lists."
2. Replace the placeholder content with the following code:
   ```css
   body { font-family: Arial, sans-serif; margin: 0; padding: 0; background-color: #f0f8ff; color: #333; }
   header { background-color: #4CAF50; color: white; padding: 1rem; text-align: center; }
   nav { margin-top: 1rem; }
   nav a { margin: 0 1rem; color: white; text-decoration: none; }
   main { padding: 2rem; max-width: 800px; margin: auto; }
   form { display: flex; flex-direction: column; gap: 1rem; }
   input, textarea { padding: 0.5rem; }
   button { padding: 0.5rem; background-color: #4CAF50; color: white; border: none; cursor: pointer; }
   #ideas-list, #prefs-list, #dashboard-ideas, #dashboard-prefs { margin-top: 2rem; }
   .item { border: 1px solid #ddd; padding: 1rem; margin: 0.5rem 0; background-color: white; }
   @media (max-width: 600px) { nav a { display: block; margin: 0.5rem 0; } }
   ```

**Next Steps:** Proceed to Phase 3 for JavaScript interactivity.