Creating a workflow with Kangaroo Rewards API involves several steps. Here's a step-by-step guide on how to do it:

## Step 1: Register an App with Kangaroo Rewards

Before you can start making API calls, you need to register an app with Kangaroo Rewards. Here's how to do it:

- Go to the [Developer Portal](https://api.kangaroorewards.com/developers/register) and register or login.
- Click on the “Register a new Application” button.
- Fill in the required fields such as Application name, Authorization callback URL, and Application description.
- Once the application is created, it will have a Client ID and Client Secret associated with it. Keep these safe as you'll need them for making API calls.
- Contact Support and wait for the application to be approved.

## Step 2: Implement Authentication

Kangaroo Rewards API uses OAuth 2.0 for authentication. Here's how to implement it:

- Redirect the user to the Kangaroo Rewards URL with a set of query parameters that indicate the type of Kangaroo Rewards API access the application requires.
- The user will then be asked to login to the authorization server and approve the client.
- If the user approves the client, they will be redirected back to the client with the authorization code.
- The client will now send a POST request to the authorization server to exchange the authorization code for an access token.

Here's a CURL example of how to request an access token:

```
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

## Step 3: Access Kangaroo Rewards REST API

Once you have the access token, you can start making API calls. Here's an example of how to create a workflow:

```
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
      "relations":
      {
        "entity_id": 12345,
        "entity_type": "Template",
        "value": "",
        "label": "Send Email"
      }
    }
  ]
}'
```

In this example, replace <access_token> with the actual access token you received in step 2. This will create a new workflow that sends an email when a new customer is created.

Remember to replace the entity_id with the actual ID of the email template you want to use.

When adding an action to the workflow, it is necessary to generate a unique temporary ID and assign the parent ID for that action. The temporary ID could be an auto-incremented number unique to that workflow. The initial action will possess `temp_id = 1` and `parent = null`, with subsequent actions incrementing the `temp_id` by 1 and assigning the parent ID accordingly (e.g., `temp_id = 2`, `parent = 1` for the second action, and so forth).

That's it! You've now created a workflow with Kangaroo Rewards API.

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

[Workflows API Reference](https://api.kangaroorewards.com/docs/business.html#workflows)