supabase.com is a cloud-based hosting platform. The school registration Restful API app's backend is hosted here; and the schema is school. 
Before we can move forward with the hosting, we need to create a user account. 

after the account is created.  a database named Postgres is created. From here we will have to create new project as needed for different applications.

The structure of the account in Supabase.com 

-project
  -- database (Postgres is default DB, we can't create new one unless pay subscriptions)
    -- Schema (school)
       -- table

How to connect to Supabase.com via pgaddmin v4.
1. Right click Server in pgadmin, click register
2. In the general tab enter the descriptive name of the server
3. In the connection tab, enter Host name/address: aws-0-us-east-1.pooler.supabase.com
4. Port: 5432
5. Maintenance database: postgres (normally default and grayed out)
6. Username:  postgres.wptkqzntfvigjntwbpyk

Note: A list of Connection string info can be found in the 'Connect' page.  Be aware when what network you have, IPv4 or IPv6. Use the connection string accordingly. 
