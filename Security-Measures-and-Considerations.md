## Security Measures

As we have migrated away from a SQL database, SQL injection is no longer a large concern for our application regarding user input. However, we still have a multitude of security measures we have implemented:
* Password restrictions within user registration ensure proper passwords are established.
* Data access is by design restricted to the user's data path. The only information users have access to is that which is searched from the database (outer level large data sets), and their own collections.
* When running the application, users are connected to our database and secrets using a dedicated service account configured on firebase. This ensures that not every user has admin privileges, putting us in a position to deploy our application on streamlit during the second sprint next quarter.

## CI/CD
### CI
At the beginning of next sprint, we will integrate some of Streamlit's native CI test procedures utilizing GitHub actions. This will trigger upon every following push to and pull request from the main branch. This ensures that streamlit's smoke tests are passed and that styling and typing are enforced to promote continued development.
### CD
Most of the CD concerns we would have to tackle are covered by Streamlit's Community Cloud, which is the free method for deploying applications using Streamlit. All we need to do is select the branch and entry file of our repo and implement any currently locally hosted secrets (just service account credentials) to the backend of the deployment. Upon new pushes to the main branch, Streamlit will run a series of CI checks and reactivate the webhooks for hosting of the application. This ensures that any currently published build is working, and if code that does not work is pushed, a previous version is displayed in its stead.