# 🚀 Aero Demo - Advanced Location Tracking & Geofencing

> **Real-time location tracking Android application with Firebase integration and intelligent geofencing capabilities**

[![Android](https://img.shields.io/badge/Platform-Android-green.svg)](https://android.com)
[![Kotlin](https://img.shields.io/badge/Language-Kotlin-blue.svg)](https://kotlinlang.org)
[![Firebase](https://img.shields.io/badge/Backend-Firebase-orange.svg)](https://firebase.google.com)
[![Maps](https://img.shields.io/badge/Maps-Google_Maps-red.svg)](https://developers.google.com/maps)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**A sophisticated Android application demonstrating real-time location tracking, geofencing, and Firebase integration with Google Maps for vehicle monitoring and location-based services.**

[Live Demo](#screenshots) • [Features](#-features) • [Installation](#-quick-start) • [Documentation](#-documentation) • [Contributing](#-contributing)

---

## ⚡ Quick Start

### Prerequisites
- **Android Studio** Arctic Fox (2020.3.1) or later
- **Android SDK** API level 29+ (Android 10+)
- **Google Maps API Key** from [Google Cloud Console](https://console.cloud.google.com)
- **Firebase Project** with Realtime Database enabled
- **JDK** 8 or higher

### Installation
```bash
# Clone the repository
git clone https://github.com/segx01/aero-demo.git
cd aero-demo

# Open in Android Studio
# File → Open → Select the project directory
```

### Firebase Setup
1. Create a new project in [Firebase Console](https://console.firebase.google.com)
2. Enable **Realtime Database** and **Authentication**
3. Download `google-services.json` and place in `app/` directory
4. Update database rules for GeoFire:
```json
{
  "rules": {
    "path": {
      "to": {
        "geofire": {
          ".read": "auth != null",
          ".write": "auth != null"
        }
      }
    }
  }
}
```

### Google Maps Setup
1. Get API key from [Google Cloud Console](https://console.cloud.google.com)
2. Enable **Maps SDK for Android** and **Places API**
3. Replace API key in `AndroidManifest.xml`:
```xml
<meta-data
    android:name="com.google.android.geo.API_KEY"
    android:value="YOUR_API_KEY_HERE" />
```

### Build & Run
```bash
# Build the project
./gradlew build

# Install on connected device
./gradlew installDebug
```

**✨ That's it! The app will launch with an interactive map showing real-time location tracking and geofencing zones.**

---

## 🌟 Features

### Core Capabilities
- **🎯 Real-time Location Tracking** - Continuous GPS monitoring with high accuracy positioning
- **⚡ Intelligent Geofencing** - Dynamic geofence creation and monitoring with customizable radius
- **🗺️ Interactive Google Maps** - Rich map interface with custom markers and animations
- **🔥 Firebase Integration** - Real-time data synchronization with Firebase Realtime Database
- **🛡️ GeoFire Implementation** - Advanced geospatial queries and location-based triggers
- **📱 Modern Android Architecture** - MVVM pattern with ViewBinding and Navigation Components

### Advanced Features
- **🚗 Vehicle Animation** - Smooth marker animations with bearing calculations
- **📍 Multi-point Geofencing** - Support for multiple geofence zones (Home1, Home2)
- **🔄 Automatic Location Updates** - Background location monitoring with optimized battery usage
- **💾 Persistent Storage** - Location data persistence with Firebase Realtime Database
- **🎨 Material Design UI** - Modern Android interface with bottom navigation
- **⚙️ Permission Management** - Comprehensive location permission handling

### What Makes This Special
- **Real-time Synchronization**: Multiple devices can track the same vehicle simultaneously
- **Battery Optimization**: Intelligent location update intervals to preserve battery life
- **Scalable Architecture**: Designed to handle multiple vehicles and geofences
- **Production Ready**: Comprehensive error handling and edge case management

---

## 📚 Documentation

### Architecture Overview

```mermaid
graph TB
    A[MainActivity] --> B[Google Maps]
    A --> C[Firebase Realtime DB]
    A --> D[Location Services]
    A --> E[GeoFire]
    
    B --> F[Marker Animation]
    B --> G[Camera Control]
    
    C --> H[Real-time Sync]
    C --> I[Data Persistence]
    
    D --> J[GPS Tracking]
    D --> K[Permission Management]
    
    E --> L[Geofence Monitoring]
    E --> M[Spatial Queries]
    
    subgraph "UI Layer"
        N[HomeFragment]
        O[ProfileFragment]
        P[LogsFragment]
        Q[AuthFragment]
    end
```

### Core Components

#### MainActivity
The central hub that orchestrates location tracking, map management, and Firebase integration:

```kotlin
class MainActivity : AppCompatActivity(), LocationListener, OnMapReadyCallback {
    private lateinit var fusedLocationClient: FusedLocationProviderClient
    private lateinit var gMap: GoogleMap
    private lateinit var locationUtils: LocationUtils
    
    // Vehicle tracking with predefined route
    private val carMovements = listOf(
        LatLng(30.047557, 31.238483),
        LatLng(30.048, 31.238),
        // ... more coordinates
    )
}
```

#### GeoFire Integration
Advanced geospatial functionality using Firebase GeoFire:

```kotlin
private fun setupGeoFire() {
    val geoFire = GeoFire(FirebaseDatabase.getInstance().getReference("path/to/geofire"))
    val geoQuery = geoFire.queryAtLocation(
        GeoLocation(30.056, 31.230),
        homeRadius
    )
    
    geoQuery.addGeoQueryEventListener(object : GeoQueryEventListener {
        override fun onKeyEntered(key: String?, location: GeoLocation?) {
            // Handle vehicle entering geofence
        }
        
        override fun onKeyExited(key: String?) {
            // Handle vehicle exiting geofence
        }
    })
}
```

#### Location Tracking
Efficient location management with battery optimization:

```kotlin
class LocationUtils(
    private val activity: MainActivity,
    private val permissionUtils: PermissionUtils,
    private val locationListener: LocationListener
) {
    private val locationRequest = LocationRequest.create().apply {
        interval = 5000
        fastestInterval = 2000
        priority = LocationRequest.PRIORITY_HIGH_ACCURACY
    }
}
```

### Key Features Implementation

#### Real-time Vehicle Animation
```kotlin
private fun animateCarMovement() {
    val startPosition = carMovements[currentMovementIndex]
    val endPosition = carMovements[currentMovementIndex + 1]
    
    // Calculate bearing for realistic rotation
    val bearing = getBearing(startPosition, endPosition)
    
    // Smooth animation with interpolation
    ValueAnimator.ofFloat(0f, 1f).apply {
        duration = 3000
        interpolator = LinearInterpolator()
        addUpdateListener { animation ->
            val fraction = animation.animatedValue as Float
            val newPosition = interpolate(startPosition, endPosition, fraction)
            carMarker?.position = newPosition
        }
    }.start()
}
```

#### Geofence Management
```kotlin
private fun createGeofence(location: LatLng, geofenceId: String) {
    val geoFire = GeoFire(FirebaseDatabase.getInstance().getReference("path/to/geofire"))
    val geoQuery = geoFire.queryAtLocation(
        GeoLocation(location.latitude, location.longitude),
        homeRadius
    )
    
    // Add visual indicator on map
    gMap.addCircle(
        CircleOptions()
            .center(location)
            .radius(homeRadius)
            .strokeColor(Color.BLUE)
            .fillColor(Color.parseColor("#220000FF"))
    )
}
```

---

## 🛠️ Development

### Project Structure
```
app/
├── src/main/java/com/segx01/testfirenase/
│   ├── MainActivity.kt                 # Main activity with map and location logic
│   ├── db/
│   │   └── User.kt                    # User data model
│   ├── receiver/
│   │   └── GeofenceBroadcastReceiver.kt # Geofence event handling
│   ├── ui/
│   │   ├── auth/                      # Authentication fragments
│   │   ├── home/                      # Home screen components
│   │   ├── logs/                      # Activity logs
│   │   └── profile/                   # User profile management
│   └── utils/
│       ├── LocationUtils.kt           # Location service management
│       ├── PermissionUtils.kt         # Permission handling utilities
│       └── activity/                  # Activity extension functions
├── src/main/res/
│   ├── layout/                        # XML layout files
│   ├── values/                        # Colors, strings, dimensions
│   └── drawable/                      # Icons and graphics
└── build.gradle                       # App-level dependencies
```

### Tech Stack
- **Frontend**: Android (Kotlin), XML Layouts, Material Design
- **Maps**: Google Maps SDK, Places API
- **Backend**: Firebase Realtime Database, Firebase Authentication
- **Location**: Android Location Services, FusedLocationProviderClient
- **Geospatial**: GeoFire library for Firebase
- **Architecture**: MVVM with ViewBinding, Navigation Components

### Dependencies
Key libraries and their purposes:

```gradle
// Core Android
implementation 'androidx.core:core-ktx:1.9.0'
implementation 'androidx.appcompat:appcompat:1.6.1'
implementation 'com.google.android.material:material:1.8.0'

// Navigation
implementation 'androidx.navigation:navigation-fragment-ktx:2.5.3'
implementation 'androidx.navigation:navigation-ui-ktx:2.5.3'

// Firebase
implementation 'com.google.firebase:firebase-database:20.1.0'
implementation 'com.google.firebase:firebase-auth:21.1.0'

// Google Maps & Location
implementation 'com.google.android.gms:play-services-maps:18.1.0'
implementation 'com.google.android.gms:play-services-location:21.0.1'

// GeoFire
implementation 'com.firebase:geofire-android:3.2.0'

// UI Enhancements
implementation 'com.intuit.ssp:ssp-android:1.0.6'
implementation 'com.intuit.sdp:sdp-android:1.0.6'
```

### Development Setup
1. **Clone and Setup**:
```bash
git clone https://github.com/segx01/aero-demo.git
cd aero-demo
```

2. **Android Studio Configuration**:
   - Import project
   - Sync Gradle files
   - Configure emulator or connect physical device

3. **API Keys Configuration**:
   - Add Google Maps API key to `AndroidManifest.xml`
   - Place `google-services.json` in app directory
   - Ensure Firebase project is properly configured

4. **Permissions Setup**:
   The app requires several location-related permissions:
```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
<uses-permission android:name="android.permission.INTERNET" />
```

### Testing
```bash
# Unit tests
./gradlew test

# Instrumented tests (requires connected device)
./gradlew connectedAndroidTest

# Generate test coverage report
./gradlew jacocoTestReport
```

---

## 🔧 Configuration

### Firebase Configuration
Update your Firebase Realtime Database rules:

```json
{
  "rules": {
    "path": {
      "to": {
        "geofire": {
          ".read": "auth != null",
          ".write": "auth != null",
          ".indexOn": ["g"]
        }
      }
    },
    "users": {
      "$uid": {
        ".read": "$uid === auth.uid",
        ".write": "$uid === auth.uid"
      }
    }
  }
}
```

### Google Maps Styling
Customize map appearance by modifying the map style in `MainActivity`:

```kotlin
override fun onMapReady(googleMap: GoogleMap) {
    gMap = googleMap
    
    // Apply custom map styling
    try {
        val success = gMap.setMapStyle(
            MapStyleOptions.loadRawResourceStyle(this, R.raw.map_style)
        )
        if (!success) {
            Log.e("Maps", "Style parsing failed.")
        }
    } catch (e: Resources.NotFoundException) {
        Log.e("Maps", "Can't find style. Error: ", e)
    }
}
```

### Geofence Customization
Modify geofence parameters in `MainActivity`:

```kotlin
// Geofence configuration
private val homeRadius = 100.0  // meters
private val home1 = LatLng(30.055, 31.230)
private val home2 = LatLng(30.052, 31.235)

// Location update intervals
private val locationRequest = LocationRequest.create().apply {
    interval = 5000        // 5 seconds
    fastestInterval = 2000 // 2 seconds
    priority = LocationRequest.PRIORITY_HIGH_ACCURACY
}
```

---

## 📊 Performance Considerations

### Battery Optimization
- **Smart Location Updates**: Adjustable intervals based on movement
- **Geofence Efficiency**: Uses native Android geofencing when possible
- **Background Processing**: Minimal background activity when app is not visible

### Network Efficiency
- **Firebase Offline**: Supports offline data with automatic sync
- **Map Caching**: Google Maps handles tile caching automatically
- **Data Compression**: Minimal data structure for location updates

### Memory Management
- **Lifecycle Awareness**: Proper cleanup of location listeners
- **Marker Management**: Efficient marker creation and destruction
- **View Binding**: Automatic view cleanup preventing memory leaks

---

## 🚀 Deployment

### Building Release APK
```bash
# Generate signed APK
./gradlew assembleRelease

# Generate App Bundle (recommended for Play Store)
./gradlew bundleRelease
```

### Production Checklist
- [ ] Remove debug API keys and replace with production keys
- [ ] Enable ProGuard/R8 obfuscation
- [ ] Test on multiple device configurations
- [ ] Verify Firebase security rules
- [ ] Configure Google Play Console app signing
- [ ] Test location permissions on Android 11+

### Environment Configuration
Create different build variants for staging and production:

```gradle
android {
    buildTypes {
        debug {
            applicationIdSuffix ".debug"
            debuggable true
        }
        staging {
            applicationIdSuffix ".staging"
            debuggable false
            minifyEnabled true
        }
        release {
            minifyEnabled true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
}
```

---

## 🆘 Troubleshooting

### Common Issues

**Location permissions not working on Android 11+**
```kotlin
// Request background location permission separately
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
    requestPermissions(arrayOf(
        Manifest.permission.ACCESS_BACKGROUND_LOCATION
    ), BACKGROUND_LOCATION_REQUEST_CODE)
}
```

**Firebase connection issues**
- Verify `google-services.json` is in the correct directory
- Check Firebase project configuration
- Ensure internet connectivity

**Google Maps not displaying**
- Verify API key is correctly set in `AndroidManifest.xml`
- Enable Maps SDK for Android in Google Cloud Console
- Check for SHA-1 fingerprint configuration

**GeoFire queries not working**
- Ensure Firebase Realtime Database rules allow read/write access
- Verify GeoFire data structure in Firebase console
- Check for proper indexing with `.indexOn: ["g"]`

### Debug Mode
Enable debug logging by adding to your `MainActivity`:

```kotlin
companion object {
    private const val TAG = "AeroDemo"
    private const val DEBUG = BuildConfig.DEBUG
}

private fun debugLog(message: String) {
    if (DEBUG) {
        Log.d(TAG, message)
    }
}
```

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2024 Aero Demo

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

---

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### Development Process
1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### Code Style
- Follow [Kotlin Coding Conventions](https://kotlinlang.org/docs/coding-conventions.html)
- Use [ktlint](https://ktlint.github.io/) for consistent formatting
- Write meaningful commit messages
- Include unit tests for new features

### Reporting Issues
Please use the [GitHub issue tracker](https://github.com/segx01/aero-demo/issues) to report bugs or request features.

---

## 🙏 Acknowledgments

- **Firebase Team** for excellent real-time database services
- **Google Maps Platform** for comprehensive mapping solutions  
- **GeoFire Contributors** for powerful geospatial capabilities
- **Android Open Source Project** for the robust mobile platform
- **Kotlin Team** for the modern programming language

---

## 📞 Support

- 📖 **Documentation**: [Wiki](https://github.com/segx01/aero-demo/wiki)
- 🐛 **Bug Reports**: [Issues](https://github.com/segx01/aero-demo/issues)
- 💬 **Discussions**: [GitHub Discussions](https://github.com/segx01/aero-demo/discussions)
- 📧 **Email**: support@aerodemo.com

---

<div align="center">

**Made with ❤️ for the Android developer community**

[⭐ Star this project](https://github.com/segx01/aero-demo) if you find it useful!

</div>