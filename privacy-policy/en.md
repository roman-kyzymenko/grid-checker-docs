# Privacy Policy — "Grid Checker - Полтава" App

[English version]
[Українська версія](uk)

_Last updated: 2026-11-28_

"Grid Checker - Полтава" is a private, non-government project. It is not affiliated with any government body, utility provider, or municipal organization in Ukraine.  
The app provides a convenient way to view publicly available outage schedules and related data.

This Privacy Policy describes how the app handles data on iOS (iPhone and Apple Watch) and Android.

---

## 1. Overview

Grid Checker - Полтава:

- does **not** collect personal data
- does **not** create user accounts
- does **not** collect location
- does **not** use analytics or tracking
- does **not** serve ads
- does **not** process payments
- uses only publicly available data provided by the developer’s backend
- shows notifications only if you turn them on, and you can turn them off at any time
- communicates only with its own API servers and with the push services described in section 4

Your data is never sold, shared, or used for tracking.

---

## 2. Data We Collect

### We do NOT collect:

- Personal information (name, email, phone)
- Identifiers (device ID, advertising ID)
- Location data
- Contacts, photos, media, or files
- Usage analytics
- Any data that can identify you

Tokens that Apple and Google generate to deliver background messages are described in section 4. They are not collected by the developer.

### We DO handle:

#### 2.1. Technical Request Data (standard HTTP logs)

When the app, a widget or the Apple Watch app requests data from the backend, the server receives standard technical metadata automatically sent by your device:

- IP address
- User agent (device model, OS version)
- Timestamp of request
- The requested address (for example, the date of the schedule or the street name you searched for)

This information is used only for server security, availability, and rate limiting.  
It is **not** linked to a personal profile and **not** used for tracking.

#### 2.2. Publicly Available Outage Data

The app displays:

- electrical outage schedules
- lists of streets for manual search

These datasets are publicly available and do not contain personal information.

---

## 3. How the App Works

### 3.1. Backend Communication

The app uses the developer’s own backend to fetch:

- outage schedules, shown on the in-app Schedule page, in widgets and on Apple Watch
- street lists for searching
- widget update data

When you search for your queue by street name, the street name you type is sent to the backend to find matching queues. It is used only to answer that search and is not linked to you.

No other user data is transmitted.

### 3.2. Widget Behavior (iOS, watchOS & Android)

Widgets and Apple Watch complications may:

- refresh periodically, based on OS rules
- perform background data fetches
- request updated schedule data from the backend
- display current outage information

All widget requests involve only publicly available data.  
Widgets do **not** collect or store personal information.

### 3.3. Apple Watch

The Apple Watch app shows the same publicly available schedules as the iPhone app. It gets them in two ways:

- it requests them from the developer’s backend itself, like the iPhone app
- your iPhone sends it the latest schedule and the app language using Apple’s WatchConnectivity, directly between your own devices, without passing through the developer’s servers

No personal data is exchanged between the iPhone and the Apple Watch.

---

## 4. Notifications

The app can show you notifications, but only if you turn them on. Notifications are **off** until you enable them in the app and allow them when the system asks for permission.

You choose what you receive:

- **outage reminders** — a reminder a few minutes before an outage starts, for the queues you pick and at the lead time you pick (for example, 10 minutes before)
- **schedule change alerts** — a notification when the schedule for today or tomorrow is published or changed

Each type can be turned on or off separately, and you can turn all notifications off at any time, in the app or in the system settings. When system permission is revoked, the app turns its notifications off as well.

Notification settings (on/off, chosen queues, lead time) are stored only on your device.

In addition, the app uses **silent background messages** that display nothing. They only tell the app and widgets that a new schedule is available, so the data is refreshed sooner.

### 4.1. iOS and watchOS

- **Outage reminders and schedule change alerts are local notifications.** They are created and scheduled by the app on your iPhone from the schedule it has already downloaded. Their content does not come from any server, Firebase included. iOS may also show them on your paired Apple Watch.
- **Silent background messages** are received through Firebase Cloud Messaging (FCM) and delivered by Apple Push Notification service (APNs). All installs subscribe to one shared topic, so these messages are not addressed to any specific device. They contain only the date of the updated schedule, and they display no alerts, badges, or sounds.

To route silent messages, Apple generates a device token, and Firebase generates a registration token and an installation ID.  
These are managed by Apple and Google. The developer does **not** access, use, or store them, and they are not sent to the developer’s backend.

### 4.2. Android

The Android version offers the same notification features, but outage reminders are delivered differently:

- **Outage reminders are sent through Firebase Cloud Messaging (FCM) topics.** For each combination of queue, lead time and app language there is a separate topic (for example, “queue 5, 15 minutes before, Ukrainian”). Based on your settings, the app subscribes your device only to the topics it needs, and unsubscribes when you change or turn off the settings. The developer’s server sends each reminder to a topic, not to a specific device.
- **Schedule change alerts** are created locally on your device after a silent background message tells the app that a new schedule is available and the app downloads it.
- **Silent background messages** use one shared topic, as on iOS.

Topic subscriptions are handled between the app and Google’s FCM service. The developer’s server does **not** receive, store, or handle device tokens, and it cannot see which devices are subscribed to which topics. The topic names reflect only the queue, lead time and language, and contain no personal information.

Firebase generates a registration token and an installation ID as part of FCM functionality.  
These are managed by Google and are not used or stored by the developer.

### 4.3. Firebase Cloud Messaging diagnostics

On both platforms, the Firebase Cloud Messaging SDK, included in the app only to receive messages, may send Google limited technical diagnostic data about how the push service itself works (for example, whether messages are delivered).  
This is Google’s diagnostics of its own service, not analytics of how you use the app. It is not linked to you and is not used for tracking or advertising. The developer can see only aggregated delivery statistics in the Firebase console, never data about individual users or devices.

All notification messages contain **no personal information**.

---

## 5. Platform-Specific Information

### 5.1. iOS and watchOS

The iPhone and Apple Watch apps may use the following system features:

- **WidgetKit** — displays schedule data in Home Screen, Lock Screen and Smart Stack widgets and in watch face complications
- **Background app refresh** — for periodic schedule updates on iPhone and Apple Watch
- **User Notifications** — to schedule and show local outage reminders and schedule change alerts, only with your permission
- **Firebase Cloud Messaging (via APNs)** — silent messages that trigger refreshes
- **App Groups** — for storing settings and cached schedules shared between the app and its widgets (non-personal data only)
- **WatchConnectivity** — sends the latest schedule and the app language from your iPhone to your Apple Watch

No personal data is stored in App Groups.

### 5.2. Android

The Android version may use:

- **App Widgets framework** — to display outage schedules
- **Background updates (WorkManager)** — controlled by Android OS
- **Notifications permission** (Android 13 and later) — to show outage reminders and schedule change alerts, only with your permission
- **Firebase Cloud Messaging (FCM)** — topic-based outage reminders and silent background refreshes
- **SharedPreferences** — to store app, widget and notification settings (non-personal data only)

No personal or device-identifiable data is stored.

---

## 6. Third-Party Services

### iOS and watchOS
- Firebase Cloud Messaging (Google), delivered through Apple Push Notification service (APNs) — silent background messages only

### Android
- Firebase Cloud Messaging (FCM) — outage reminders and silent background messages

No analytics or tracking services are used.  
The only exception to note is the Firebase Cloud Messaging SDK’s own diagnostics of the push service, described in section 4.3.

The app does not contain links to external services such as messengers or social networks.

---

## 7. Data Storage

The app stores only:

- app and widget settings (language, selected queues, UI preferences)
- notification settings (which notifications are on, chosen queues, lead time)
- last retrieved schedule data
- on Apple Watch, a copy of the schedule received from the backend or from your iPhone

Stored locally on your devices.  
Nothing is uploaded or shared with third parties.

---

## 8. Children's Privacy

The app does not target children and processes **no personal data of any kind**.

---

## 9. Data Security

All communication with the backend uses HTTPS.  
No personal data is transmitted or stored, but standard security measures are applied to server operations.

---

## 10. Your Rights

Because the app does not collect or store personal data:

- there is no data to request, export, delete, or modify
- there is no account to manage

If you uninstall the app, all local data (settings and cached schedule) is deleted automatically, including on Apple Watch, along with any scheduled notifications and topic subscriptions.

---

## 11. Changes to This Policy

This policy may be updated occasionally.  
The latest version will always be available at the same link.

---

## 12. Contact

If you have questions about this Privacy Policy, you may contact the developer:

**Email:** roman.kyzymenko@gmail.com  
**Developer:** Roman Kyzymenko, private independent developer  
**Location:** Poltava, Ukraine (non-government project)

---

# End of Privacy Policy
