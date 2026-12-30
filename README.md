# Calgary Newcomer Services Kiosk

A kiosk-style web app that helps newcomers to Calgary find essential services and information.

## Tech Stack

- React 18 (Create React App), React Router
- React-Bootstrap, Bootstrap, Material UI

## Features

- Language selection screen (English, and a French home page)
- Newcomer to-do checklist
- Information pages for banking, transportation, emergency services, government services, internet and phone providers, shopping and community resources
- Map screen with categories such as hotels, attractions, grocery and libraries
- QR codes for taking links away on a phone
- "End Session" prompt that returns to the language screen after a countdown

## Current Limitations

- The 中文, ਪੰਜਾਬੀ, Tagalog and Español buttons are not implemented yet.
- Only the home page is available in French; the pages it links to are in English.

## Project Structure

```text
src/
├── App.js        # routes
├── pages/        # one component per screen
├── components/   # header, navigation, back and end-session controls
├── images/       # icons, maps and QR codes
└── style/        # stylesheets
public/_redirects # single-page app redirect rule
```

## Getting Started

Requires Node.js and npm.

```bash
npm install
npm start
```

The app runs at http://localhost:3000. Use `npm run build` for a production build.
