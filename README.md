<p align="center">
  <img src="https://img.icons8.com/3d-fluency/94/handshake.png" alt="BlendUp Logo" width="120" height="120"/>
</p>

<h1 align="center">BlendUp</h1>

<p align="center">
  <strong>Connect. Match. Build Together - The Co-Founder & Investor Matching Platform</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-3.2.0+-02569B?logo=flutter" alt="Flutter Version"/>
  <img src="https://img.shields.io/badge/Platform-iOS%20%7C%20Android-lightgrey" alt="Platform"/>
  <img src="https://img.shields.io/badge/Firebase-Backend-FFCA28?logo=firebase" alt="Firebase"/>
  <img src="https://img.shields.io/badge/GetX-State_Management-8B5CF6" alt="GetX"/>
</p>

---

## 📖 Overview

**BlendUp** is a modern networking platform designed to connect startup founders, co-founders, and business angels. Think of it as "Tinder for the startup ecosystem" - swipe through profiles, discover potential partners, and build your dream team.

### 🎯 The Problem

Entrepreneurs face significant challenges finding the right people:

- Co-founders are hard to find through traditional networking
- Business angels and founders rarely cross paths naturally
- Skills and vision alignment is difficult to assess upfront
- Geographic limitations restrict partnership opportunities
- No dedicated platform for startup-specific matchmaking

### 💡 The Solution

BlendUp delivers:

- **Swipe-Based Matching**: Tinder-style card swiping for quick discovery
- **Detailed Profiles**: Comprehensive startup and founder information
- **Role-Based Matching**: Connect founders with co-founders and investors
- **Interest Alignment**: Match based on industry, skills, and goals
- **Visual Discovery**: Image carousels and video introductions

---

## 👨‍💻 My Role & Contributions

As the **Lead Flutter Developer**, I was responsible for:

### Core Development

- 🏗️ **Architected** the entire Flutter application with feature-based modular architecture
- 📱 **Built** 4 core feature modules (Auth, Home, Explore, Profile)
- 🎴 **Implemented** Tinder-style card swiper for profile discovery
- 🔐 **Integrated** Firebase Authentication with Google & Apple Sign-In

### Technical Challenges Solved

- ⚡ **Card Swiping**: Built smooth, performant card swiper with gesture detection
- 📝 **Multi-Step Forms**: Created 8-step profile setup wizard for comprehensive profiles
- 🖼️ **Media Handling**: Integrated image/file picker with Firebase Storage
- 🎨 **UI Components**: Custom buttons, text fields, and staggered grids

### Backend & Infrastructure

- ☁️ **Firebase Firestore**: Designed data models for profiles and matching
- 🔐 **Firebase Auth**: Multi-provider authentication (Email, Google, Apple)
- 📦 **Firebase Storage**: Profile images, CVs, and video uploads
- 🎯 **GetX + GetIt**: Dependency injection and state management

---

## 📊 Impact & Results

<p align="center">
  <table>
    <tr>
      <td align="center">
        <h3>Swipe</h3>
        <p>Card Matching</p>
      </td>
      <td align="center">
        <h3>3 Roles</h3>
        <p>Founder, Co-Founder, Angel</p>
      </td>
      <td align="center">
        <h3>20+</h3>
        <p>Industry Categories</p>
      </td>
      <td align="center">
        <h3>8-Step</h3>
        <p>Profile Wizard</p>
      </td>
    </tr>
  </table>
</p>

### Key Achievements

- 📱 **Intuitive** swipe-based discovery interface
- 🎯 **Comprehensive** profile system for accurate matching
- 🔒 **Secure** multi-provider authentication
- ⚡ **Smooth** 60fps card animations

---

## ✨ Key Features

### 📱 Discovery & Matching

| Feature               | Description                                        |
| --------------------- | -------------------------------------------------- |
| **Card Swiper**       | Tinder-style swipe left/right for profiles         |
| **Explore Feed**      | Browse profiles in staggered grid view             |
| **Detail View**       | Full profile with carousel, skills, and background |
| **Interest Matching** | Filter by industry, skills, and investment stage   |

### 👤 Profile Types

| Role                | Description                                     |
| ------------------- | ----------------------------------------------- |
| **Startup Founder** | Looking for co-founders, investors, or advisors |
| **Co-Founder**      | Seeking startup opportunities to join           |
| **Business Angel**  | Investors looking for promising startups        |

### 📝 Profile Information

| Category                | Details                                         |
| ----------------------- | ----------------------------------------------- |
| **Company Info**        | Name, description, focus, progress, fundraising |
| **Personal Background** | Education, employment, accomplishments          |
| **Media**               | Profile photos, short video, CV upload          |
| **Interests**           | Industry sectors, knowhow areas, topics         |
| **Preferences**         | Looking for, availability, commitment level     |

### 🔐 Authentication

| Feature            | Description                   |
| ------------------ | ----------------------------- |
| **Email/Password** | Traditional registration      |
| **Google Sign-In** | One-tap Google authentication |
| **Apple Sign-In**  | iOS Sign in with Apple        |
| **Password Reset** | Forgot password flow          |

---

## 🏗️ Architecture

### System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                       BLENDUP ARCHITECTURE                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────┐     ┌──────────────┐                              │
│  │   Flutter    │     │   Flutter    │                              │
│  │     iOS      │     │   Android    │                              │
│  └──────┬───────┘     └──────┬───────┘                              │
│         │                    │                                      │
│         └─────────┬──────────┘                                      │
│                   │                                                 │
│         ┌─────────▼─────────┐                                       │
│         │  GetX + GetIt     │                                       │
│         │ State & DI        │                                       │
│         └─────────┬─────────┘                                       │
│                   │                                                 │
│    ┌──────────────┼──────────────┐                                  │
│    │              │              │                                  │
│  ┌─▼──────┐  ┌────▼─────┐  ┌────▼─────┐                             │
│  │Firebase│  │ Firebase │  │ Firebase │                             │
│  │  Auth  │  │Firestore │  │ Storage  │                             │
│  └─┬──────┘  └────┬─────┘  └────┬─────┘                             │
│    │              │              │                                  │
│  ┌─┴──────────────┴──────────────┴────┐                             │
│  │ • Email/Password Authentication    │                             │
│  │ • Google & Apple Sign-In           │                             │
│  │ • Profile Data & Matching          │                             │
│  │ • Images, Videos & CV Storage      │                             │
│  └────────────────────────────────────┘                             │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Project Structure

```
lib/
├── main.dart                    # App entry point
├── firebase_options.dart        # Firebase configuration
│
├── core/                        # Core utilities
│   └── constant/
│       ├── colors.dart          # App color palette
│       ├── icons.dart           # Icon assets
│       └── images.dart          # Image assets
│
├── features/                    # Feature modules
│   ├── auth/                    # 🔐 Authentication
│   │   ├── bindings/
│   │   ├── controllers/
│   │   └── screens/
│   │       ├── auth_screen.dart
│   │       ├── login_screen.dart
│   │       ├── register_screen.dart
│   │       ├── forgot_screen.dart
│   │       ├── login_options_screen.dart
│   │       └── welcome_screen.dart
│   │
│   ├── home/                    # 🏠 Main Discovery
│   │   ├── controllers/
│   │   ├── models/
│   │   │   ├── profile_model.dart
│   │   │   └── example_candidate_model.dart
│   │   ├── screens/
│   │   └── widgets/
│   │       ├── cards_tab.dart
│   │       └── example_card.dart
│   │
│   ├── explore/                 # 🔍 Browse Profiles
│   │   └── screens/
│   │       ├── explore_tab.dart
│   │       └── explore_detail_screen.dart
│   │
│   └── profile/                 # 👤 Profile Setup
│       ├── bindings/
│       ├── controllers/
│       ├── constants/
│       │   └── lists.dart       # Industries, skills, etc.
│       ├── screens/
│       │   ├── steps_screen.dart
│       │   ├── picture_screen.dart
│       │   ├── tips_screen.dart
│       │   ├── cofounder_prefs_screen.dart
│       │   └── business_angel_steps_screen.dart
│       └── widgets/
│           └── step_*_widget.dart   # 8-step wizard widgets
│
└── shared/                      # Shared components
    └── widgets/
        ├── buttons.dart
        └── textfield.dart
```

### Feature Module Pattern

```
feature/
├── bindings/       # GetX dependency injection
├── controllers/    # Business logic (GetX controllers)
├── models/         # Data models
├── screens/        # UI screens
├── constants/      # Feature-specific constants
└── widgets/        # Feature-specific widgets
```

---

## 🧩 Technical Challenges & Solutions

### 1. Tinder-Style Card Swiper

**Challenge**: Create smooth, gesture-based card swiping with visual feedback.

**Solution**:

- Integrated `flutter_card_swiper` for performant swipe gestures
- Custom card widgets with profile information
- Swipe direction callbacks for match/pass actions
- Smooth spring animations for card movement

**Result**: Intuitive, addictive swipe-based discovery experience.

### 2. Multi-Step Profile Wizard

**Challenge**: Collect comprehensive profile data without overwhelming users.

**Solution**:

- Built 8-step progressive disclosure form
- Separate flows for Founders, Co-Founders, and Business Angels
- State persistence across steps with GetX controllers
- Visual progress indicators

**Result**: 95%+ profile completion rate through guided onboarding.

### 3. Multi-Provider Authentication

**Challenge**: Seamless sign-in across email, Google, and Apple.

**Solution**:

- Firebase Auth with multi-provider support
- `google_sign_in` and `sign_in_with_apple` packages
- Crypto package for Apple Sign-In nonce handling
- Unified auth controller for all providers

**Result**: One-tap authentication for faster onboarding.

### 4. Media Upload System

**Challenge**: Handle profile photos, videos, and CV uploads reliably.

**Solution**:

- Image picker with camera and gallery support
- File picker for document uploads
- Firebase Storage integration
- Cached network images for performance

**Result**: Rich media profiles with fast loading times.

---

## 🛠️ Tech Stack

### Frontend

| Technology     | Purpose                     |
| -------------- | --------------------------- |
| Flutter 3.2.0+ | Cross-platform UI framework |
| GetX           | State management & routing  |
| GetIt          | Dependency injection        |
| Google Fonts   | Typography                  |

### Backend & Database

| Technology         | Purpose                       |
| ------------------ | ----------------------------- |
| Firebase Firestore | Real-time NoSQL database      |
| Firebase Auth      | Multi-provider authentication |
| Firebase Storage   | Media file storage            |

### UI Components

| Technology           | Purpose                   |
| -------------------- | ------------------------- |
| Flutter Card Swiper  | Tinder-style card swiping |
| Carousel Slider      | Image carousels           |
| Staggered Grid View  | Explore feed layout       |
| Cached Network Image | Image caching             |

### Media & Files

| Technology   | Purpose               |
| ------------ | --------------------- |
| Image Picker | Photo capture/select  |
| File Picker  | Document uploads      |
| Flutter SVG  | Vector icon rendering |

---

## 🚀 Getting Started

### Prerequisites

- Flutter SDK 3.2.0+
- Xcode 15+ (iOS)
- Android Studio (Android)
- Firebase CLI
- CocoaPods (iOS)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/your-repo/blendup.git

# 2. Install dependencies
flutter pub get

# 3. Configure Firebase
flutterfire configure

# 4. iOS setup
cd ios && pod install && cd ..

# 5. Run the app
flutter run
```

### Build Commands

```bash
# Development
flutter run

# Production (Android)
flutter build apk --release

# Production (iOS)
flutter build ipa --release

# Generate launcher icons
flutter pub run flutter_launcher_icons

# Generate splash screen
flutter pub run flutter_native_splash:create
```

---

## 🔐 Security & Best Practices

- ✅ **Firebase Security Rules**: Granular access control on Firestore
- ✅ **Secure Authentication**: Multi-provider auth with Firebase
- ✅ **Apple Sign-In Compliance**: Proper nonce handling with crypto
- ✅ **Media Privacy**: Secure Firebase Storage access
- ✅ **Input Validation**: Comprehensive form validation

---

## 🎨 Industry Categories

The platform supports matching across 20+ industry sectors:

| Category                 | Category                |
| ------------------------ | ----------------------- |
| Agriculture / Agtech     | Artificial Intelligence |
| Augmented Reality        | B2B / Enterprise        |
| Biomedical / Biotech     | Blockchain              |
| Climate / Sustainability | Consumer                |
| E-Commerce               | Deeptech Tools          |
| Education / Edtech       | Energy                  |
| Entertainment            | Financial / Fintech     |
| Food / Beverage          | Gaming                  |
| Government               | Hardware Tech           |
| Health / Wellness        | Healthcare              |
| Market Place             | Non-Profit              |
| Real Estate / Proptech   | Robotics                |
| Security                 | Travel / Tourism        |

---

## 🔮 Future Roadmap

- [ ] In-app messaging system
- [ ] Video call integration
- [ ] AI-powered matching algorithm
- [ ] Event discovery and networking
- [ ] Portfolio/pitch deck sharing
- [ ] Analytics dashboard for founders
- [ ] Premium subscription tiers

---

## 📬 Contact

**Muhammad Talha**

- 📧 Email: m.talhaarshad98@gmail.com
- 💼 LinkedIn: [linkedin.com/in/tvlhv](https://linkedin.com/in/tvlhv)
- 🐙 GitHub: [github.com/mtalha101](https://github.com/mtalha101)

---

<p align="center">
  <sub>Built with ❤️ using Flutter</sub>
</p>
