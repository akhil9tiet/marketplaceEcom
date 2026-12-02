# Marketplace

A scrollytelling gallery for marketplace listings, with an admin portal.
Live at https://akhil9tiet.github.io/marketplaceEcom/

## Features

- **Public Gallery**: A vertical scroll experience with reveal animations and a sticky details overlay.
- **Admin Portal**: A hidden dashboard route to manage listings.
- **Responsive Design**: Optimized for mobile and desktop.
- **Backend**: Listings are stored in Supabase; images are served from Cloudinary.

## Getting Started

1.  **Install Dependencies**:
    ```bash
    npm install
    ```

2.  **Configure Environment**:
    Copy `.env.example` to `.env` and fill in your Supabase project URL and
    anon key. Never commit `.env` (it is gitignored). The anon key is public
    client config — row-level security protects the data — but the
    `service_role` key must never appear in this repo.

3.  **Run Development Server**:
    ```bash
    npm run dev
    ```

4.  **Build for Production**:
    ```bash
    npm run build
    ```

## Deployment

Pushing to `main` triggers `.github/workflows/deploy.yml`, which builds the
site and publishes `dist/` to the `gh-pages` branch. The build reads
`VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` from the repository's
Actions variables (Settings → Secrets and variables → Actions → Variables);
without them the app throws on load.

## Project Structure

-   `src/components`: Reusable UI components.
    -   `ScrollGallery`: Components for the public gallery.
    -   `Admin`: Components for the admin dashboard.
    -   `Shared`: Common UI elements (Button, Input, etc.).
-   `src/hooks`: Custom hooks (`useActiveSection`, `useSupabaseStore`).
-   `src/pages`: Page components (`Home`, `Admin`).
-   `src/lib`: Supabase client setup.
-   `src/data`: Default listings data.
