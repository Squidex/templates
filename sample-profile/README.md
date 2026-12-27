# Profile

This sample demonstrates how to create a simple profile page. 

Source code for this sample is available under: 

* [Next.js](https://github.com/Squidex/squidex-samples/tree/master/starters/profile/nextjs)
* [React](https://github.com/Squidex/squidex-samples/tree/master/starters/profile/react)
* [Angular](https://github.com/Squidex/squidex-samples/tree/master/starters/profile/angular)
* [Vue](https://github.com/Squidex/squidex-samples/tree/master/starters/profile/vue)
* [ASP.NET Core MVC](https://github.com/Squidex/squidex-samples/tree/master/starters/profile/csharp-controller)
* [ASP.NET Core Razor Pages](https://github.com/Squidex/squidex-samples/tree/master/starters/profile/csharp-pages)
* [Go](https://github.com/Squidex/squidex-samples/tree/master/starters/profile/go)
* [Java](https://github.com/Squidex/squidex-samples/tree/master/starters/profile/java)
* [PHP](https://github.com/Squidex/squidex-samples/tree/master/starters/profile/php)
* [Python](https://github.com/Squidex/squidex-samples/tree/master/starters/profile/python)

The client `website` is for websites with a server and can only read the content. The client `browser` has the same permissions and anonymous access, because React, Angular and Vue load the content directly from the browser. Everybody can use it and also read drafts, so turn off the anonymous access if you do not need it.

Usage

```
// Add a config to your app.
sq config add <APP> <CLIENT_ID> <CLIENT_SECRET>

// Switch to your app.
sq config use <APP>

// Import this folder
sq sync in https://github.com/Squidex/templates.git/?folder=sample-profile
```

## App

### Clients

3 client(s).

| Name    | Label   | Role    |
| ------- | ------- | ------- |
| browser | Browser | Browser |
| default | default | Owner   |
| website | Website | Website |

### Roles

2 role(s).

| Name    | Permissions |
| ------- | ----------- |
| Browser | 6           |
| Website | 6           |

### Languages

1 language(s).

| Code | Master |
| ---- | ------ |
| en   | y      |

## AssetFolders

0 asset folder(s).

## Assets

11 asset(s).

## Contents

19 content(s).

| Schema       | Counts |
| ------------ | ------ |
| basics       | 1      |
| education    | 2      |
| experience   | 4      |
| projects     | 4      |
| publications | 2      |
| skills       | 6      |

## Rules

0 rule(s).

## Schemas

6 schema(s).

| Schema       | Type      | Fields |
| ------------ | --------- | ------ |
| basics       | Singleton | 11     |
| education    | Default   | 5      |
| experience   | Default   | 5      |
| projects     | Default   | 6      |
| publications | Default   | 4      |
| skills       | Default   | 2      |

## Workflows

0 workflow(s).

Logo: [Logo](../_images/add-profile.svg)

