# GitHub OAuth Lab

I registered an OAuth application in GitHub and granted it read-only access to my profile using the read:user scope.
Using PowerShell, I exchanged an authorization code for an access token and retrieved my profile through the GitHub API.
After revoking the application’s access, I repeated the API request and received a 401 Unauthorized response.
## Screenshots

### GitHub consent screen
![GitHub consent screen](<Screenshot 2026-12-27 212901.png>)

### Successful API profile response
![GitHub API profile response](<Screenshot 2026-12-27 224152.png>)
