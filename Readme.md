# CALL BELL — Service Bell

**Two devices, one quiet touch.**

A premium, two-device hospitality service bell designed for boutiques, specialty stores, hotel reception counters, tasting rooms, and customer service desks.

CALL BELL 2.0 transforms a tablet or smartphone into a customer-facing service kiosk while allowing shopkeepers to receive call notifications on a separate handset.

Built as a lightweight Progressive Web App (PWA), it combines a customer calling interface, remote notifications, QR-based device pairing, and a dedicated receiver interface.

## Project Overview

Traditional counter bells require physical hardware and are limited to the counter where they are installed.

CALL BELL 2.0 provides a digital alternative using two connected devices:

- **Customer Counter Tablet:** Displays a full-screen service bell that customers can tap when assistance is needed.
- **Shopkeeper Handset:** Receives service requests through notifications, sound, and vibration.

The system is designed to provide a simple, unobtrusive calling experience for modern hospitality environments.

## What's New in Version 2.0

### 1. Hospitality Design System

A complete visual redesign focused on a premium hospitality experience.

- Deep forest green: `#0a1b14`
- Dark green: `#102b20`
- Warm ivory: `#faf8f2`
- Champagne gold: `#d4b579`
- Muted olive and sage accents.
- Playfair Display typography for editorial headings.
- Plus Jakarta Sans for interface controls.
- Gentle expanding breathing aura animations.
- No aggressive flashing effects.

### 2. Customer Kiosk

An immersive, full-screen customer-facing interface designed for tablets.

- Large, prominent service calling button.
- Layered visual button design.
- Animated ringing service bell.
- Ambient sound ripple effects.
- Pleasant button interaction audio.
- Device vibration support.
- Independent popup close button.
- 30-second calling cooldown.

The popup can be dismissed without interrupting the cooldown period.

### 3. Shopkeeper Receiver Interface

A dedicated handset interface for receiving customer service requests.

- Organized receiver dashboard.
- Centered three-line hamburger navigation.
- Compact shop code card.
- Integrated miniature QR code.
- Device pairing controls.
- Audio and haptic diagnostic testing.
- ntfy remote push notification verification.

### 4. QR-Based Device Pairing

Connect the customer tablet with the shopkeeper's phone.

- QR code displayed on the customer station.
- Scan QR code from the receiver handset.
- Manual shop code entry as an alternative.
- Dedicated pairing workflow.

### 5. Camera QR Scanner

An integrated camera-based QR scanning interface.

- High-contrast scanning reticle.
- Animated laser guide.
- Real-time QR decoding using `jsQR`.
- Manual code entry fallback.
- Camera permission error handling.

### 6. Remote Notifications

Uses [ntfy](https://ntfy.sh/) to deliver remote push notifications to the shopkeeper's device.

- Dedicated shop notification topic.
- Push notification subscription.
- Urgent notification priority configuration.
- Sound and vibration support through notification settings.
- Background notification setup using the ntfy mobile application.

### 7. Creator Attribution

Consistent creator branding across the application.

**Made by [miidhuneey!!](https://www.instagram.com/miidhunee/)**

Displayed across the footer, customer kiosk, and support drawer.

## How It Works

```text
┌────────────────────────────┐
│     CUSTOMER COUNTER       │
│                            │
│      Tablet / Phone        │
│                            │
│       Tap to Call          │
└──────────────┬─────────────┘
               │
               │ Service Request
               │
               ▼
       ┌───────────────┐
       │ Notification  │
       │ Delivery      │
       │ SSE / ntfy    │
       └───────┬───────┘
               │
               ▼
┌────────────────────────────┐
│     SHOPKEEPER HANDSET     │
│                            │
│      Phone / Device        │
│                            │
│   Sound • Vibration        │
│      Notification          │
└────────────────────────────┘
```

## Pairing Your Devices

### Station 1 — Customer Counter Tablet

1. Open CALL BELL on the tablet placed at the service counter.
2. Select **Customer Counter Tablet**.
3. Open the top-right menu.
4. Select **Enter Fullscreen**.
5. Keep the tablet ready for customers.

### Station 2 — Shopkeeper Phone

1. Open CALL BELL on the shopkeeper's phone.
2. Select **Shopkeeper Handset**.
3. Tap **SCAN**.
4. Scan the QR code displayed on the customer tablet.
5. Alternatively, enter the shop code manually.
6. Tap **Pair Handset**.

Once paired, customers can request assistance directly from the counter tablet.

## Configuring ntfy for Background Notifications

To receive customer calls through the ntfy mobile application:

### 1. Install ntfy

- [Google Play Store](https://play.google.com/store/apps/details?id=io.heckel.ntfy)
- [Apple App Store](https://apps.apple.com/app/ntfy/id1625396347)

### 2. Subscribe to Your Shop Topic

1. Open ntfy.
2. Tap the `+` button.
3. Subscribe to your shop's notification topic.
4. The topic is displayed on the paired screen.

Example:

```text
call-bell-cb-xxxx
```

### 3. Configure Notifications

- Set notification priority to Max / Urgent.
- Allow notification sounds.
- Enable vibration.
- On Android, exclude ntfy from battery optimization for more reliable background delivery.

**Note:** Background notification delivery depends on device notification permissions, network availability, and operating-system background restrictions.

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Responsive design and animations |
| JavaScript | Application logic and interactions |
| Progressive Web App | Installable application experience |
| Service Workers | Offline application shell caching |
| Server-Sent Events (SSE) | Real-time communication |
| ntfy | Remote push notifications |
| jsQR | QR code decoding |
| Web APIs | Camera, vibration, audio and fullscreen capabilities |

## Project Structure

```text
counter-bell/
│
├── index.html
├── styles.css
├── app.js
│
├── manifest.webmanifest
├── sw.js
│
├── icon-192.png
├── icon-512.png
├── icon-1024.png
├── apple-touch-icon.png
│
└── README.md
```

## Deployment — GitHub Pages

CALL BELL 2.0 can be deployed as a static website using GitHub Pages.

### Step 1: Push the Project to GitHub

Create a repository and upload the project files.

Example repository:

```text
your-username/counter-bell
```

### Step 2: Enable GitHub Pages

1. Open the GitHub repository.
2. Navigate to **Settings**.
3. Select **Pages**.
4. Under Build and Deployment, select **Deploy from a branch**.
5. Select `main` (or `master`).
6. Select the `/ (root)` folder.
7. Click **Save**.

### Step 3: Access the Website

Your application will be available at:

```text
https://your-username.github.io/counter-bell/
```

Replace the username and repository name with your actual GitHub details.

**Deployment requirement:** Camera access, service workers, and many PWA features require HTTPS or a supported localhost environment.

## Use Cases

CALL BELL 2.0 is designed for environments where customers need a convenient way to request assistance.

- Boutique stores.
- Specialty retail shops.
- Hotel reception counters.
- Cafés and tasting rooms.
- Dessert and bakery counters.
- Customer service desks.
- Small hospitality businesses.

## Project Highlights

- Two-device service calling workflow.
- Full-screen customer kiosk experience.
- QR-based device pairing.
- Camera-based QR scanning.
- Remote ntfy notifications.
- Audio and vibration interactions.
- Progressive Web App architecture.
- Responsive hospitality-focused interface.

## Project Information

| Detail | Description |
|---|---|
| Project Name | CALL BELL 2.0 |
| Category | Hospitality Technology |
| Project Type | Progressive Web Application |
| Primary Use | Digital Customer Service Bell |
| Frontend | HTML, CSS, JavaScript |
| Notifications | ntfy |
| Communication | SSE / ntfy |
| QR Scanning | jsQR |
| Developer | Midhun Raj |

---

<p align="center">
  <strong>CALL BELL 2.0</strong><br>
  Two devices, one quiet touch.
  <br><br>
  <em>Handcrafted with precision for modern hospitality.</em>
  <br><br>
  Made by <a href="https://www.instagram.com/miidhunee/">miidhuneey!!</a>
</p>
