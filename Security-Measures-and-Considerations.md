## Security Measures

The largest security concern we have currently encountered is the potential for SQL injection. As our application functions by comparing user database information and external APIs for the rendering of content, we must ensure our queries are parameterized and that user inputs are not directly formatted into queries as plain text.<br>

In addition, when it comes to adding information about a collectable into the user's database, we must account for the sanitization of user inputs for custom collections. 