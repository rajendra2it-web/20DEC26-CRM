# Choudhariz Business Management Dashboard

Static, Vercel-deployable HTML dashboard.

## Deploy with Vercel

1. Extract this ZIP file.
2. Import the extracted project folder into Vercel, or run `vercel` from this folder using the Vercel CLI.
3. Select **Other** as the framework preset if Vercel asks.
4. Leave Build Command and Output Directory empty/default; the site is served from the project root.
5. Deploy.

The entry point is `index.html`. No build step or server-side runtime is required.

## Notes

- Dashboard records are stored in the browser's LocalStorage. They are device/browser-specific and are not shared between users.
- Chart.js is loaded from jsDelivr CDN, so charts require an internet connection.
- Use Settings → Download JSON to back up dashboard data.
