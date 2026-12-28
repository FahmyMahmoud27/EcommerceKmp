# EcommerceKmp

A cross-platform E-Commerce mobile application built with **Kotlin Multiplatform** and **Compose Multiplatform**, targeting Android and iOS from a shared Kotlin codebase.

## Overview

EcommerceKmp is a mobile shopping application designed to provide a consistent shopping experience across Android and iOS.

The project follows **Clean Architecture** and **MVVM**, with shared UI, business logic, networking, and data management across platforms, while keeping platform-specific entry points and integrations where needed.

### Key Highlights

- Cross-platform UI using Compose Multiplatform.
- Shared business logic and data layer.
- Clean Architecture with clear separation of responsibilities.
- MVVM architecture with Kotlin Coroutines and StateFlow.
- Dependency injection using Koin.
- REST API integration using Ktor Client.
- Local session persistence using DataStore Preferences.

## Features

### Authentication
- Splash screen with automatic session validation.
- Sign in using email and password.
- Password visibility toggle.
- Error handling with Snackbar messages.
- Persisting authentication tokens locally.

### Home
- Promotional banner carousel.
- Browse product categories.
- Featured products displayed in a grid.
- Product ratings and prices.
- Wishlist actions.
- Quick add-to-cart functionality.

### Categories & Products
- Browse categories and subcategories.
- View products by category.
- Product details screen.
- Product image slider.
- Product descriptions and pricing.
- Color and size selection.
- Quantity controls.

### Wishlist
- Dedicated wishlist screen.
- Add and remove products.
- Immediate UI updates.
- Move wishlist items to the shopping cart.

### Shopping Cart
- View cart items and product details.
- Increase or decrease item quantities.
- Remove products from the cart.
- Calculate the total price.

## Tech Stack

| Technology | Purpose |
|---|---|
| Kotlin | Primary programming language |
| Kotlin Multiplatform | Cross-platform development |
| Compose Multiplatform | Shared UI |
| Material 3 | UI components and styling |
| Clean Architecture | Project architecture |
| MVVM | Presentation architecture |
| Coroutines & Flow | Asynchronous programming and reactive state |
| Koin | Dependency injection |
| Ktor Client | Networking |
| Kotlinx Serialization | JSON serialization |
| DataStore Preferences | Local session persistence |
| Coil 3 | Image loading |
| Navigation Compose | App navigation |

## Architecture

The project follows **Clean Architecture** with a clear separation between the presentation, domain, and data layers.

### Architecture Diagram

```mermaid
flowchart TB
    subgraph Platforms["Target Platforms"]
        Android["Android App"]
        iOS["iOS App"]
    end

    subgraph Shared["Shared Kotlin Module"]
        subgraph Presentation["Presentation Layer"]
            UI["Compose Multiplatform UI"]
            VM["ViewModels"]
            State["UI State & Events"]
            UI --> VM
            VM --> State
        end

        subgraph Domain["Domain Layer"]
            UseCases["Use Cases"]
            RepositoryInterface["Repository Interfaces"]
            UseCases --> RepositoryInterface
        end

        subgraph Data["Data Layer"]
            RepositoryImpl["Repository Implementations"]
            Remote["Remote Data Source"]
            Local["Local Data Source"]
            RepositoryImpl --> Remote
            RepositoryImpl --> Local
        end

        subgraph Infrastructure["Infrastructure"]
            Ktor["Ktor Client"]
            DataStore["DataStore Preferences"]
        end

        VM --> UseCases
        RepositoryInterface -. implemented by .-> RepositoryImpl
        Remote --> Ktor
        Local --> DataStore
    end

    API["E-Commerce REST API"]

    Android --> UI
    iOS --> UI
    Ktor --> API
```

### Main Layers

- **UI Layer:** Compose screens, UI states, and user events.  
- **Domain Layer:** Business logic, use cases, and repository contracts.
- **Data Layer:** Repository implementations, API communication, and data handling.
- **Network Layer:** Ktor Client configuration and HTTP requests.
- **DI Layer:** Dependency registration and injection using Koin.

### State Management

- ViewModels expose UI state through `StateFlow`.
- UI interactions are handled through typed events.
- A `Resource` wrapper represents Idle, Loading, Success, and Error states.
- Kotlin Coroutines handle asynchronous operations.

### Platform Support

- **Android:** Native Android application entry point and platform-specific implementations.
- **iOS:** Swift-based application entry point hosting the shared Compose UI.
- **Shared:** Common UI, application logic, networking, and data management.

## Project Structure

```text
EcommerceKmp/
│  
├── androidApp/
│   └── src/
│
├── iosApp/
│   └── iosApp/
│       ├── iOSApp.swift
│       └── ContentView.swift
│
├── shared/
│   └── src/
│       ├── commonMain/
│       │   ├── composeResources/
│       │   └── kotlin/
│       │       └── com/route/ecommercekmp/
│       │           ├── App.kt
│       │           ├── AppRoutes.kt
│       │           ├── feature/
│       │           │   ├── auth/
│       │           │   ├── commerce/
│       │           │   ├── common/
│       │           │   └── di/
│       │           └── network/
│       │
│       ├── androidMain/
│       └── iosMain/
│
├── docs/
├── gradle/
│   └── libs.versions.toml
│
├── build.gradle.kts
└── settings.gradle.kts
```

## Getting Started

### Prerequisites

- Android Studio with Kotlin Multiplatform support.
- JDK 11 or newer.
- Xcode 15 or newer for iOS development.
- An Android emulator or physical device.
- A macOS environment for building and running the iOS application.

### API Configuration

The application uses the Route Egypt E-Commerce API:

```text
https://ecommerce.routemisr.com/api/
```

### Run on Android

1. Clone the repository:

```bash
git clone https://github.com/FahmyMahmoud27/EcommerceKmp.git
```

2. Open the project in Android Studio.
3. Allow Gradle to sync.
4. Select the `androidApp` run configuration.
5. Run the application on an emulator or Android device.

### Run on iOS

1. Open `iosApp/iosApp.xcodeproj` in Xcode.
2. Select an iOS simulator or connected device.
3. Build and run the application.

## Future Improvements

The following features are planned or still under development:

- User registration.
- Profile management.
- Order history.
- Checkout and payment integration.
- Shipping and address management.
- Unit testing for ViewModels, use cases, and repositories.

## Author

**Fahmy Mahmoud**

- GitHub: [FahmyMahmoud27](https://github.com/FahmyMahmoud27)
- LinkedIn: [Fahmy Mahmoud](https://www.linkedin.com/in/fahmy-mahmoud-b936a5229/)
- Email: [fahmy.14.mahmoud@gmail.com](mailto:fahmy.14.mahmoud@gmail.com)

---

If you find this project interesting, feel free to explore the repository and its implementation.
