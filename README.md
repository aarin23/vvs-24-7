# Multi-Tenant VVS Dashboard System

This project has been transformed into a scalable, multi-tenant SaaS application. It supports:
- **Unified Login**: Single entry point `app.yourdomain.com` for both Admins and Clients.
- **Admin Dashboard**: Create and manage client instances instantly.
- **Instant Deployment**: No server restarts or separate builds required.
- **Role-Based Access**: Secure data isolation using Supabase RLS.

## 🚀 Setup Instructions

### 1. Database Setup
You need to create the required tables in your Supabase project.
1.  Go to your Supabase Dashboard -> **SQL Editor**.
2.  Open the file `supabase/migrations/00_schema.sql` from this repository.
3.  Copy the content and run the query.
    - This creates `clients` and `profiles` tables.
    - This enables Row Level Security (RLS).

### 2. Deploy Edge Function
To enable the "Create Client" button, you must deploy the new server-side function.
1.  Make sure you have Supabase CLI installed.
2.  Run:
    ```bash
    supabase functions deploy create-client --no-verify-jwt
    ```
    *(Note: `--no-verify-jwt` is used if you handle Auth verification manually inside the function, which we do to check for Admin role).*

### 3. Create your Admin Account
Since the "Sign Up" page is locked down or non-existent for public users, you must bootstrap the first Admin.
1.  Go to Supabase Dashboard -> **Authentication** -> **Users**.
2.  Create a new user (e.g., `admin@vvs.com`).
3.  Go to **Table Editor** -> `profiles`.
4.  Find the row for that user and change `role` to `admin`.

## 🏗 Architecture

### Hosting
- **Single Page Application (SPA)**: The app is one single bundle.
- **Hosts**: Vercel, Netlify, or Amplify.
- **Routing**: `src/components/auth` handles protecting routes based on the user's role.

### Components
- **`src/pages/Login.tsx`**: Standard login using Supabase Auth.
- **`src/pages/Admin/Dashboard.tsx`**: The control center. Fetches all clients.
- **`src/pages/Client/DashboardWrapper.tsx`**: Loads the specific client's configuration (n8n URLs) before rendering the dashboard.
- **`src/context/ClientContext.tsx`**: The "Brain" that fetches the correct config for the logged-in user.

### Adding New Fields
To add more client-specific configuration (e.g., ElevenLabs Agent ID):
1.  **Database**: Add column to `clients` table.
2.  **Code**: Update `ClientContext.tsx` interface.
3.  **Form**: Update `CreateClientForm.tsx` to accept the input.
4.  **Hook**: Update `useDashboardData.ts` to use the new value.

## 🤝 Usage

1.  **Log in** as Admin.
2.  Click **"Create New Client"**.
3.  Enter the Business Name, Email, Password, and their specific **n8n Webhook URLs**.
4.  The system creates the user and links them to the config.
5.  Send the credentials to the client.
6.  Client logs in and sees *only* their data.
