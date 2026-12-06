# AgriCare AI – React + Express CSP Prototype

I inspected the supplied ZIP. It contained a Flask/Python app (`app.py`, Jinja templates and Flask requirements), whereas your requested stack is HTML, CSS, JavaScript, React, Node.js and Express. This upgraded starter keeps the requested JavaScript stack and replaces the Flask implementation.

## Features
- Login/register demo page (browser-local display name only; not secure authentication)
- React dashboard
- Crop image upload to Express server
- Stored disease reference information returned for selected crop
- Search and crop filter for disease information
- General preventive tips
- Browser text-to-speech in Telugu, Hindi and English (device voice availability varies)
- Preloaded JSON reference entries for 10 crops and 30 disease names

## Important limitations
The upload flow stores the image and displays the selected crop's existing reference entries. It does **not** analyse the image or predict a disease. The 30 entries are educational starter records, not a verified official ranking or a trained dataset. Symptom descriptions are intentionally general; verify crop-specific disease details with an agricultural expert. Voice support reads text aloud; it does not yet recognise spoken questions.

## Run in VS Code (Node.js 18+)
Terminal 1:
```bash
cd server
npm install
npm start
```
Terminal 2:
```bash
cd client
npm install
npm run dev
```
Open http://localhost:5173. API runs at http://localhost:5000.

Java is not needed in this React/Express version; adding Java would mean maintaining a separate backend and is unnecessary for this prototype.
