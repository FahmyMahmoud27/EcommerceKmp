# EcommerceKmp

A cross-platform E-Commerce mobile application built with **Kotlin Multiplatform** and **Compose Multiplatform**, targeting Android and iOS through a shared Kotlin codebase.

## Overview

EcommerceKmp is a mobile shopping application that provides a consistent shopping experience across Android and iOS.

The project follows **Clean Architecture** and **MVI (Model-View-Intent)**, with shared UI and application logic across platforms while maintaining platform-specific entry points and integrations.

### Key Highlights

- Cross-platform UI with Compose Multiplatform.
- Shared business logic and data management.
- Clean Architecture with separated application layers.
- MVI architecture with unidirectional data flow.
- Reactive state management using Kotlin Coroutines and StateFlow.
- Dependency injection using Koin.
- REST API integration using Ktor Client.
- Local session persistence using DataStore Preferences.

## Features

### Authentication
- Splash screen with automatic session validation.
- Sign in using email and password.
- Password visibility toggle.
- Error handling with Snackbar messages.
- Authentication token persistence.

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
| Clean Architecture | Software architecture |
| MVI | Presentation architecture |
| Coroutines & Flow | Asynchronous programming and reactive state |
| Koin | Dependency injection |
| Ktor Client | Networking |
| Kotlinx Serialization | JSON serialization |
| DataStore Preferences | Local session persistence |
| Coil 3 | Image loading |
| Navigation Compose | App navigation |

## Architecture

The project follows **Clean Architecture** and **MVI (Model-View-Intent)** to maintain separation of concerns and a predictable, unidirectional data flow.

### Architecture Diagram

```mermaid
flowchart TB
    subgraph Platforms["Target Platforms"]
        Android["Android App"]
        iOS["iOS App"]
    end

    subgraph Shared["Shared Kotlin Module"]

        subgraph Presentation["Presentation Layer - MVI"]
            UI["Compose Multiplatform UI"]
            Intent["User Intents / Events"]
            ViewModel["ViewModel"]
            State["UI State"]

            UI --> Intent
            Intent --> ViewModel
            ViewModel --> State
            State --> UI
        end

        subgraph Domain["Domain Layer"]
            UseCases["Use Cases"]
            RepositoryContract["Repository Interfaces"]
            UseCases --> RepositoryContract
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

            Remote --> Ktor
            Local --> DataStore
        end

        ViewModel --> UseCases
        RepositoryContract -.-> RepositoryImpl
    end

    API["E-Commerce REST API"]

    Android --> UI
    iOS --> UI
    Ktor --> API
```

### Architecture Layers

- **Presentation Layer:** Compose screens, ViewModels, UI states, and user intents.
- **Domain Layer:** Business logic, use cases, and repository contracts.
- **Data Layer:** Repository implementations and data handling.
- **Network Layer:** Ktor Client configuration and REST API communication.
- **DI Layer:** Dependency registration and injection using Koin.

### MVI & State Management

The application uses the Model-View-Intent pattern:

1. **View:** Displays the current UI state.
2. **Intent:** Represents user actions and interactions.
3. **ViewModel:** Processes intents and updates the application state.
4. **State:** Exposes the latest UI state through StateFlow.

Additional implementation details:

- Unidirectional data flow.
- Kotlin Coroutines for asynchronous operations.
- StateFlow for reactive UI updates.
- Typed UI events.
- A Resource wrapper representing Idle, Loading, Success, and Error states.

## Project Structure

```text
EcommerceKmp/
├── androidApp/                                 # Android entry module
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       └── res/                                # Launcher icons & resources
├── iosApp/                                     # iOS Xcode project module
│   ├── Configuration/
│   │   └── Config.xcconfig
│   ├── iosApp.xcodeproj/
│   │   └── project.pbxproj
│   └── iosApp/
│       ├── Assets.xcassets/
│       ├── ContentView.swift                   # Hosts ComposeUIViewController
│       ├── Info.plist
│       └── iOSApp.swift                        # Swift entry point
├── shared/                                     # Shared Kotlin Multiplatform module
│   ├── build.gradle.kts
│   └── src/
│       ├── androidMain/                        # Android-specific platform code
│       │   └── kotlin/com/route/ecommercekmp/
│       │       ├── MainActivity.kt             # Android Activity entry point
│       │       ├── Platform.android.kt
│       │       └── feature/di/common/
│       │           └── commonModule.android.kt # Android DataStore instance
│       ├── iosMain/                            # iOS-specific platform code
│       │   └── kotlin/com/route/ecommercekmp/
│       │       ├── MainViewController.kt       # Exports ComposeUIViewController to iOS
│       │       ├── Platform.ios.kt
│       │       └── feature/di/common/
│       │           └── commonModule.ios.kt     # iOS DataStore instance (NSDocumentDirectory)
│       ├── androidHostTest/                    # Android JVM unit tests
│       │   └── kotlin/com/route/ecommercekmp/
│       │       └── SharedLogicAndroidHostTest.kt
│       ├── iosTest/                            # iOS target unit tests
│       │   └── kotlin/com/route/ecommercekmp/
│       │       └── SharedLogicIOSTest.kt
│       └── commonMain/                         # Shared Kotlin & Compose UI code
│           ├── composeResources/               # Drawables & shared icons
│           │   └── drawable/
│           └── kotlin/com/route/ecommercekmp/
│               ├── App.kt                      # Root Composable & NavHost
│               ├── AppRoutes.kt                # Type-safe navigation destinations
│               ├── Greeting.kt
│               ├── GreetingUtil.kt
│               ├── Platform.kt
│               └── feature/
│                   ├── Colors.kt               # Application color scheme
│                   ├── auth/                   # Authentication Feature
│                   │   ├── data/repositories/auth_repository/
│                   │   │   ├── AuthRepositoryImpl.kt
│                   │   │   └── data_source/auth_remote_data_source/
│                   │   │       ├── AuthRemoteDataSource.kt
│                   │   │       └── AuthRemoteDataSourceImpl.kt
│                   │   ├── domain/
│                   │   │   ├── repositories/AuthRepository.kt
│                   │   │   └── usecase/LoginUseCase.kt
│                   │   └── ui/
│                   │       ├── components/     # CustomTextField & CustomButton
│                   │       ├── screens/login/  # LoginView, LoginViewModel, LoginStates
│                   │       └── utils/Resource.kt # Generic Idle/Loading/Success/Error wrapper
│                   ├── commerce/               # Core Commerce Feature
│                   │   ├── data/
│                   │   │   ├── mappers/        # Cart, Category, Product, Wishlist Mappers
│                   │   │   └── repositories/   # Cart, Home & Wishlist Repositories & DataSources
│                   │   ├── domain/
│                   │   │   ├── model/          # Cart, Category, Product entities
│                   │   │   ├── repositories/   # Domain Repository interfaces
│                   │   │   └── usecase/        # UseCases (GetCategories, GetProducts, etc.)
│                   │   └── ui/screen/
│                   │       ├── cart/           # Cart screen & composable components
│                   │       │   ├── CartContent.kt
│                   │       │   ├── CartHeader.kt
│                   │       │   ├── CartItemRow.kt
│                   │       │   ├── CartTotalBar.kt
│                   │       │   ├── CartView.kt
│                   │       │   ├── CartViewModel.kt
│                   │       │   └── QuantityControl.kt
│                   │       ├── main_bottom_nav_view/ # Bottom Navigation & 4 Tabs
│                   │       │   ├── MainBottomNavView.kt
│                   │       │   └── tabs/
│                   │       │       ├── categories_tab/ # CategoriesTabView & Subcategories
│                   │       │       ├── home_tab/       # HomeTabView, Carousel & Product Grid
│                   │       │       ├── profile/        # ProfileTabView
│                   │       │       └── wish_list/      # WishListTabView & WishlistItemRow
│                   │       ├── product_details/ # Product Details screen & ViewModel
│                   │       ├── products/       # Products screen & ViewModel
│                   │       └── splash/         # Splash screen & Token validation check
│                   ├── common/
│                   │   ├── composables/ModifierExt.kt
│                   │   └── utils/Exceptions.kt
│                   ├── di/                     # Koin Injection Modules
│                   │   ├── auth/AuthModule.kt
│                   │   ├── commerce/CommerceModule.kt
│                   │   └── common/commonModule.kt
│                   └── network/                # Ktor Client & DTO Models
│                       ├── Api.kt              # Ktor client setup & Token Header Interceptor
│                       ├── request/            # Request payloads (Login, Cart, Wishlist)
│                       └── response/           # Response DTOs (Cart, Categories, Products)
├── docs/                                       # Project documentation
│   ├── README.md
│   ├── apis.md
│   ├── architecture.md
│   ├── build-and-run.md
│   ├── file-naming.md
│   ├── git.md
│   ├── known-issues.md
│   ├── login-feature.md
│   ├── project-structure.md
│   ├── testing.md
│   └── theming.md
├── gradle/
│   ├── libs.versions.toml                      # Centralized dependencies catalog
│   ├── gradle-daemon-jvm.properties
│   └── wrapper/
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
├── .gitignore
├── README.md                                   # Root project README file
├── build.gradle.kts                            # Root build configuration
├── gradle.properties                           # Gradle build flags & parameters
├── gradlew                                     # Unix Gradle wrapper executable
├── gradlew.bat                                 # Windows Gradle wrapper script
└── settings.gradle.kts                         # Subproject inclusion & settings
```

## Platform Support

- **Android:** Native Android application entry point and platform-specific implementations.
- **iOS:** Swift-based application entry point hosting the shared Compose UI.
- **Shared Module:** Common UI, business logic, networking, and data management.

## Getting Started

### Prerequisites

- Android Studio with Kotlin Multiplatform support.
- JDK 11 or newer.
- Xcode 15 or newer for iOS development.
- An Android emulator or physical device.
- macOS environment for building and running the iOS application.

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
