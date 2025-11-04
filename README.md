# React Login & Signup Example

This is a minimal React app scaffold (Vite) that includes a `Login` and `Signup` component. Both components import a small helper from `src/node.jsx` (`submitAuth`) to simulate server calls.

Files added:
- `package.json` - scripts + deps (install before running)
- `index.html` - Vite entry
- `src/main.jsx` - app entry
- `src/App.jsx` - toggles between login and signup
- `src/Login.jsx` - login form (imports `submitAuth` from `node.jsx`)
- `src/Signup.jsx` - signup form (imports `submitAuth`)
- `src/node.jsx` - small client-side stub (export `submitAuth`)
- `src/styles.css` - minimal styling

Run locally (Windows PowerShell):

```powershell
npm install
npm run dev
```

Open the printed local URL (usually http://localhost:5173) and you should see the auth UI.

Notes:
- The `node.jsx` file is a client-side stub that simulates server responses. Replace it with real API calls as needed.
- This scaffold uses Vite; if you prefer Create React App or another bundler, adapt accordingly.
