# React Native Pet Marketplace App

A React Native mobile application for a pet services marketplace. Enables pet owners to browse, book, and pay for pet-related services from providers through a single mobile app.

## Project Overview

PawDash is a marketplace mobile app connecting pet owners with service providers (grooming, walking, boarding, veterinary, etc.). It demonstrates a complete marketplace flow including service discovery, booking, and payment integration.

## Key Features

- Service browsing and search for pet owners
- Booking system for pet services
- Payment integration for service transactions
- Provider profiles and service listings
- Firebase backend integration
- Custom typography and polished UI
- Cross-platform (iOS and Android)

## Technology Stack

| Layer | Technology |
|---|---|
| Framework | React Native |
| Language | JavaScript |
| Backend | Firebase |
| Platforms | iOS, Android |
| UI | Custom fonts (Mont Trial, NeueHaasDisplay) |

## Installation

```bash
git clone https://github.com/Muzammil-Arain/react-native-pet-marketplace-app.git
cd react-native-pet-marketplace-app
npm install
# or
yarn install
```

### iOS

```bash
cd ios && pod install && cd ..
npx react-native run-ios
```

### Android

```bash
npx react-native run-android
```

## Configuration

Place your Firebase configuration file:
- Android: `android/app/google-services.json`
- iOS: `GoogleService-Info.plist` in the iOS project

## Project Structure

```
App.js              Main application entry
android/            Android native project
ios/                iOS native project
Appissues/          Issue tracking notes
```

## Future Improvements

- Add in-app chat between owners and providers
- Add review and rating system
- Add real-time booking status tracking
- Add push notifications for booking updates

## Contact

Built by **Muhammad Muzammil** — Full-Stack & React Native Developer

- LinkedIn: https://linkedin.com/in/muhammad-muzammil-2b9212217
- Upwork: https://www.upwork.com/freelancers/muzammildeveloper
- APPNEXA: Mobile & Software Development Studio

Need a marketplace or booking app? Let's talk.