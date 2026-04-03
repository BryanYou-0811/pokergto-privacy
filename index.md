---
layout: default
title: Privacy Policy - HomeGame Poker
---

# Privacy Policy

**HomeGame Poker**
**Last updated: April 3, 2026**

## Introduction

HomeGame Poker ("we", "our", or "the app") is a mobile application for managing home poker game sessions. This Privacy Policy explains how we collect, use, and protect your information when you use our app.

## Information We Collect

### Information You Provide

- **Player Name**: A display name you choose for identifying yourself in games. Stored locally on your device and shared with other players in your game session via Firebase Firestore.
- **API Keys**: Your personal Claude API key and Google Sheet ID, if you choose to configure them. These are stored locally on your device and are never sent to our servers.
- **Game Data**: Session names, buy-in amounts, chip stacks, cash-out amounts, notes, and settlement records you create during games.
- **Hand Records**: Poker hands you record, including card selections, table positions, and personal notes.
- **Chip Photos**: Images of chip stacks you capture for AI-powered chip counting. These images are sent directly from your device to Anthropic's Claude API using your personal API key and are not stored or transmitted by us.

### Information Collected Automatically

- **Anonymous Authentication**: When you first open the app, Firebase Authentication creates an anonymous user ID (UID) to identify you across game sessions. No email, password, or personal account information is required or collected.

## How We Use Your Information

- **Game Management**: Your player name and game data are used to facilitate multiplayer poker sessions, calculate settlements, and display results to other players in the same game.
- **Chip Counting**: Chip photos are sent to Anthropic's Claude Vision API (using your own API key) to calculate chip stack values. Photos are processed in real time and are not stored by us.
- **Statistics & Reports**: Your game history is used to generate personal performance analytics (profit/loss, win rate, hourly rate) displayed only to you.
- **Google Sheets Export**: If you configure a Google Sheet ID, game results may be uploaded to your personal Google Sheet at your request.
- **QR Code Scanning**: The camera is used to scan QR codes for joining games. Scanned data is processed locally and is not stored or transmitted beyond joining the game session.

## Data Storage

### Local Storage

The following data is stored on your device only:

- Player name and preferences
- Claude API key and Google Sheet ID
- Game history, hand records, and statistics
- Theme and display preferences

### Cloud Storage

The following data is stored in Google Firebase Firestore to enable real-time multiplayer functionality:

- Game sessions: session name, chip configuration, join code, game status, timestamps
- Player records within games: player name, UID, buy-in amounts, transactions, final stack, activity status

Firestore data is associated with your anonymous UID and is used solely for multiplayer game synchronization.

## Third-Party Services

The app integrates with the following third-party services:

- **Firebase Authentication** — Anonymous user identification. [Google Privacy Policy](https://policies.google.com/privacy)
- **Firebase Firestore** — Real-time multiplayer game sync. [Google Privacy Policy](https://policies.google.com/privacy)
- **Anthropic Claude API** — AI-powered chip counting (via your own API key). [Anthropic Privacy Policy](https://www.anthropic.com/privacy)
- **Google Sheets API** — Optional result export (via your own Sheet ID). [Google Privacy Policy](https://policies.google.com/privacy)

We do not use any analytics, advertising, or crash reporting services.

## Data Sharing

We do **not** sell, trade, or share your personal information with third parties for marketing or advertising purposes.

Your data is shared only in the following limited circumstances:

- **With other players in your game**: Your player name, buy-in amounts, and chip stacks are visible to other players in the same game session via Firestore.
- **With third-party APIs at your request**: Chip photos are sent to Anthropic's API and game results to Google Sheets only when you initiate these actions and only using API keys you provide.

## Data Retention

- **Local data**: Remains on your device until you clear the app data or use the "Clear All Data" option in Settings.
- **Firestore data**: Game session data is retained in Firestore for the duration of the game and for historical reference. Anonymous UIDs do not contain personally identifiable information.

## Data Security

- API keys are stored locally on your device and are never transmitted to our servers.
- Firebase Anonymous Authentication ensures no email or password is required.
- All communication with Firebase and third-party APIs uses HTTPS encryption.

## Children's Privacy

This app is not directed at children under 13. We do not knowingly collect personal information from children under 13. If you believe a child has provided us with personal data, please contact us so we can delete it.

## Your Rights

You have the right to:

- **Access** your data by viewing it within the app
- **Delete** your local data using the "Clear All Data" option in Settings
- **Opt out** of cloud features by not creating or joining multiplayer games
- **Control** third-party integrations by not providing API keys

## Changes to This Policy

We may update this Privacy Policy from time to time. Changes will be reflected by an updated "Last updated" date at the top of this document.

## Contact Us

If you have questions or concerns about this Privacy Policy, please contact us at:

**Email**: mengzhuoyou@gmail.com

---

*This Privacy Policy applies to the HomeGame Poker application.*
