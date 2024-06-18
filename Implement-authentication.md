Kangaroo Rewards API uses OAuth 2.0 for authentication. Follow these steps to implement it:

1. **Redirect User for Authorization**: Redirect the user to the Kangaroo Rewards authorization URL (`https://api.kangaroorewards.com/oauth/authorize`) with query parameters indicating the required access:
- `client_id` - Client ID obtained in the previous step. Ex: `12345`
- `redirect_uri` - Redirect URI set in the previous step. Ex: `https://example.com/callback`
- `response_type` - Must be the work `code`
- `scope` - Ex: `admin`
2. **User Login and Approval**: The employee (business admin) logs in and approves the client.
3. **Receive Authorization Code**: If the user approves, they will be redirected back to your app with an authorization code.
4. **Exchange Authorization Code for Access Token**: Send a POST request to the authorization server to exchange the authorization code for an access token.

### An example URL
```
https://api.kangaroorewards.com/oauth/authorize?client_id=12345
&redirect_uri=https://example.com/callback
&response_type=code
&scope=admin
```

### Requesting an Access Token with cURL

```bash
curl -v -X POST https://api.kangaroorewards.com/oauth/token \
-H "Accept: application/x-www-form-urlencoded" \
-H "Content-Type: application/x-www-form-urlencoded" \
-H "X-Application-Key: eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9..." \
-d "grant_type=authorization_code \
&code=def502009ac5c81 \
&client_id=1234 \
&client_secret=8fysa8dfds9fj283 \
&redirect_uri=https://example.com/callback \
&scope=admin"
```

Replace the placeholders with your actual Client ID, Client Secret, authorization code, and redirect URI.

For other types of authentication please refer to [API reference](https://api.kangaroorewards.com/docs/business.html#header-implement-authentication)

## Troubleshooting

### 400 Error Code
When you encounter a 400 error code during the OAuth2 authentication process, there are a few possible issues that you should consider:

* **Incorrect Authentication Flow**: A common cause of a 400 error is using the wrong authentication flow for the OAuth client.
  * If the OAuth client's Grant Type is set to **Authorization Code** in the developer portal, you should implement the [OAuth - Web Application Flow](https://api.kangaroorewards.com/docs/business.html#header-oauth-web-application-flow). This flow is typically used for web applications where the client can securely store the client secret and it involves a redirect.
  * If the OAuth client's Grant Type is set to **Password Grant**, you should implement the [Password Credentials Grant Flow](https://api.kangaroorewards.com/docs/business.html#header-oauth-password-credentials-grant). This flow is used for trusted applications, such as native mobile apps or backend services, where the client can securely store the client credentials.

Ensure that you are using the correct flow based on the configured Grant Type for your OAuth client.

* **Invalid Client Credentials**: Another possible cause of a 400 error is the use of invalid client credentials (client ID and client secret). Double-check that you are using the correct client ID and client secret, and that they have been correctly configured in your application.

* **Invalid User Credentials**: When getting the following error message: "The user credentials were incorrect" it means the username/email or password provided are incorrect. Double-check that the username or password values you entered are correct.

* **Scope Issues**: The 400 error can also occur if the requested scopes are not valid or are not granted to the OAuth client. Ensure that the scopes you are requesting are correctly defined and that the OAuth client has been granted the necessary permissions.

* **Redirect URI Mismatch**: If the redirect URI used in your application does not match the one configured for the OAuth client, you may encounter a 400 error. Verify that the redirect URI in your application matches the one registered in the OAuth provider's settings (Developer Portal).

