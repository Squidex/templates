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

* Hotels with photos, prices and locations, and rooms with their own pages.
* Amenities that editors can extend. The filter on the website follows.
* Destinations as a tree, for example Europe, Austria and Bregenz, with hotels and posts.
* Offers for selected hotels with a first and last day.
* Reviews that visitors write and editors publish. A script rejects links.
* Settings of the website: name, logo, footer, contact details and links.
* A journal with authors, categories and posts that consist of sections.
* Pages that editors build from sections: hero, text, quote, gallery, photo with notes, hotels, offers and latest posts.
* Texts with hotels that editors insert with the content button.
* A custom editor to place notes on a photo.
* A rule to update the website after changes. It is disabled, because you have to enter the address of your website first.
* Booking requests that are created by the form on the website, with a workflow: `New`, `Confirmed` and `Declined`. The status `Published` is required by Squidex, but not used.
* A rule to answer booking requests by email. It is disabled, because you have to enter your mail server first.
* A script to translate empty German texts of hotels and posts. It requires a translation service.
* A dashboard in the sidebar of hotels with open requests, new reviews and missing translations.
* A role `Reception` for people who only work with booking requests and reviews.
* A client `website` for websites with a server. Its role can read the content and create booking requests and reviews. It cannot read booking requests.
* A client `browser` with the same permissions and anonymous access for React, Angular and Vue. Everybody can use it and also read drafts, for example reviews that have not been checked yet, so turn off the anonymous access if you do not need it.

Usage

```
// Add a config to your app.
sq config add <APP> <CLIENT_ID> <CLIENT_SECRET>

// Switch to your app.
sq config use <APP>

// Import this folder
sq sync in https://github.com/Squidex/templates.git/?folder=sample-quiet-hours
```

The preview buttons open `http://localhost:3000`. Change the preview URLs of the schemas `destinations`, `hotels`, `pages`, `posts` and `rooms`, the sidebar URL of the schema `hotels`, the editor URL of the field `photo` in the schema `photo-notes` and the rule `Update website` when you publish the website.

## Photos

The photos are from [Unsplash](https://unsplash.com): Boxed Water Is Better (room), Clifford (london), Li Yang (pool), Manuel Moreno (valley), Road Trip with Raj (hall) and Toa Heftiba (lounge). The logo is part of this template.

## App

### Clients

3 client(s).

| Name    | Label   | Role    |
| ------- | ------- | ------- |
| browser | Browser | Browser |
| default | default | Owner   |
| website | Website | Website |

### Roles

3 role(s).

| Name      | Permissions |
| --------- | ----------- |
| Browser   | 12          |
| Reception | 4           |
| Website   | 12          |

### Languages

2 language(s).

| Code | Master |
| ---- | ------ |
| de   | n      |
| en   | y      |

## AssetFolders

0 asset folder(s).

## Assets

7 asset(s).

## Contents

46 content(s).

| Schema       | Counts |
| ------------ | ------ |
| amenities    | 6      |
| authors      | 2      |
| destinations | 8      |
| hotels       | 3      |
| offers       | 3      |
| pages        | 2      |
| posts        | 6      |
| reviews      | 6      |
| rooms        | 9      |
| settings     | 1      |

## Rules

2 rule(s).

| Name                   | Trigger        | Action  |
| ---------------------- | -------------- | ------- |
| Answer booking request | ContentChanged | Email   |
| Update website         | ContentChanged | Webhook |

## Schemas

19 schema(s).

| Schema           | Type      | Fields |
| ---------------- | --------- | ------ |
| amenities        | Default   | 2      |
| authors          | Default   | 2      |
| booking-requests | Default   | 9      |
| destinations     | Default   | 5      |
| gallery          | Component | 2      |
| hero             | Component | 5      |
| hotel-list       | Component | 2      |
| hotels           | Default   | 11     |
| latest-posts     | Component | 2      |
| offer-list       | Component | 1      |
| offers           | Default   | 6      |
| pages            | Default   | 5      |
| photo-notes      | Component | 2      |
| posts            | Default   | 10     |
| quote            | Component | 2      |
| reviews          | Default   | 4      |
| rooms            | Default   | 8      |
| settings         | Singleton | 7      |
| text             | Component | 1      |

## Workflows

1 workflow(s).

| Name             | Steps                               | Initial |
| ---------------- | ----------------------------------- | ------- |
| Booking requests | New, Confirmed, Declined, Published | New     |

Logo: [Logo](../_images/add-template.svg)
