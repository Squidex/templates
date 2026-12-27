# Quiet Hours: Hotel Website with Journal

A complete website for a small, fictional hotel group with a journal, in English and German.

Source code for this sample is available under:

* [Next.js](https://github.com/Squidex/squidex-samples/tree/master/starters/hotel/nextjs)
* [React](https://github.com/Squidex/squidex-samples/tree/master/starters/hotel/react)
* [Angular](https://github.com/Squidex/squidex-samples/tree/master/starters/hotel/angular)
* [Vue](https://github.com/Squidex/squidex-samples/tree/master/starters/hotel/vue)
* [ASP.NET Core MVC](https://github.com/Squidex/squidex-samples/tree/master/starters/hotel/csharp-controller)
* [ASP.NET Core Razor Pages](https://github.com/Squidex/squidex-samples/tree/master/starters/hotel/csharp-pages)
* [Go](https://github.com/Squidex/squidex-samples/tree/master/starters/hotel/go)
* [Java](https://github.com/Squidex/squidex-samples/tree/master/starters/hotel/java)
* [PHP](https://github.com/Squidex/squidex-samples/tree/master/starters/hotel/php)
* [Python](https://github.com/Squidex/squidex-samples/tree/master/starters/hotel/python)
* [Specification to build it with another framework](https://github.com/Squidex/squidex-samples/tree/master/starters/hotel)

It contains

* Hotels with photos, rooms, amenities, prices and locations.
* A journal with authors, categories and posts that consist of sections.
* Pages that editors build from sections: hero, text, quote, gallery, photo with notes, hotels and latest posts.
* Texts with hotels that editors insert with the content button.
* A custom editor to place notes on a photo.
* A rule to update the website after changes. It is disabled, because you have to enter the address of your website first.
* Booking requests that are created by the form on the website.
* A client `website` for websites with a server. Its role can read the content and create booking requests, but not read them.
* A client `browser` with the same permissions and anonymous access for React, Angular and Vue. Everybody can use it and also read drafts, so turn off the anonymous access if you do not need it.

Usage

```
// Add a config to your app.
sq config add <APP> <CLIENT_ID> <CLIENT_SECRET>

// Switch to your app.
sq config use <APP>

// Import this folder
sq sync in https://github.com/Squidex/templates.git/?folder=sample-quiet-hours
```

The preview buttons open `http://localhost:3000`. Change the preview URLs of the schemas `hotels`, `pages` and `posts`, the editor URL of the field `photo` in the schema `photo-notes` and the rule `Update website` when you publish the website.

## Photos

The photos are from [Unsplash](https://unsplash.com): Boxed Water Is Better (room), Clifford (london), Li Yang (pool), Manuel Moreno (valley), Road Trip with Raj (hall) and Toa Heftiba (lounge).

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
| Browser | 5           |
| Website | 5           |

### Languages

2 language(s).

| Code | Master |
| ---- | ------ |
| de   | n      |
| en   | y      |

## AssetFolders

0 asset folder(s).

## Assets

6 asset(s).

## Contents

13 content(s).

| Schema  | Counts |
| ------- | ------ |
| authors | 2      |
| hotels  | 3      |
| pages   | 2      |
| posts   | 6      |

## Rules

1 rule(s).

| Name           | Trigger        | Action  |
| -------------- | -------------- | ------- |
| Update website | ContentChanged | Webhook |

## Schemas

12 schema(s).

| Schema           | Type      | Fields |
| ---------------- | --------- | ------ |
| authors          | Default   | 2      |
| booking-requests | Default   | 7      |
| gallery          | Component | 2      |
| hero             | Component | 5      |
| hotel-list       | Component | 2      |
| hotels           | Default   | 10     |
| latest-posts     | Component | 2      |
| pages            | Default   | 5      |
| photo-notes      | Component | 2      |
| posts            | Default   | 8      |
| quote            | Component | 2      |
| text             | Component | 1      |

## Workflows

0 workflow(s).

Logo: [Logo](../_images/add-template.svg)
