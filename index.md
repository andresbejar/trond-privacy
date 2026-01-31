# Privacy Policy for Trond

**Last Updated:** January 21, 2026

## Introduction

Trond ("we", "our", or "the app") is committed to protecting your privacy. This Privacy Policy explains how we collect, use, and safeguard your information when you use our AI-powered digital wardrobe application.

## Information Collection and Use

### Data Stored Locally

Trond stores all of your personal wardrobe data locally on your device, including:

- **User Profile**: Your name, age, gender, and style preferences
- **Wardrobe Items**: Photos of your clothing items, along with metadata (category, color, brand, etc.)
- **Outfits**: Outfit compositions you create
- **Usage Statistics**: How often you wear items and outfits

**This data never leaves your device except when explicitly processed by third-party services as described below.**

### Third-Party Services

#### Google Gemini AI (Firebase AI)

Trond uses Google's Gemini AI through Firebase AI SDK to analyze your clothing items. When you add an item to your wardrobe:

- **What is sent**: Your clothing item photo
- **Purpose**: AI analysis to determine clothing type, color, style tags, and to enhance image quality
- **Data retention**: Images are processed in real-time and are not stored by Google after processing
- **Privacy**: Google's AI processing follows their [Firebase AI Terms](https://firebase.google.com/terms) and [Privacy Policy](https://policies.google.com/privacy)

#### Firebase Analytics

We use Firebase Analytics to understand how users interact with the app and improve user experience:

- **What is collected**: 
  - App usage patterns (screens viewed, features used)
  - Basic device information (device model, OS version, app version)
  - Anonymous usage events (e.g., "outfit created", "item added")
- **What is NOT collected**:
  - Personal identifiable information (PII)
  - Your photos or wardrobe data
  - Your location
- **Purpose**: To improve app performance, understand feature usage, and fix bugs
- **Data retention**: As per [Firebase Analytics data retention policy](https://support.google.com/analytics/answer/7667196)
- **Opt-out**: Analytics can be disabled in the app settings

#### Firebase Crashlytics

We use Firebase Crashlytics to detect and fix app crashes:

- **What is collected**:
  - Crash reports (stack traces, device state during crash)
  - Device information (model, OS version, available memory)
  - Anonymous crash identifiers
- **What is NOT collected**:
  - Your photos or wardrobe data
  - Personal identifiable information
  - Location data
- **Purpose**: To identify and fix bugs that cause the app to crash
- **Privacy**: Crash reports are anonymized and follow [Firebase Crashlytics terms](https://firebase.google.com/terms/crashlytics)

### Permissions

Trond requires the following Android permissions:

- **Camera**: To take photos of your clothing items
- **Storage (Photos/Media)**: To save and load clothing item images on your device
- **Internet**: To communicate with Google Gemini AI for clothing analysis

## Data Security

- All wardrobe data is stored locally in an encrypted database on your device
- Images are stored in your app's private storage directory, inaccessible to other apps
- Network communications with Google services use HTTPS encryption
- We do not maintain any servers that store your personal data

## Your Data Rights

You have complete control over your data:

- **Access**: All your data is stored locally and accessible through the app
- **Export**: You can export your wardrobe data at any time (feature available in Settings)
- **Delete**: You can delete individual items, outfits, or clear all app data through Android settings
- **Portability**: Exported data is in a standard format that you can use elsewhere

## Children's Privacy

Trond is not intended for children under the age of 13. We do not knowingly collect information from children under 13. If you are a parent or guardian and believe your child has provided us with personal information, please contact us.

## Changes to This Privacy Policy

We may update this Privacy Policy from time to time. We will notify you of any changes by:
- Updating the "Last Updated" date at the top of this policy
- Displaying an in-app notification when significant changes are made

## Data Processing Locations

- Local data: Stored on your device
- AI processing: Google Cloud Platform (various regions)
- Analytics/Crashlytics: Google Cloud Platform (various regions)

## Third-Party Links

This app may contain links to third-party websites or services (e.g., brand websites). We are not responsible for the privacy practices of these third parties. Please review their privacy policies.

## Compliance

This app complies with:
- Google Play Store policies
- Firebase terms of service
- General Data Protection Regulation (GDPR) principles
- California Consumer Privacy Act (CCPA) principles

## Your Consent

By using Trond, you consent to this Privacy Policy and agree to its terms.

## Contact Us

If you have questions about this Privacy Policy or your data, please contact us at:

**Email**: [Your support email - to be added]

## Technical Details

### Data Storage
- **Database**: Room (SQLite) encrypted database
- **Images**: Device internal storage (`/data/data/com.example.trond/files/`)
- **Backup**: Local data is not automatically backed up to cloud services

### Data Transmitted to Google Services
- **Gemini AI**: JPEG images (compressed, typically 500KB-2MB)
- **Analytics**: Event names and non-PII parameters (e.g., counts, categories)
- **Crashlytics**: Stack traces and device diagnostics (anonymized)

### Data Retention
- **Local data**: Until you delete the app or clear app data
- **Google services**: Per Google's retention policies (typically 60 days for raw data)

## Open Source

Trond uses the following open-source libraries, each with their own licenses:
- Kotlin and Android Jetpack (Apache 2.0)
- Jetpack Compose (Apache 2.0)
- Room Database (Apache 2.0)
- Hilt (Apache 2.0)
- Coil (Apache 2.0)
- Firebase SDK (proprietary, governed by Firebase terms)

---

**Summary**: Trond stores your wardrobe data locally on your device. Only clothing photos are sent to Google's AI for analysis. We use Firebase Analytics and Crashlytics to improve the app, but we never collect personal information or share your data with third parties. You have complete control over your data.
