## Google

1. Use the link (https://console.developers.google.com) to create a new project
1. Under “Credentials” create a new Client ID. You will want a `Web application` Client ID. Provide your domain name or test domain name in “Authorized JavaScript origins”. Get the `client_ID` and `Client secret`.
1. The app credentials are configured for your Django installation via the admin interface. Create a new socialapp through /admin/socialaccount/socialapp/. Fill in the form as follows:
    * Provider, “Google”
    * Name, your pick, suggest “Google”
    * Client id, is called “Client ID” by Google
    * Secret key, is called “Client secret” by Google
    * Key, is not needed, leave blank.
1. Fill callback Authorized redirect URIs

## Facebook

1. Open https://developers.facebook.com/
1. Use the `add product` to add `login facebook`
1. Get AppId and Secret Key
1. Fill the Authorized redirect URIs
1. he app credentials are configured for your Django installation via the admin interface. Create a new socialapp through /admin/socialaccount/socialapp/. Fill in the form as follows:
    * Provider, `Facebook`
    * Name, your pick, suggest “Facebook”.
 
