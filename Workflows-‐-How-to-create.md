# Creating a Workflow with Kangaroo Rewards API

Creating a workflow with Kangaroo Rewards API involves several steps. This tutorial will guide you through the process step-by-step.

**Objective:** Learn how to create a workflow using the Kangaroo Rewards API, from registering an app to making authenticated API calls.

**Prerequisites:**

* Basic understanding of APIs and HTTP requests.
* A registered business account with Kangaroo Rewards.
* An API client like Postman or cURL installed.

## 1. Register an App with Kangaroo Rewards

Before making API calls, you need to register an app with Kangaroo Rewards. Follow these steps:

* **Go to the [Developer Portal](https://api.kangaroorewards.com/developers/register)** and register or login.
* **Register a New Application:**
  * Click on the “Register a new Application” button.
  * Fill in the required fields such as Application name, Authorization callback URL, and Application description.
* **Get Client ID and Client Secret:** After creating the application, you'll receive a Client ID and Client Secret. Keep these safe as you'll need them for making API calls.
* **Approval:** Contact Kangaroo Rewards Support and wait for your application to be approved.

## 2. Implement Authentication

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

## 3. Creating a Workflow

With the access token, you can start making API calls. Here’s how to create a workflow:

### Creating a Workflow with cURL

```bash
curl -X POST https://api.kangaroorewards.com/workflows \
-H "Authorization: Bearer <access_token>" \
-H "X-Application-Key: <X-Application-Key>" \
-H "Accept: application/vnd.kangaroorewards.api.v1+json" \
-H "Content-Type: application/json" \
-d '{
  "name": "My Workflow",
  "published_at": "2024-01-01 08:00:00",
  "expires_at": "2028-12-31 23:00:00",
  "targeted_flag": 0,
  "triggers": [
    {
      "main_trigger_id": 1
    }
  ],
  "actions": [
    {
      "main_action_id": 1,
      "temp_id": 2,
      "temp_parent_id": 1,
      "relations": {
        "entity_id": 12345,
        "entity_type": "Template",
        "value": "",
        "label": "Send Email"
      }
    }
  ]
}'
```

This is a simple workflow with one trigger and one action.

> **Note**: 
> Replace `<access_token>` with the actual access token you received in step 3. This request creates a new workflow that sends an email when a specific > event occurs.
> Replace `entity_id` with the actual ID of the email template you want to use.

**Workflow Actions**:
When adding an action to the workflow, it is necessary to generate a unique temporary ID and assign the parent ID for that action. The temporary ID could be an auto-incremented number unique to that workflow. The initial action will possess `temp_id = 1` and `parent = null`, with subsequent actions incrementing the `temp_id` by 1 and assigning the parent ID accordingly (e.g., `temp_id = 2`, `parent = 1` for the second action, and so forth).

## Conclusion

Congratulations! You've successfully created a workflow with the Kangaroo Rewards API. This tutorial covered:
- Registering an app and obtaining credentials.
- Implementing OAuth 2.0 authentication.
- Creating a workflow via the API.

## Additional Resources

- **Official Documentation**: [Kangaroo Rewards API Documentation](https://api.kangaroorewards.com/docs/business.html)
- **Community Support**: [Kangaroo Rewards Knowledge Base](https://support.kangaroorewards.com/knowledge)
- **Workflows API Reference**: [Workflows API Reference](https://api.kangaroorewards.com/docs/business.html#workflows)

Feel free to reach out to support if you have any questions or need further assistance.

## Examples

### Example of a delay type action:

```
{
  "actions": [
    {
      "main_action_id": 4,
      "temp_parent_id": 1,
      "temp_id": 2,
      "relations": [
        {
          "entity_type": "Wait",
          "value": 86400 // seconds
        }
      ]
    }
  ]
}
```

This example defines a workflow action that introduces a 24-hour delay before continuing to the next step. The action might be dependent on another action (based on `temp_parent_id`) and has unique identifiers within the workflow creation process (`main_action_id` and `temp_id`).

Inside the "actions" array, there's a single object representing one action.
* `main_action_id`: This property holds the action type identifier for a specific action within the workflow. Its value is 4 in this example.
* `temp_parent_id`: This property indicates the relationship between actions. The value 1 suggests this action is dependent on another action with ID 1.
* `temp_id`: This is a temporary identifier used during workflow creation. Its value is 2 here.
* `relations`: This key holds an array containing details about the action itself.

Within the "relations" array, there's a single object defining the action type
* `entity_type`: This property specifies the type of action. Here, the value is "Wait", indicating this is a delay action.
* `value`: This property holds the value for the delay. The value is 86400, which is the number of seconds in 24 hours. This means the workflow will be paused for one day (24 hours) before proceeding to the next action.
