Update Heroku Production database

0. Login to Heroku project and BACKUP THE DATABASE
1. Connect to the Dev database: - ssh name@45.76.233.87 -L yourport:localhost:5432
2. Export Dev database: pg_dump -Fc --no-acl --no-owner -h localhost -U postgres -p yourport fooddev > fooddev.sql
3. Create a local BLANK database (I called mine rl_local_fooddev)
4. Run pg_restore against your local database: pg_restore foodev.sql -d rl_local_fooddev
5. Wipe out the Prod database: heroku pg:reset --app *appname*(this is scary, but you backed up Prod, so don't worry)
6. Do a pg:push to Heroku database: heroku pg:push rl_local_fooddev DATABASE_URL --app foodformymood