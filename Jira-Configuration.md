Create a file such as "jira.config". The actual name doesn't matter at this point because the main configuration file will contain a reference to it. What goes into this file depends on the type of authentication that you use with your Jira instance.

The code currently only supports two authentication mechanisms with Jira. If you're using Jira cloud then we recommend using the API Token. If you're in Jira Server then you'll have to use the cookie approach.

# Authentication with the API Token

Navigate to https://id.atlassian.com/manage-profile/security/api-tokens and create an API token. Insert that token in the jira.config like this:

```json
{
  "url": "https://<your_url>",
  "email": "<your email>",
  "api_token": "<your_api_key>",
}
```

Note that API Tokens only work with Jira cloud at this time. If you're using Jira Server, you're out of luck.

Theoretically you could replace the token with your password for a Jira Server installation but we don't have an environment to test that in. Let us know if you've done this and it works.

# Authentication with cookies

This next option is fairly ugly but it does work for Jira Server installations. This is what we usually use for Jira Server.

Once you've logged in with your web browser, your browser will now have authentication cookies saved. If you go into the settings for your brower and copy them, this code can use those cookies for authentication. Generally Jira will set three different cookies and you need them all.

You'll need to refresh the cookies periodically (daily?) so it's annoying but does work.

```json
{
  "cookies": {
    "<key>": "<value>"
  }
}
```