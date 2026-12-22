# JC Valeting Manager

A mobile-friendly business manager for JC Valeting, hosted as a static web app with GitHub Pages.

## Features
- Dashboard: monthly revenue, expenses, profit, job count, average job value and hourly earnings
- Job records with service, price, notes and time tracking
- Date-ordered booking view
- Income and expense tracking
- Customer register
- Basic product and equipment register
- JSON backup and restore
- Dark responsive layout and installable web-app manifest

## Deploy
In GitHub, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/(root)`, then save. GitHub Pages serves the app from `index.html`.

## Data storage and privacy
Customer and financial records are stored in browser local storage on the device where the app is used. They are not uploaded to this repository or synchronised between devices. Export a JSON backup regularly. The repository is public, so never add customer records to its files.
