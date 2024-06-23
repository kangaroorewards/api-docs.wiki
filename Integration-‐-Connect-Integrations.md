# Connect integrations

In this tutorial, you will learn how to create and connect an integration to your business through the Kangaroo Rewards API. The integration can only be connected to the virtual branch. The same integration account can be connected to multiple virtual branches, with each location/store/subaccount connected to one branch.

**Objective:** Learn how to create and connect an integration for your business.

**Prerequisites:**

* Basic understanding of APIs and HTTP requests.
* A registered business account with Kangaroo Rewards.
* An API client like Postman or cURL installed.
* [An OAuth2 App registered with Kangaroo Rewards](https://github.com/kangaroorewards/api-docs/wiki/Register-an-app-with-Kangaroo-Rewards)
* [A valid Access Token](https://github.com/kangaroorewards/api-docs/wiki/Implement-OAuth2-Authentication)
* The business has at least one branch with "Virtual Branch Group" checked.

##  Connect integrations

### 1. Authentication
Get an access token or refresh an existing one as explained [here](https://github.com/kangaroorewards/api-docs/wiki/Implement-OAuth2-Authentication). With the access token, you can start making API calls.

### 2. Get the branch id from the branches API.

```bash
curl -X GET https://integrations.kangarooapis.com/api/v1/branches \
-H "Authorization: Bearer <access_token>" \
-H "X-Application-Key: <X-Application-Key>" \
-H "Accept: application/json" \
-H "Content-Type: application/json" \
```
Loop through the branches in the response to find the virtual branch, which has virtual_branch_flag set to true.

### 3. Create an integration 

```bash
curl -X POST https://integrations.kangarooapis.com/api/v1/integrations \
-H "Authorization: Bearer <access_token>" \
-H "X-Application-Key: <X-Application-Key>" \
-H "Accept: application/json" \
-H "Content-Type: application/json" \
-D '{
  "name": "ABC",
  "type": 1
}'
```
> **Note**: 
>- Replace `<access_token>` with the actual access token.
>- Replace `<X-Application-Key>` with the actual X-Application-Key.

**type**: type:1 Pos/Ecom Integration.

In the response, you can get the newly created integration id.

### 4. Link the integration to the virtual branch

```bash
curl -X POST https://api.kangaroorewards.com/transactions \
-H "Authorization: Bearer <access_token>" \
-H "X-Application-Key: <X-Application-Key>" \
-H "Accept: application/vnd.kangaroorewards.api.v1+json" \
-H "Content-Type: application/json" \
-D '{
  "shop_id": "1234",
  "branch_id": "11eaa5c938ec36cc9df9b42e99312ac8",
  "account_id": "c36cc9df9",
  "integration_id": 20
}'

```
> **Note**: 
>- Replace `<access_token>` with the actual access token.
>- Replace `<X-Application-Key>` with the actual X-Application-Key.
>- The integration can only be linked to a virtual branch.

- **account_id**: string, required. Account ID from POS or E-com platform.
- **shop_id**: string, required. POS or Ecom Shop ID (Location).
- **store_name**: string, optional. Location or store name.
- **store_domain**: string<uri>. Required for E-comm platforms only.
- **integration_id**: Integration id from step 3.
- **branch_id**: string, required. Virtual Branch ID that will be linked to this shop. 

### 5. Handle the response appropriately in your code.

## Conclusion

By following this tutorial, your integration will be connected to your business account. Later on, you can pass the sales data to the API. The reward transaction will be associated with the correct branch using the account_id and shop_id.

## Additional Resources

- **Official Documentation**: [Kangaroo Rewards Integration API Documentation](https://kangaroorewards.stoplight.io/docs/integrations-v1/f4e6fa31af431-getting-started)
- **Community Support**: [Kangaroo Rewards Knowledge Base](https://support.kangaroorewards.com/knowledge)
- **Branches API Reference**: [Branches API Reference](https://kangaroorewards.stoplight.io/docs/integrations-v1/3525481219cf3-list-branches)
- **Integration API Reference**: [Integration API Reference](https://kangaroorewards.stoplight.io/docs/integrations-v1/b2207c1eb1dd9-create-new-integration)
- **Branch Link API Reference**: [Branch Link API Reference](https://kangaroorewards.stoplight.io/docs/integrations-v1/8221b4ef1081a-create-branch-link)

Feel free to reach out to support if you have any questions or need further assistance.


