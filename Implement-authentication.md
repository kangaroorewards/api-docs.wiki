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
&client_id=123456789 \
&client_secret=8fysa8dfds9fj283 \
&redirect_uri=https://example.com/callback \
&scope=admin"
```

Replace the placeholders with your actual Client ID, Client Secret, authorization code, and redirect URI.

For other types of authentication please refer to [API reference](https://api.kangaroorewards.com/docs/business.html#header-implement-authentication)
