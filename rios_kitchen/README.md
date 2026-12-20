# Rio's Kitchen

A responsive restaurant ordering website built with Python Flask. It uses SQLite for local development and hosted PostgreSQL for Vercel deployment.

## Run locally
1. Install Python 3.10+.
2. Open a terminal in this folder.
3. (Recommended) create and activate a virtual environment.
4. Install dependencies: `pip install -r requirements.txt`
5. Start the site: `python app.py`
6. Open http://127.0.0.1:5000

When `DATABASE_URL` is not set locally, the app creates `rios_kitchen.db` automatically.

## Deploy on Vercel
SQLite is not suitable for persistent data on Vercel. Create a PostgreSQL database (for example, a Supabase project), then:

1. In Supabase, open **Project Settings → Database** and copy the PostgreSQL connection string. Use the connection string recommended for server-side applications; keep its password private.
2. In Vercel, open **Project → Settings → Environment Variables**.
3. Add `DATABASE_URL` with the PostgreSQL connection string. Add it for Production (and Preview/Development if you use those environments).
4. Add `SECRET_KEY` with a long, random secret value.
5. Redeploy the project so the new environment variables take effect.

The app creates the required `users` and `orders` tables on its first request after deployment.

## Demo accounts
- **Admin:** `admin@rioskitchen.com` / `RioAdmin@123`
- **Customer:** `customer@example.com` / `Customer@123`

Change the demo admin password before making the site public. Do not share your database connection string or `SECRET_KEY`.

## Features
- Restaurant landing page and menu with food photography
- Customer registration and login
- Session-based shopping cart and checkout
- Customer order history
- Admin dashboard, order list, status updates and basic revenue/customer totals
- Password hashing and role-based page access

Images are loaded from Unsplash URLs and need an internet connection. This starter project does not implement online payment processing.
