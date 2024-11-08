# Create Social Media Call to Action

In this tutorial, you will learn how to create a Social Media Call to Action Reward through the Kangaroo Rewards API.

**Objective:** To demonstrate the process of creating a Social Media rewarding Call to Action via the Kangaroo Rewards API.

**Prerequisites:**

* Basic understanding of APIs and HTTP requests.
* A registered business account with Kangaroo Rewards.
* An API client like Postman or cURL installed.
* [An OAuth2 App registered with Kangaroo Rewards](https://github.com/kangaroorewards/api-docs/wiki/Register-an-app-with-Kangaroo-Rewards)
* [A valid Access Token](https://github.com/kangaroorewards/api-docs/wiki/Implement-OAuth2-Authentication)

## Step-by-Step Instructions

### Step 1: Set up your environment with issuing an access token
First, ensure you have your API access key and X-Application-Key from Kangaroo Rewards. This key is necessary for authenticating your API requests.

```bash
export ACCESS_KEY="YOUR_ACCESS_KEY_HERE"
export APPLICATION_KEY="YOUR_APPLICATION_KEY_HERE"
```

For instructions on issuing an access token, please refer to [this tutorial link.](https://github.com/kangaroorewards/api-docs/wiki/Implement-OAuth2-Authentication)

### Step 2: Create a Call to Action

To create a Social Media Call to Action, make a POST request to the appropriate endpoint, including the necessary information.
> Note: You can only have one active Social Media CTA per unique Social Media **action_id**.

```bash
curl -X POST "https://api.kangaroorewards.com/call-to-actions" \
-H "Authorization: Bearer <ACCESS_KEY>" \
-H "X-Application-Key: <APPLICATION_KEY>" \
-H "Accept: application/vnd.kangaroorewards.api.v1+json;" \
-H "Content-Type: application/json" \
-d '{
  "action_id": 4,
  "points": 100
}'
```

* **action_id**: _Required_ - The ID of the Social Media platform tied to the created Call to Action.
* **points**: _Required_ - Number of points to reward to the customer for performing the Social Media Call to Action.

### Step 3: Handle the response appropriately in your code.
Response sample:

```json
{
  "data": {
    "id": 488,
    "enabled": true,
    "points": 100,
    "result_freq": null,
    "result_count": 0,
    "action_freq": null,
    "action_count": 1,
    "action_duration_min": 0,
    "action_duration_unit": null,
    "conditions": null,
    "action_id": 4
  }
}
```

## Summary
In this tutorial, we demonstrated how to create a Social Media Call to Action using the Kangaroo Rewards API. We provided a step-by-step guide, including how to set up rewarding points. Additionally, we highlighted that there can only be one active Call to Action per Social Media platform ID. By following these instructions, users can efficiently manage their Social Media Call to Action events.

## Best Practices

- Always store your client secret and access token securely and never expose them in your source code.
- Handle API responses appropriately, including error handling to manage failed requests.
- Limit the number of API requests to avoid exceeding your quota.

## Additional Resources
- [Kangaroo Rewards API Documentation](https://api.kangaroorewards.com/docs/business.html)
- [Implement Authentication](https://api.kangaroorewards.com/docs/business.html#header-implement-authentication)
- [Access Kangaroo API](https://api.kangaroorewards.com/docs/business.html#header-access-kangaroo-rewards-rest-api)
- [cURL](https://curl.se/)

## Troubleshooting
- Ensure your Access Token is correct, isn't expired and has the necessary permissions.
- Check the API endpoint URLs for any typos.
- Double check all the required headers are present including Content-Type and Accept.
- Review the error messages returned by the API for clues on what went wrong.
