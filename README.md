# FrameFolio — Photography Portfolio Platform

FrameFolio is a beginner-friendly front-end project made with HTML, CSS and JavaScript. It helps photographers display photographs and lets visitors explore creative work.

## Access types
- **Guest browsing:** Visitors can open the website and explore public galleries and photographer profiles without signing in. Guest is not a separate login option.
- **User / Participant:** Creates an account or signs in using first name, surname and password. Users can edit their profile, upload photographs, create albums and view enquiries.
- **Admin:** Uses a separate demo login. After signing in, the admin returns to the same main website and gets an **Admin Panel** button in the navigation. The panel can view registered users, uploaded photographs, albums and enquiries, and remove records. Closing the panel does not sign out; use the Sign out option to end the admin session.

## Leaderboard
The **Leaderboard** section (menu link “Leaderboard”) ranks the top 5 photographs and the top 5 photographers by saves. Saving a photograph with the heart moves it up the board instantly. The sample photographs start with demo scores; photographs uploaded by users start at zero. Scores are stored in the current browser.

## AI Assistant
The FrameFolio Assistant opens only when its floating button is selected. It provides task-focused help for account creation, login, admin controls, drag-and-drop photo uploads, albums, search and filters, saved photographs, enquiries, profile editing and browser storage. It also offers shortcuts to relevant sections when appropriate. It uses simple JavaScript question matching and prepared responses; it is not connected to a live AI model or external API.

## Drag-and-drop photo upload
Signed-in users can drag one or more image files into the upload area or select them using Browse images. JPG, PNG, WEBP and other browser-supported image formats are accepted up to 8 MB per image. Files are stored locally in the current browser using IndexedDB.

## Run locally
1. Extract the ZIP file.
2. Open the `FrameFolio` folder in VS Code.
3. Start the project with the Live Server extension.
4. Open the local address shown by Live Server.

## Demo admin login
- Username: `admin`
- Password: `admin123`

These are sample credentials for a local college demonstration only. They are visible in the front-end JavaScript and are not secure.

## Important project limitations
This is a front-end college prototype. User accounts, passwords, albums, photographs and enquiries are stored in the current browser using localStorage and IndexedDB. They are not shared between different computers or browsers. The demo password is stored in the browser and must not be a real/reused password. Admin access is also demonstrated in front-end JavaScript. A real website needs a backend, a database, server-side password protection and role-based access checks.

The assistant gives predefined answers and navigation shortcuts; it does not connect to ChatGPT or another AI model. This keeps the project easy to understand and explain using basic JavaScript.

## Main files
- `index.html` — page structure and dialogs
- `style.css` — layout, colours and responsive design
- `script.js` — gallery, account types, user features, admin controls, image uploads and help assistant
