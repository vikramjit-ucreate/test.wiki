
To update **Google sheet** in laravel following step will be followed.

# Required Libraries 

 * [google/apiclient](https://developers.google.com/api-client-library/php/start/installation)
 * [asimlqt/php-google-spreadsheet-client](https://github.com/asimlqt/php-google-spreadsheet-client)

# Setup Steps

 * Go to the Google APIs Console.
 * Create a new project.
 * Click Enable API. Search for and enable the Google Drive API and Google Sheets API.
 * Create credentials for a Web Server to access Application Data.
 * Name the service account and grant it a Project Role of Editor.
 * Download the JSON file.

Add following variables in your **.env** file and check the JSON file for values
 > 
    GOOGLE_PROJECT_ID
    GOOGLE_PRIVATE_KEY_ID
    GOOGLE_PRIVATE_KEY
    GOOGLE_CLIENT_EMAIL
    GOOGLE_CLIENT_ID
    GOOGLE_CLIENT_X509_CERT_URL

    **Note** replace the \n with a new line by pressing Enter button in your env file for GOOGLE_PRIVATE_KEY value.

Also, make sure that you provide access of the sheet to **GOOGLE_CLIENT_EMAIL** which you want to update.

