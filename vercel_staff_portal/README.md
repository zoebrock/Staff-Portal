# Vercel-ready Staff Portal Frontend

This package is a static frontend for your staff portal.

## Files
- `index.html` — app shell
- `style.css` — mobile-first styling
- `app.js` — frontend rendering + backend hooks
- `vercel.json` — Vercel routing for a simple SPA

## Before connecting your backend
The app currently runs with `USE_MOCK_DATA: true` in `app.js`.

That means it will render immediately in Vercel even before your Apps Script backend is wired up.

## To connect Apps Script later
In `app.js`, change:

```js
USE_MOCK_DATA: true
```

to:

```js
USE_MOCK_DATA: false
```

Then replace:

```js
APPS_SCRIPT_BASE_URL: "PASTE_YOUR_APPS_SCRIPT_BACKEND_URL_HERE"
```

with your deployed Apps Script backend URL.

## Expected backend pattern
The frontend expects your Apps Script backend to respond to:
- `GET ?action=home`
- `GET ?action=roster`
- `GET ?action=leave`
- `GET ?action=ot`
- `GET ?action=hours`
- `GET ?action=profile`

And accept JSON `POST` requests for:
- `submitLeaveRequest`
- `submitOTRequest`

## Deploying to Vercel
1. Go to Vercel.
2. Create a new project.
3. Upload this folder or import it from GitHub.
4. Deploy.
5. Open the deployment URL on your phone.

## Important
This package is frontend-only.
If your original Apps Script portal uses `google.script.run`, `.gs` functions, or `SpreadsheetApp`, those backend pieces must stay in Apps Script or be rebuilt elsewhere.
