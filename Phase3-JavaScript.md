# Phase 3: Adding Interactivity with JavaScript

**Objective:** Implement JavaScript for form handling, data storage, and dynamic display of submitted content.

**Automated Actions for Copilot in VS Code:**
1. Open `script.js` and prompt Copilot: "Create JavaScript to handle form submissions, store data in localStorage, and display lists on all pages."
2. Replace the placeholder content with the following code:
   ```javascript
   document.addEventListener('DOMContentLoaded', function() {
       loadData();
       const ideaForm = document.getElementById('idea-form');
       if (ideaForm) {
           ideaForm.addEventListener('submit', function(e) {
               e.preventDefault();
               const name = document.getElementById('name').value;
               const idea = document.getElementById('idea').value;
               saveIdea({ name, idea });
               displayIdeas();
               ideaForm.reset();
           });
       }
       const prefForm = document.getElementById('pref-form');
       if (prefForm) {
           prefForm.addEventListener('submit', function(e) {
               e.preventDefault();
               const name = document.getElementById('name').value;
               const food = document.getElementById('food').value;
               const drink = document.getElementById('drink').value;
               savePref({ name, food, drink });
               displayPrefs();
               prefForm.reset();
           });
       }
       displayIdeas();
       displayPrefs();
       updateParticipantCount();
   });

   function saveIdea(idea) {
       const ideas = JSON.parse(localStorage.getItem('tripIdeas') || '[]');
       ideas.push(idea);
       localStorage.setItem('tripIdeas', JSON.stringify(ideas));
   }

   function savePref(pref) {
       const prefs = JSON.parse(localStorage.getItem('tripPrefs') || '[]');
       prefs.push(pref);
       localStorage.setItem('tripPrefs', JSON.stringify(prefs));
   }

   function displayIdeas() {
       const ideas = JSON.parse(localStorage.getItem('tripIdeas') || '[]');
       const list = document.getElementById('ideas-list') || document.getElementById('dashboard-ideas');
       if (list) {
           list.innerHTML = ideas.map(i => `<div class="item"><strong>${i.name}:</strong> ${i.idea}</div>`).join('');
       }
   }

   function displayPrefs() {
       const prefs = JSON.parse(localStorage.getItem('tripPrefs') || '[]');
       const list = document.getElementById('prefs-list') || document.getElementById('dashboard-prefs');
       if (list) {
           list.innerHTML = prefs.map(p => `<div class="item"><strong>${p.name}:</strong> Food: ${p.food}, Drink: ${p.drink}</div>`).join('');
       }
   }

   function updateParticipantCount() {
       const ideas = JSON.parse(localStorage.getItem('tripIdeas') || '[]');
       const prefs = JSON.parse(localStorage.getItem('tripPrefs') || '[]');
       const count = new Set([...ideas.map(i => i.name), ...prefs.map(p => p.name)]).size;
       const countEl = document.getElementById('participant-count');
       if (countEl) countEl.textContent = count;
   }

   function loadData() {
       // Data persists in localStorage
   }
   ```

**Next Steps:** Proceed to Phase 4 for testing and deployment.