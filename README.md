<div align="center">

<img src="assets/images/logo.png" alt="Tawari logo" width="150" />

# طوارئ · Tawari

**Report an emergency in seconds: one tap, your exact location, and a photo or voice note.**

![Flutter](https://img.shields.io/badge/Flutter-Dart%203.3%2B-02569B?logo=flutter&logoColor=white)
![Platforms](https://img.shields.io/badge/platforms-Android%20%7C%20iOS-3DDC84)
![Backend](https://img.shields.io/badge/API-Node.js%20%2B%20MongoDB-339933?logo=node.js&logoColor=white)

</div>

Tawari (طوارئ, "emergency") is a Flutter app that sends an emergency report to an operations desk in a few seconds, and lists the everyday services around the user. A report carries the type of emergency, the sender's GPS position, and a photo, video or voice note recorded inside the app. The desk sees it arrive on a live dashboard and closes it once help is on the way.

Built as a graduation project for Fayoum, Egypt.

## The problem

Calling an emergency number tells the operator who you are but not where you are, and nothing about what the scene looks like. Tawari adds the missing part: the request arrives with coordinates and media attached, so the dispatcher knows what to send and where before picking up the phone. The same app also answers the ordinary question of where the nearest pharmacy, hospital, gas station or supermarket is.

## Features

**Emergency reporting**

- One tap on a service card (fire, ambulance, help) opens a short form and sends the request.
- The request is stamped with the user's live GPS position at the moment of sending.
- Attach evidence on the spot: photo from the camera, a video, or a voice note recorded in the app.
- Media is uploaded as `multipart/form-data` and typed on the server by sniffing the file, so an image, a video and an audio clip are all handled by one endpoint.
- The form falls back to the details saved on the account (name, phone, coordinates) when a field is left empty.

**Accounts**

- Sign up with name, phone number, 14-digit national ID, password and location.
- Login returns a JWT that is stored on the device, so the user stays signed in.
- Profile screen and sign out.

**Nearby services**

- Directory of services in Fayoum: pharmacies, hospitals, gas stations, supermarkets, restaurants.
- Each category has its own screen with a list of places.

**Arabic first**

- Full right-to-left interface, Arabic copy, Cairo font, and Arabic date and number formatting through `flutter_localizations`.

## How the pieces fit together

The project is three repositories:

| Repository | Role | Stack |
| --- | --- | --- |
| [tawari](https://github.com/ossmaahmed/tawari) | Mobile app used by citizens | Flutter, Dart 3.3+ |
| [tawariServices](https://github.com/ossmaahmed/tawariServices) | REST API and database | Node.js, Express, MongoDB |
| [client](https://github.com/ossmaahmed/client) | Operations dashboard used by dispatchers | React, Material UI |

```mermaid
flowchart LR
    App["Tawari app<br/>Flutter · Android / iOS"]
    Dash["Operations dashboard<br/>React · Material UI"]
    API["tawariServices<br/>Node.js · Express"]
    DB[("MongoDB")]

    App -- "REST + JWT" --> API
    Dash -- "REST + JWT" --> API
    API --> DB
```

The app talks to the API over HTTP with a bearer token. The dashboard uses the same API and the same login endpoint; an account that is not a plain `user` can open it, and the emergency and user routes behind it accept the `admin` role.

## Tech stack

| Layer | Choice | Version |
| --- | --- | --- |
| Framework | Flutter | Dart SDK `>=3.3.0 <4.0.0` |
| State | `provider` | 6.1.2 |
| HTTP | `http` | 0.13.4 |
| HTTP client | `dio` | 5.4.3+1 |
| Location | `geolocator` | 8.2.1 |
| Camera and gallery | `image_picker` | 1.1.0 |
| Audio recording | `record` | 4.4.4 |
| Local storage | `shared_preferences` | 2.2.3 |
| Links | `url_launcher` | 6.1.2 |
| Feedback | `flutter_icon_snackbar`, `awesome_snackbar_content`, `loading_animation_widget` | see `pubspec.yaml` |
| Localization | `flutter_localizations`, locale `ar_AE` | SDK |
| Font | Cairo, bundled in `custom_fonts/` | 7 weights |

## Repository layout

```
lib/
├── main.dart                  app entry, routes, theme, locale
├── components/                reusable widgets (app bar, buttons, cards, text fields)
├── models/user.dart           user model and JSON mapping
├── pages/
│   ├── splash_page.dart
│   ├── login_page.dart
│   ├── register_page.dart
│   ├── home_page.dart         service grid and profile
│   ├── services_page.dart     nearby services directory
│   ├── locations_page.dart
│   └── form_page.dart         emergency form, media capture and upload
├── providers/user_provider.dart
├── services/auth_services.dart sign up, login, profile, location permissions
├── service/                   one screen per service category
└── utils/                     API base URL, colours, helpers
assets/images/                 icons and artwork
custom_fonts/fonts/            Cairo font files
```

## Requirements

- Flutter 3.x with the Dart 3.3 SDK
- Android Studio or Xcode, plus a device or emulator
- A running instance of [tawariServices](https://github.com/ossmaahmed/tawariServices), reachable from the phone

## Getting started

1. Clone the app:

   ```bash
   git clone https://github.com/ossmaahmed/tawari.git
   cd tawari
   ```

2. Install the dependencies:

   ```bash
   flutter pub get
   ```

3. Point the app at your API. Open `lib/utils/constants.dart` and set `Constants.uri`:

   ```dart
   // Production API
   // static String uri = "https://tawari-backend.onrender.com";

   // Local API on the same machine as an emulator
   // static String uri = "http://localhost:3500";

   // Local API on your LAN: use your machine's IP, not localhost,
   // so a physical phone can reach it
   static String uri = "http://192.168.1.7:3500";
   ```

4. Run it:

   ```bash
   flutter run
   ```

The app asks for location, camera and microphone permissions the first time it needs them. Sending a report requires a location fix, because the request is useless to a dispatcher without coordinates.

## API used by the app

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/auth/signup` | Create an account |
| `POST` | `/auth/login` | Sign in, returns a JWT |
| `GET` | `/user` | Current profile, requires the bearer token |
| `PUT` | `/user` | Update profile and avatar |
| `PATCH` | `/user/changePassword` | Change password |
| `POST` | `/emergency` | Send an emergency report with media |

Every `/user` and `/emergency` call sends `Authorization: Bearer <token>`. See the backend repository for the full route table, the admin-only endpoints and the environment variables it needs.

## Data model

**User**: name, phone (unique), national ID (unique, 14 digits), hashed password, profile image, longitude, latitude, role (`user` | `manager` | `admin`).

**Emergency**: title (`fire` | `help` | `ambulance`), reporting user, dispatcher name, contact phone, longitude, latitude, media file name, media type (`image` | `video` | `audio`), resolved flag, timestamps.

## Roadmap

- Push notification to the desk instead of the dashboard polling
- Live map of open reports for the dispatcher
- Service directory driven by data instead of hard-coded screens
- Report history for the citizen, with the status of each request

## Author

**Osama Ahmed** ([@ossmaahmed](https://github.com/ossmaahmed))

## License

Academic project. The source is published for reference; contact the author before reuse.
