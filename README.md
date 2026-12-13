# CashFlow V1

A simple local-first personal expense tracker prototype.

## Included
- Dashboard with monthly income, expenses and net balance
- Add and edit income/expense transactions
- Categories, accounts, date and notes
- Monthly category budgets
- JSON export and restore
- Weekly backup-due indicator
- PWA shell and service worker for offline app-shell caching

## Run locally
For the best PWA/offline behavior, serve this folder from a local static HTTP server or deploy it to an HTTPS static host. Opening `index.html` directly may work for basic testing, but service workers require HTTPS or localhost.

## Add to home screen
- iPad/iPhone: open the HTTPS site in Safari, tap Share, then Add to Home Screen.
- Android: open the HTTPS site in Chrome and use Install app / Add to Home screen.

## Backups
In Backup & settings, choose Export backup. Upload the downloaded `.json` file to your own Google Drive manually. To restore, download the backup from Drive and choose Restore backup in CashFlow.

Backups are unencrypted JSON. Anyone who can access the file can read the financial data. Protect your Google account and device.

## Important limitations of this first prototype
- Data is stored in the current browser profile's IndexedDB. Clearing browser/site data, using private browsing, or removing the browser/app data may erase it.
- No cloud database, analytics, advertising SDK, bank connection or automatic Google Drive integration.
- The weekly backup status is a reminder indicator, not a scheduled notification.
- This is an initial prototype. Test backup and restore with sample data before entering real financial records.
- The app shell is cached for offline use after the first successful visit. Data remains local to that browser profile.
