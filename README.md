<div align="center">

  <img src="assets/images/login_logo.png" alt="AVON Cosmetics Logo" width="150" height="150" />

  # 💄 AVON Cosmetics | متجر مستحضرات التجميل
  ### تطبيق متجر مستحضرات التجميل والعناية بالبشرة مع خرائط جوجل وتجربة تسوق عصرية
  **A Modern Cosmetics & Beauty E-Commerce Mobile Application built with Flutter**

  <p align="center">
    <img src="https://img.shields.io/badge/Flutter-3.x-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
    <img src="https://img.shields.io/badge/Dart-3.8+-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
    <img src="https://img.shields.io/badge/Networking-Dio-009688?style=for-the-badge" alt="Dio" />
    <img src="https://img.shields.io/badge/Maps-Google%20Maps%20%2B%20Geolocator-4285F4?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Google Maps" />
    <img src="https://img.shields.io/badge/Storage-SharedPreferences-FF6F00?style=for-the-badge" alt="SharedPreferences" />
    <img src="https://img.shields.io/badge/UI-Skeletonizer%20%2B%20Lottie-E91E63?style=for-the-badge" alt="UI" />
    <img src="https://img.shields.io/badge/Responsive-ScreenUtil-28A745?style=for-the-badge" alt="ScreenUtil" />
  </p>

  <p align="center">
    <b>AVON Cosmetics</b> هو تطبيق متجر إلكتروني عصري لتصفح وشراء مستحضرات التجميل ومنتجات العناية بالبشرة والعطور.<br/>
    يتميز التطبيق بتصميم أنيق متجاوب مع كافة الشاشات (<code>flutter_screenutil</code>)، وتكامل مع <b>REST APIs</b> عبر <code>Dio</code>، وتخزين محلي عبر <code>SharedPreferences</code>، وتحديد الموقع الجغرافي على <b>Google Maps</b> مع ثيم خريطة مخصص، ومؤثرات تحميل حديثة (<code>Skeletonizer</code> & <code>Lottie</code>).
  </p>

  <p align="center">
    <a href="https://youtu.be/RePEq5SD0cQ">
      <img src="https://img.shields.io/badge/🎥_Watch_Demo_Video-YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Demo Video" />
    </a>
    &nbsp;
    <a href="https://drive.google.com/file/d/1k0X83aro7A-BVS1_PSULd45iIDNDsw_V/view">
      <img src="https://img.shields.io/badge/📥_Download_APK-Google_Drive-34A853?style=for-the-badge&logo=googledrive&logoColor=white" alt="Download APK" />
    </a>
  </p>

</div>

---

## 📑 فهرس المحتويات | Table of Contents

- [🌟 نظرة عامة على المشروع | Project Overview](#-نظرة-عامة-على-المشروع--project-overview)
- [📱 معرض شاشات التطبيق (12 شاشة) | Screens Showcase](#-معرض-شاشات-التطبيق-12-شاشة--screens-showcase)
- [📋 وحدات ومميزات التطبيق | App Modules & Features](#-وحدات-ومميزات-التطبيق--app-modules--features)
- [✨ أبرز المزايا التقنية والهندسية | Key Engineering Highlights](#-أبرز-المزايا-التقنية-والهندسية--key-engineering-highlights)
- [🏗️ الهيكلية المعمارية | Architectural Design](#️-الهيكلية-المعمارية--architectural-design)
- [📂 هيكل مجلدات المشروع | Directory Structure](#-هيكل-مجلدات-المشروع--directory-structure)
- [🛠️ التقنيات والمكتبات المستخدمة | Tech Stack](#️-التقنيات-والمكتبات-المستخدمة--tech-stack)
- [🚀 تشغيل المشروع محلياً | Local Setup](#-تشغيل-المشروع-محلياً--local-setup)
- [👨‍💻 المطور | Author](#-المطور--author)

---

## 🌟 نظرة عامة على المشروع | Project Overview

يقدم تطبيق **AVON Cosmetics** تجربة تسوق متكاملة لمنتجات التجميل والعناية، حيث يجمع بين:
- **تصميم بصري جذاب ومتجاوب:** ألوان متناسقة مع هوية مستحضرات التجميل، بطاقات أنيقة، ومكونات UI قابلة لإعادة الاستخدام (`lib/core/ui/`).
- **تجربة تسوق شاملة:** تصفح الأقسام والعروض، البحث الفوري، سلة المشتريات، وإتمام الطلب مع ملخص واضح للفاتورة.
- **تكامل الخرائط والموقع الجغرافي:** تحديد موقع التوصيل بدقة باستخدام `Google Maps` و`Geolocator` مع نمط خريطة مخصص (`map_style.json`).

---

## 📱 معرض شاشات التطبيق (12 شاشة) | Screens Showcase

### 1. البداية والتمهيد (Splash & Onboarding)

| شاشة البداية (Splash) | التمهيد 1 (Onboarding 1) | التمهيد 2 (Onboarding 2) | التمهيد 3 (Onboarding 3) |
|:---:|:---:|:---:|:---:|
| <img src="assets/screenshots/splash.png" width="210" alt="Splash"/> | <img src="assets/screenshots/onboarding_1.png" width="210" alt="Onboarding 1"/> | <img src="assets/screenshots/onboarding_2.png" width="210" alt="Onboarding 2"/> | <img src="assets/screenshots/onboarding_3.png" width="210" alt="Onboarding 3"/> |
| شاشة الإقلاع بشعار المتجر | التعريف بمنتجات التجميل | سهولة التصفح والعروض | بدء تجربة التسوق |

---

### 2. دورة المصادقة (Authentication Flow)

| تسجيل الدخول (Login) | إنشاء حساب (Create Account) | التحقق من الرمز (Verify OTP) | استعادة كلمة المرور (Forget Password) |
|:---:|:---:|:---:|:---:|
| <img src="assets/screenshots/login.png" width="210" alt="Login"/> | <img src="assets/screenshots/create_account.png" width="210" alt="Create Account"/> | <img src="assets/screenshots/verify_code.png" width="210" alt="Verify OTP"/> | <img src="assets/screenshots/forget_password.png" width="210" alt="Forget Password"/> |
| تسجيل الدخول برقم الجوال | إنشاء حساب مستخدم جديد | إدخال كود التحقق مع العداد | استعادة الوصول للحساب |

---

### 3. تجربة التسوق والحساب (Store, Cart & Profile)

| الرئيسية (Home) | التصنيفات (Categories) | سلة المشتريات (Cart) | الملف الشخصي (Profile) |
|:---:|:---:|:---:|:---:|
| <img src="assets/screenshots/home.png" width="210" alt="Home"/> | <img src="assets/screenshots/categories.png" width="210" alt="Categories"/> | <img src="assets/screenshots/cart.png" width="210" alt="Cart"/> | <img src="assets/screenshots/profile.png" width="210" alt="Profile"/> |
| العروض ومنتجات التجميل | تصفح أقسام المتجر | إدارة السلة وإتمام الطلب | إدارة بيانات المستخدم |

---

## 📋 وحدات ومميزات التطبيق | App Modules & Features

| الوحدة | الوصف والمزايا الرئيسية |
|:---|:---|
| **1. البداية والتمهيد (Splash & Onboarding)** | شاشة سبلاش متحركة و3 شاشات Onboarding تعريفية بمنتجات وتجربة المتجر. |
| **2. دورة المصادقة (Authentication)** | تسجيل الدخول مع اختيار كود الدولة، إنشاء حساب جديد، رمز التحقق OTP مع مؤقت تنازلي (`circular_countdown_timer`)، نسيت كلمة المرور، وتعيين كلمة مرور جديدة. |
| **3. الصفحة الرئيسية والأقسام (Home & Categories)** | سلايدر العروض (`carousel_slider`)، تصنيفات مستحضرات التجميل، قوائم المنتجات، وشريط البحث السريع. |
| **4. سلة المشتريات وإتمام الطلب (Cart & Checkout)** | إدارة المنتجات في السلة، شاشة إتمام الطلب مع ملخص السعر والخصومات ووسائل الدفع. |
| **5. تحديد الموقع على الخريطة (Pin Location)** | خريطة تفاعلية عبر `google_maps_flutter` مع تحديد الموقع الحي (`geolocator`) وفتح الموقع في تطبيق الخرائط (`maps_launcher`). |
| **6. الملف الشخصي (Profile)** | عرض وتعديل بيانات المستخدم، سجل الطلبات، المحفظة والقسائم، الإعدادات، وتسجيل الخروج. |

---

## ✨ أبرز المزايا التقنية والهندسية | Key Engineering Highlights

### 🗺️ خرائط جوجل وتحديد الموقع المخصص (Google Maps & Custom Map Style)
- دمج `google_maps_flutter` مع `geolocator` وملف `assets/lotties/map_style.json` لتخصيص مظهر الخريطة وتسهيل تثبيت عنوان التوصيل (`Pin Location`).

### 🎨 مؤثرات تحميل وحركة عصرية (Skeletonizer, Lottie & AnimateDo)
- استخدام `skeletonizer` لعرض هياكل تحميل سلسة أثناء جلب المنتجات، مع رسوم `lottie` للسلة وحالات النجاح والخطأ، وحركات `animate_do` للواجهة.

### 🧱 مكونات واجهة موحدة وقابلة لإعادة الاستخدام (Reusable Core UI)
- بناء مكتبة مكونات مركزية في `lib/core/ui/` تشمل: `AppButton` و`AppInput` و`AppImage` و`AppSearch` و`AppCountryCode` و`AppVerifyCode` و`AppResentOtp` لضمان اتساق التصميم وسهولة الصيانة.

### 🌐 طبقة اتصال وتخزين محلي منظمة (DioHelper & CacheHelper)
- فصل منطق الاتصال بالـ API في `DioHelper` وإدارة التخزين المحلي في `CacheHelper` (`SharedPreferences`) مع نظام تحقق مركزي للمدخلات (`InputValidator`).

---

## 🏗️ الهيكلية المعمارية | Architectural Design

```mermaid
graph TD
    UI[Presentation Layer: Views & Reusable Core UI] --> Logic[Core Logic: Helpers & Input Validators]
    Logic --> Api[Remote Data: DioHelper & REST APIs]
    Logic --> Cache[Local Data: CacheHelper & SharedPreferences]
    UI --> Maps[Location Services: Google Maps & Geolocator]
```

---

## 📂 هيكل مجلدات المشروع | Directory Structure

```bash
lib/
├── checkout/                  # شاشة إتمام الطلب وملخص الفاتورة (Summary & Tiles)
├── core/
│   ├── logic/                 # DioHelper, CacheHelper, InputValidator, HelperMethods
│   └── ui/                    # مكونات الواجهة الموحدة (AppButton, AppInput, AppSearch, OTP...)
├── views/
│   ├── splash.dart            # شاشة البداية
│   ├── on_borading.dart       # شاشات التمهيد
│   ├── pin_location.dart      # تحديد الموقع الجغرافي على خرائط جوجل
│   ├── auth/                  # تسجيل الدخول، التسجيل، OTP، واستعادة وتعيين كلمة المرور
│   └── home/                  # الشاشة الرئيسية وتبويباتها
│       ├── pages/
│       │   ├── home/          # العروض، الأقسام، وقوائم المنتجات
│       │   ├── cart.dart      # سلة المشتريات
│       │   └── profile/       # الملف الشخصي وإعدادات المستخدم
│       └── widgets/           # مكونات السلة والتنقل
└── main.dart                  # نقطة انطلاق التطبيق
```

---

## 🛠️ التقنيات والمكتبات المستخدمة | Tech Stack

| المكتبة | الإصدار | الوظيفة |
|:---|:---:|:---|
| **[`dio`](https://pub.dev/packages/dio)** | `^5.9.0` | التعامل مع طلبات الـ HTTP وواجهات الـ REST API |
| **[`google_maps_flutter`](https://pub.dev/packages/google_maps_flutter)** | `^2.14.0` | عرض الخرائط التفاعلية وتحديد موقع التوصيل |
| **[`geolocator`](https://pub.dev/packages/geolocator)** & **[`maps_launcher`](https://pub.dev/packages/maps_launcher)** | `^14.0.2` / `^3.0.0+1` | تحديد الإحداثيات الجغرافية وفتح الخرائط |
| **[`shared_preferences`](https://pub.dev/packages/shared_preferences)** | `^2.5.3` | تخزين بيانات وتفضيلات المستخدم محلياً |
| **[`flutter_screenutil`](https://pub.dev/packages/flutter_screenutil)** | `^5.9.3` | تجاوب كامل مع مختلف مقاسات الشاشات |
| **[`skeletonizer`](https://pub.dev/packages/skeletonizer)** | `^2.1.2` | مؤثرات تحميل Skeleton عصرية أثناء جلب البيانات |
| **[`lottie`](https://pub.dev/packages/lottie)** & **[`animate_do`](https://pub.dev/packages/animate_do)** | `^3.3.1` / `^4.2.0` | أنيميشن تفاعلية لحالات السلة والنجاح والخطأ |
| **[`carousel_slider`](https://pub.dev/packages/carousel_slider)** | `^5.1.1` | عرض سلايدر العروض الترويجية |
| **[`pin_code_fields`](https://pub.dev/packages/pin_code_fields)** & **[`circular_countdown_timer`](https://pub.dev/packages/circular_countdown_timer)** | `^8.0.1` / `^0.2.4` | حقول إدخال رمز التحقق (OTP) مع عداد تنازلي |
| **[`cached_network_image`](https://pub.dev/packages/cached_network_image)** & **[`flutter_svg`](https://pub.dev/packages/flutter_svg)** | `^3.4.1` / `^2.2.1` | تحميل الصور وتخزينها مؤقتاً ودعم أيقونات SVG |

---

## 🚀 تشغيل المشروع محلياً | Local Setup

### 1. استنساخ المستودع (Clone Repository):
```bash
git clone https://github.com/NaderSameer33/cosmetics.git
cd cosmetics
```

### 2. تحميل الحزم (Get Dependencies):
```bash
flutter pub get
```

### 3. فحص ومراجعة الكود (Code Analysis):
```bash
flutter analyze
```

### 4. تشغيل التطبيق (Run Application):
```bash
flutter run
```

---

## 👨‍💻 المطور | Author

- **المطور:** Nader Sameer
- **GitHub:** [@NaderSameer33](https://github.com/NaderSameer33)
- **المستودع الرسمي:** [GitHub Repository - cosmetics](https://github.com/NaderSameer33/cosmetics)

<div align="center">
  <sub>تم التطوير بكل حب وإتقان بواسطة Flutter 💚</sub>
</div>
