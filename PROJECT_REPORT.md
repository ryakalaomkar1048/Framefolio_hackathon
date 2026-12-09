# FrameFolio — Photographer Portfolio Platform

## 1. Project overview
FrameFolio is a portfolio platform concept for photographers. It provides a place to showcase photographs, organise creative work, establish a photographer profile and receive client project enquiries.

## 2. Main features
| Feature | Implementation |
|---|---|
| User / Participant account | Browser-based registration and sign-in using first name, surname and password |
| Photographer workspace | Edit display name, location, speciality, headline and biography |
| Photo publishing | Drag and drop or browse one or more images with title, category and tags |
| Image persistence | IndexedDB stores uploaded image blobs in the current browser |
| Discovery gallery | Search by title, photographer, category and tags |
| Category navigation | Filter by photography category |
| Visual discovery | Filter collection by warm, cool, earthy and monochrome tones |
| Saved photographs | Save and unsave favourite photographs |
| Albums | Create and delete named collections |
| Client enquiries | Submit project type, email and brief to a photographer |
| Enquiry inbox | Photographer can review enquiries associated with their account |
| Admin controls | Admin returns to the main website and opens a separate panel to manage users, photographs, albums and enquiries |
| Help assistant | JavaScript-based guided assistant answers feature questions and provides shortcuts to relevant sections |
| Responsive design | Layout adapts to desktop, tablet and mobile screens |

## 3. Technical structure
- `index.html`: semantic page structure, gallery, account forms and workspace dialogs
- `style.css`: editorial visual system and responsive layouts
- `script.js`: account flow, browser persistence, gallery rendering, image uploads, albums and enquiries
- `package.json`: project scripts

## 4. Innovation
The platform combines portfolio presentation with practical creator workflows. Visual discovery filters help visitors browse by photographic mood, saved photographs support personal curation, and the enquiry inbox connects portfolio discovery to a potential client conversation. IndexedDB is used for image blobs rather than placing image data in localStorage.

## 5. Testing
Run `npm run check` to validate JavaScript syntax. The main browser workflows should also be manually tested: account creation, sign-in, profile editing, photo upload, search/filtering, album management, saved photographs and client enquiries.

## 6. Security and deployment limitations
This deliverable is a frontend demonstration. User records, profile information, albums, saved items and enquiries remain in the current browser; they are not shared between visitors or devices. Password hashing in browser code does not make this a secure authentication system. Uploaded images remain in the current browser's IndexedDB.

A production release requires server-side authentication and authorization, a database, secure session management, cloud image storage, server-side validation and a notification service for new enquiries.


## Access types and assistant update
The website provides public guest browsing without a separate Guest login option, plus User / Participant and Admin login types. Users register and sign in using their first name, surname and password. After Admin sign-in, the admin returns to the main website and can open the Admin Panel from the navigation; closing the panel does not end the session. Admin can view and manage registered users, uploaded photographs, albums and enquiries. Users can drag and drop one or more image files into the upload area. The FrameFolio Assistant answers task-focused questions and provides shortcuts to relevant sections using prepared JavaScript responses; it does not connect to an external AI model.

**Demonstration limitation:** this project stores data in the browser only. The sample admin credentials are `admin` and `admin123`; this is not secure authentication and is included only for a local college demonstration.
