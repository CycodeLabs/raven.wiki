The following will describe the permissions required by Raven.


## GitHub Token

### Public Repositories

Only a valid access token is required, with no additional permissions necessary.

### Private Repositories

#### Fine-grained personal access tokens (Recommended)
Create a new fine-grained token and select repositories that you wish to scan. Then, grant a `Contents: read` permission.

#### Personal access token (Not Recommended)
Create a new classic token and choose the `repo` permission. This method is not recommended as it grants complete control over all the private repositories.

## Slack
In order to upload a Raven report to Slack the following permissions are needed
* `files:read`
* `files:write`
