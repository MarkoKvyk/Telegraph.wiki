# Account

1. [Create account](#create-account)
1. [Edit account info](#edit-account-info)
1. [Get account info](#get-account-info)
1. [Revoke access token](#revoke-access-token)

## Create account
_[Telegraph documentation](https://telegra.ph/api#createAccount)_

> Use this method to create a new Telegraph account. Most users only need one account, but this can be useful for channel administrators who would like to keep individual author names and profile links for each of their channels.

```C#
var client = new TelegraphClient();
var account = await client.CreateAccount(shortName, authorName, authorUrl);
```

Save your `AccessToken` to use created account in the future.

## Edit account info
_[Telegraph documentation](https://telegra.ph/api#editAccountInfo)_

> Use this method to update information about a Telegraph account. Pass only the parameters that you want to edit.

```C#
var client = new TelegraphClient(accessToken);
var account = await client.EditAccountInfo(shortName, authorName, authorUrl);
```
Do not pass parametrs if you do not want to change them.

For example changing only author url:
```C#
var account = await client.EditAccountInfo(authorUrl: newUrl);
```

## Get account info
_[Telegraph documentation](https://telegra.ph/api#getAccountInfo)_

> Use this method to get information about a Telegraph account.

```C#
var client = new TelegraphClient(accessToken);
var account = await client.GetAccountInfo();
```

## Revoke access token
_[Telegraph documentation](https://telegra.ph/api#revokeAccessToken)_

> Use this method to revoke access_token and generate a new one, for example, if the user would like to reset all connected sessions, or you have reasons to believe the token was compromised.

```C#
var client = new TelegraphClient(accessToken);
var account = await client.RevokeAccessToken();
```


















