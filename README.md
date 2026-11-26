<p align="center">
  <img src="docs/hero.png" alt="SplitEasy, a shared expenses app for Android and iOS" width="100%">
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.spliteasy.app"><img src="docs/google-play.svg" alt="Get it on Google Play" height="52"></a>&nbsp;
  <a href="https://apps.apple.com/app/id6502877253"><img src="docs/app-store.svg" alt="Download on the App Store" height="52"></a>&nbsp;
  <a href="https://spliteasy.es"><img src="docs/website.svg" alt="Visit the website: spliteasy.es" height="52"></a>
</p>

SplitEasy is a free app for Android and iOS to keep track of shared expenses on trips, in a shared flat or with friends. Everyone adds what they paid, and the app shows straight away who owes whom.

I built it on my own in 2024 as the final project of my DAM degree, published it on both stores and still maintain it.

## Features

- **Groups** for each plan, with a photo and a description. People join with an invitation link or code.
- **Flexible splits:** equal parts, percentages or exact amounts, with a photo of the receipt and a category.
- **Balances at a glance:** the home screen adds up every group, so you can see what you are owed and what you owe.
- **Payments and reminders:** record when someone pays you back and remind people about pending debts.
- **History and statistics:** search, filter by period, see statistics by group and category, and export to PDF.
- **The little things:** push notifications for each group, drafts, offline viewing of recent data, light and dark mode, Spanish and English.

## How it's built

```mermaid
flowchart LR
    app["Mobile app<br/>React Native · Expo"] -->|"REST · JSON"| api["PHP API"]
    api --> db[("MySQL")]
    app -->|"Sign-in"| auth["Firebase Authentication"]
    app -->|"Notifications"| push["Expo push service"]
```

| Part | Technology |
| --- | --- |
| App | React Native with Expo, one codebase for Android and iOS |
| Backend | REST API in PHP with a MySQL database |
| Accounts | Firebase Authentication |
| Notifications | Expo push notifications |
| Ads | Google AdMob |

## About the code

The source code is private because the app is in production. If you'd like to know more, reach me on [LinkedIn](https://www.linkedin.com/in/carlos-hernandez-27342924b/).
