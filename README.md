# Notely

A simple, calm note-taking app in a single HTML file, built from a Figma mockup.

## Features

- Create notes with titles, tags and folders
- Formatting: bold, italic, underline, H1/H2 headings, bullet lists and tickable checklists
- Search across titles, text and tags
- Favorites, Recent (last 7 days) and Trash with Undo / Restore / Delete forever
- Add your own folders
- Autosaves as you type
- Responsive: three columns on desktop, a folder strip on tablets, one pane at a time on phones
- Light and dark themes

## Running it

Open `index.html` in a browser. No build step and no dependencies.

When it's opened on its own, notes are saved in that browser's `localStorage`. When it's hosted as a Claude artifact, it uses the artifact database instead, so each signed-in viewer's notes sync to their account and stay private to them.
