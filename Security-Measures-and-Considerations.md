## Security Measures

As we have migrated away from a SQL database, SQL injection is no longer a large concern for our application regarding user input. However, we still have a multitude of security measures we have implemented:
* Password restrictions within user registration ensure proper passwords are established.
* Data access is by design restricted to the user's data path. The only information users have access to is that which is searched from the database (outer level large data sets), and their own collections.
* When running the application, users are connected to our database and secrets using a dedicated service account configured on firebase. This ensures that not every user has admin privileges, putting us in a position to deploy our application on streamlit during the second sprint next quarter.