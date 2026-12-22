# Online Lost and Found System

A full-stack web app for reporting and recovering lost items. You report a lost or found item with a photo and a map pin, browse and search what others have posted, and the app suggests possible matches between lost and found reports.

College project by **Samar Vijay Singh**, **Anup Shahi** and **Nishant Kumar**.

Original repository, where the work started: https://github.com/AnupShahi07/Online-lost-found-system-website.

## What it does

- Sign up and sign in with email/password or Google (Firebase Authentication)
- Report a lost item or a found item with photo upload, category, date, contact details and map location
- Browse and search listings
- Matching screen that suggests possible lost-found pairs
- Leaflet map with OpenStreetMap Nominatim search and reverse geocoding
- Profile panel to view and delete your own reports
- Contact and feedback forms that write to Firestore

## Stack

Flask (Python) for the API, MySQL for items, Firebase for authentication and the contact forms, plain HTML/CSS/JavaScript for the front end, Leaflet for maps.

## Running it locally

1. **Database.** Import the schema, then create the database it expects:
   ```
   mysql -u root -p < "project user data.sql"
   ```
2. **Backend.**
   ```
   cd project
   python -m venv .venv
   source .venv/bin/activate      # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   cp .env.example .env           # then fill in your MySQL details
   python main.py
   ```
   It serves on http://127.0.0.1:5000.
3. **Front end.** Open the HTML pages with Live Server on port 5500. CORS in `main.py` only allows `http://127.0.0.1:5500`, so a different port will fail.
4. **Firebase.** Put your own `apiKey` into `firestored.js`. The original key was removed before this was published, so sign-in and the contact forms will not work until you add one.

## Notes

- There is no live demo. The Firebase project belongs to the original author and its key is not published.
- Screenshots of every screen are in `project/images`.
