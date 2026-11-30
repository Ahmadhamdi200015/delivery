Delivery App
A Flutter-based delivery partner application built to help delivery staff manage assigned orders, update order progress, and work with location and map features. The app connects to a backend API and uses Firebase Cloud Firestore for delivery-location data.
Project note: This README was prepared from the available lib/ source code. The original pubspec.yaml, Android/iOS platform folders, backend source, and test files were not included in the supplied archive. Exact dependency versions, platform configuration, backend setup, and test coverage therefore need to be confirmed from the complete project.

1. Project Overview
The Delivery App is the delivery-agent side of an e-commerce delivery workflow. It provides screens and operations for handling orders from the store system.

Main capabilities found in the source code:
- Delivery-agent login.
- Password recovery flow (email check, verification, and reset screens/routes).
- View pending orders.
- Approve/accept an order.
- View accepted orders.
- View order details.
- Mark an order as completed.
- View archived orders.
- Manage delivery addresses and select a location on Google Maps.
- Display the customer destination and the delivery agent's current position on a map.
- Draw a route between the current position and the destination using Google Maps Directions API.
- Arabic and English localization.
- Local preference storage using SharedPreferences.
- Firebase initialization and a Firestore collection used for delivery-location data.
2. Technology Stack
Technology	Purpose
Flutter / Dart	Cross-platform mobile application
GetX	State management, navigation, and dependency injection
HTTP	REST API requests
Dartz	Either result handling in the API layer
Firebase Core	Firebase initialization
Cloud Firestore	Delivery-location data
Google Maps Flutter	Map display and markers
Geolocator	Device location and location stream
Flutter Polyline Points	Decode route polyline points
SharedPreferences	Local preference storage
GetX Translations	Arabic and English localization


Dependency versions: Not listed here because pubspec.yaml was not included in the supplied source archive. Check the repository's pubspec.yaml for the exact versions.
3. Requirements
Before running the project, install and configure:
- Flutter SDK and Dart SDK (use versions compatible with the project's pubspec.yaml).
- Android Studio or another supported Flutter IDE.
- Android SDK and an Android emulator or physical device.
- A Firebase project with the Android app registered.
- A Google Maps API key with the required Maps and Directions APIs enabled.
- Access to the backend API used by the store/delivery system.
- Location permission enabled on the test device.
For iOS builds, configure the iOS Firebase app, Google Maps key, and location permission descriptions in the iOS project.
4. Installation and Setup
4.1 Get the source code
git clone https://github.com/Ahmadhamdi200015/delivery.git
cd delivery
4.2 Install dependencies
flutter pub get
4.3 Configure the backend API
The API base URL and endpoint paths are centralized in:
lib/applink.dart
Update the server address and endpoint paths to match your deployed backend before running the app.

The supplied source currently contains a development/private-network server address and endpoint paths ending in .php. Replace these with the correct reachable API routes for the environment you intend to use. Do not publish private server addresses or credentials.
4.4 Configure Firebase
The app initializes Firebase in lib/main.dart using:
Firebase.initializeApp(
  options: DefaultFirebaseOptions.currentPlatform,
);
The supplied lib/firebase_options.dart contains generated Firebase client configuration for Android and iOS. If you use a different Firebase project, regenerate the configuration with FlutterFire CLI and replace it with the configuration for your own project.

Enable Cloud Firestore in the Firebase project and configure security rules so that each delivery agent can only access the location data they are authorized to read or write.

The current tracking controller writes location fields to a Firestore document using this structure:
delivery/
  {orderId}/
    lat
    long
    deliveryid
Do not put Firebase Admin SDK service-account credentials or private keys in the Flutter application. Any privileged Firebase operation should be performed by a trusted backend environment.
4.5 Configure Google Maps
The route helper is located at:
lib/core/funcation/getdecodepolyline.dart
Configure a valid Google Maps API key and enable the APIs required by the map and directions features. Restrict the key by Android package/SHA-1 and/or iOS bundle identifier, and restrict its API access. Avoid committing unrestricted keys to a public repository.
4.6 Configure location permissions
The app uses Geolocator to access the device's location. Verify that the required location permissions are declared in the Android and iOS platform configuration files, and request runtime permission where required.
4.7 Run the application
flutter run
For a release APK:
flutter build apk --release
For an Android App Bundle:
flutter build appbundle --release
5. Environment Variables and Secrets
The supplied Dart source does not show a complete environment-variable configuration. Before using this project in production:
- Move environment-specific API base URLs out of hard-coded source constants.
- Keep private credentials on the backend, never inside the Flutter app.
- Do not commit Firebase Admin service-account JSON files or private keys.
- Restrict Google Maps API keys to the required applications and APIs.
- Keep Firestore rules restrictive and validate access on the backend.
One possible approach for non-secret build configuration is Dart compile-time values:
flutter run --dart-define=API_BASE_URL=https://your-api.example.com
The application must be updated to read API_BASE_URL using String.fromEnvironment before this command has any effect. A --dart-define value embedded in a client app must not be treated as a secure place for secrets.
6. Application Workflow
Order management
1. The delivery agent signs in through the backend API.
2. The app requests pending orders from the backend.
3. The agent opens an order to review its details.
4. The agent approves/accepts the order.
5. Accepted orders are displayed in the accepted-orders section.
6. The agent can open the order's map screen and view the destination and current device position.
7. The agent marks the order as completed when delivery is finished.
8. Completed orders can be viewed in the archive section.
Location and tracking
- Geolocator provides the device's current position.
- Google Maps displays the destination and current-position markers.
- Google Maps Directions API is used to retrieve and decode a route polyline.
- The tracking controller writes lat, long, and deliveryid to the Firestore document associated with the order.
Important implementation detail: In the supplied tracking_controller.dart, the Firestore write is currently called once after a three-second delay. The device position stream updates the map marker, but the provided code does not show a continuous Firestore update loop or a Firestore listener in the customer app. For reliable live tracking between separate apps, implement periodic/on-change location writes and make the customer app subscribe to the matching Firestore document (with appropriate permissions and lifecycle handling).
7. Screenshots and Demo
Add screenshots or a short demo video to this section when available.

Suggested screenshots:
- Delivery-agent login.
- Pending orders.
- Accepted orders.
- Order details.
- Delivery tracking map.
- Archived orders.
Example Markdown for adding a screenshot after uploading it to the repository:
![Delivery tracking map](screenshots/tracking-map.png)
Demo video: Add a public demo link here when available.
8. Tests
No test files were included in the supplied lib/ archive, so test coverage could not be verified.

If the complete repository contains tests, run them with:
flutter test
For static analysis:
flutter analyze
Project Structure
lib/
├── binding/                 # GetX dependency bindings
├── controller/              # Application controllers
│   ├── address/             # Address and map controllers
│   ├── auth/                # Authentication controllers
│   └── orders/              # Pending, accepted, archived, details, tracking
├── core/
│   ├── class/               # API request helper
│   ├── constant/            # App constants, routes, theme, assets
│   ├── funcation/           # Helpers, status handling, maps, notifications
│   ├── localization/        # Arabic and English translations
│   ├── middleware/          # Navigation middleware
│   └── services/            # Shared services and local preferences
├── data/
│   ├── datasource/          # Remote and static data sources
│   └── model/               # Data models
├── view/
│   ├── screen/              # Application screens
│   └── widget/              # Reusable UI widgets
├── applink.dart             # Backend API endpoints
├── firebase_options.dart    # FlutterFire configuration
├── main.dart                # Application entry point
└── routes.dart              # GetX route definitions
Security Notice
Before making this repository public or using it in production, review all source files and Git history for exposed credentials. If a Firebase service-account private key has ever been committed, revoke it in Google Cloud/Firebase IAM and create a replacement on the server side. Removing the key from the latest file alone does not invalidate an exposed key or remove it from Git history.
Maintainer
Ahmad Hamdi Ibrahim Elkahlout

GitHub: Ahmadhamdi200015

Repository: delivery
