
To update **Google sheet** we have two different approaches.

* Use Service Account
* Use OAuth 2.0 client IDs

## Common and initial steps
 * Go to the Google APIs Console.
 * Create a new project.
 * Click Enable API. Search for and enable the Google Drive API and Google Sheets API. 
 * Click create credentials 

# Use Service Account

 ## Required Libraries 

  * [google/apiclient](https://developers.google.com/api-client-library/php/start/installation)
  * [asimlqt/php-google-spreadsheet-client](https://github.com/asimlqt/php-google-spreadsheet-client)

 ## Setup Steps

  * [Initial steps](#common-and-initial-steps)
  * Select Service account key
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
     
 # Use OAuth 2.0 client IDs
  
   ## Required Libraries
   * [google/apiclient](https://developers.google.com/api-client-library/php/start/installation)

   ## Setup Steps
 
   In this approach, we need **Google API key** and **OAuth 2.0 client ID**

   ### Google API key
   * [Initial steps](#common-and-initial-steps)
   * Select API key.
   * Copy the key and set it in your environment variable
      > 
          GOOGLE_API_KEY=''
   ### OAuth 2.0 client ID
   * [Initial steps](#common-and-initial-steps)
   * Click on OAuth 2.0 client ID
   * Copy the client id and client secert and set it in your environment variable
      >
          GOOGLE_OAUTH_CLIENT_ID=''
          GOOGLE_OAUTH_CLIENT_SECRET=''

While setup OAuth 2.0 Client ID you have to fill a **redirect url**. In this approach, a user will redirect to google Auth page where he/she allow the application to access the information and redirected back to the **redirect url** and we get the **auth code** to generate the **access_token** to access the Google Sheet 


