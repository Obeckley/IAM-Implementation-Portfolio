  # GitHub OAuth Lab

I registered an OAuth application in GitHub and granted it read-only access to my profile using the read:user scope.
Using PowerShell, I exchanged an authorization code for an access token and retrieved my profile through the GitHub API.
After revoking the application’s access, I repeated the API request and received a 401 Unauthorized response.
