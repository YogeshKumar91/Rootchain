# RootChain

RootChain is an agriculture-focused web project that helps farmers connect with buyers and find practical farming information. It includes a multi-page website, buyer and seller account flows, crop-upload and trading pages, and an Express API for account, contact, crop, and admin operations.

## Website components

- **Home:** Introduces RootChain and links to the site's farming, learning, trading, and support areas.
- **Buyer and seller accounts:** Separate pages let buyers and sellers register or sign in.
- **Crop uploads and trading:** Sellers can submit crop details and an image; the trading area supports browsing crop listings.
- **Farming guides and learning:** Topic pages and learning material cover different farming methods and practices.
- **Resource library:** Collects additional agriculture-related learning resources.
- **FAQs, communication, and contact:** Provides help information and ways for visitors to contact the team.
- **Admin dashboard:** Includes pages and API endpoints for reviewing user, crop, contact, and dashboard data.

## Architecture

The website is a collection of static HTML pages styled with CSS and enhanced with browser JavaScript. A separate Express API handles account operations, contact submissions, crop uploads, and admin data. MySQL stores the application records, and uploaded crop images are served from the backend.

## Technology

- HTML, CSS, and browser JavaScript for the frontend
- Node.js and Express for the API
- MySQL for application data
- Multer for crop image uploads
- bcrypt for password hashing

## Project layout

```text
.
├── index.html              # Main landing page
├── style.css               # Shared site styles
├── script.js               # Shared browser interactions
├── Admin/                  # Admin dashboard pages and scripts
├── Backend/                # Express API and uploaded crop images
├── Farming/                # Individual farming topic pages
├── Buyer_login/            # Buyer login and registration
├── Seller_login/           # Seller login and registration
├── Learn/                  # Learning page
├── Trade/                  # Crop trading page
├── Upload/                 # Crop upload page
├── FAQS/                   # FAQ page
├── Conditions/             # Terms, privacy, and review carousel assets
├── Resouce_Library.html    # Resource library page
├── Contact.html            # Contact page
└── users.sql               # Partial SQL dump for the users table
```

## Run locally

### 1. Start the website

The frontend is static HTML and does not have a root-level start script. From the project root, run:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

### 2. Start the API

In another terminal:

```bash
cd Backend
npm install
node Server.js
```

The API listens on port `3000`. The frontend currently sends API requests to `http://localhost:3000`, so keep the API on that port when running the site locally.

### 3. Configure MySQL

The API expects a MySQL database named `rootchain` on `localhost:4306`. Its connection settings are currently defined directly in `Backend/Server.js`; update them to match your local MySQL setup before starting the API. Do not publish database passwords or other credentials.

`users.sql` only defines the `users` table. The API also queries `contacts`, `crop_uploads`, and `admins`, so a complete local database needs those tables too. This repository does not currently include a complete schema or setup script for them.

## Notes

- `Backend/cropuploads/` stores images uploaded through the API.
- The project does not currently define an automated test suite.
- Before making the repository public, review `users.sql` and remove any personal or sample account data that should not be published.
- This project is a development/demo application. Review authentication, access control, database configuration, and upload handling before deploying it publicly.
