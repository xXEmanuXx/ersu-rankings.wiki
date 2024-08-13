# Environment Setup
To use the codebase environment you must use **Docker**

* Create an external volume named 'db-data' using `docker volume create db-data` 
* Create a 'secret' directory in the root of the project and create the respective secret files
> 1. `db_root_password.txt`: it contains the root password for the db service
> 2. `db_user.txt`: contains the user used by the db-loader service to load initial data into the database
> 3. `db_password.txt`: contains the password for the user used by the db-loader service
* Add .pdf and .xlsx files inside the `data` directory and use them to generate the new `first_years.txt` and `subsequent_years.txt` files
  when new data is ready. These files will then be placed inside the `data/initial` directory
* (Optional) Modify the `01-user.sql` located inside the `data/initial/db` directory to change user password 
* Execute the `start.bat` or `start.sh` file to start the containers. It will automatically add the `data/initial` folder into the db-data volume
* Use `docker compose stop` to stop the containers and `docker compose down -v` to remove the containers and their associated anonymous volumes (one is used by the db container)