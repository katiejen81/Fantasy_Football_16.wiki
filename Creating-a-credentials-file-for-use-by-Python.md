To create a credentials file for use by python:

1. In your folder that contains your R and Python Code (or cloned git repo), create a file named credentials.json in a text editor.
2. In the file, copy and paste the following:

`{
    "consumer_key": "my_very_long_and_weird_consumer_key",
    "consumer_secret": "my_not_that_long_consumer_secret"
}`

3. Then log in to the Yahoo! Developer network located [here](https://developer.yahoo.com/) and click on My Apps.
4. Replace the placeholder for the consumer_key with the Client ID on the Application page
* **NOTE:** The application must be set up before these keys are made available
5. Then replace the placeholder for the consumer_secret with the Client Secret value on the application page.

**Be very careful not to commit the credentials.json file to the git repo. This will literally allow anyone to see our application!**