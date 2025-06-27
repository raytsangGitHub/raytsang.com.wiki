## Supabase Hosting Overview for the School Registration RESTful API

Supabase.com is a cloud-based hosting platform. The backend (PostgreSQL) for the School Registration RESTful API is hosted on Supabase, using a schema named school.

## Account Setup
Before proceeding with hosting, you must create a user account on Supabase.

Upon account creation, a default Postgres database is automatically provisioned. You cannot create additional databases unless you upgrade to a paid subscription. However, you can create multiple projects, each with its own Postgres database and schema(s), as needed for different applications.

## Supabase Project Structure
Each Supabase account follows this hierarchy:

-- Project
  --- Database (Postgres – default and only option on free tier)
      -- Schema (e.g., school)
         -- Tables

## Connecting to Supabase via pgAdmin v4
To connect to your Supabase database using pgAdmin v4, follow these steps:

1. Open pgAdmin and right-click on Servers, then select Register > Server.
2. In the General tab, enter a descriptive name for the server (e.g., Supabase - School API).
3. Switch to the Connection tab and fill in the details:
     1. Host name/address: aws-0-us-east-1.pooler.supabase.com

     2. Port: 5432

     3. Maintenance database: postgres (usually pre-filled and grayed out)

     4. Username: postgres.wptkqzntfvigjntwbpyk

**Note:** The full connection string and credentials can be found in the "Connect" section of your Supabase project dashboard. Make sure to choose the appropriate connection string based on your network (IPv4 or IPv6).