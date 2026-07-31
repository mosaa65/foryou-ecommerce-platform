<div align="center">

![For You Gifts logo](public/favicon.png)

# For You Gifts Catalog & E-Commerce Platform

**منصة كاتلوج ومتجر هدايا "من أجلك" الفاخرة**

![Status: active](https://img.shields.io/badge/status-active-2563EB)
![License: proprietary](https://img.shields.io/badge/license-proprietary-6B7280)
![Version: 1.0.0](https://img.shields.io/badge/version-v1.0.0-7C3AED)
![Main language: PHP](https://img.shields.io/badge/main%20language-PHP%208.x-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)
![Font Awesome](https://img.shields.io/badge/Font_Awesome-6.4.0-528DD7?logo=fontawesome&logoColor=white)

</div>

> **Hero view — Public Gift Catalog & Gallery**
>
> [![For You Gifts Storefront Showcase](<Screenshots/Screenshot 2025-12-10 220626.png>)](<Screenshots/Screenshot 2025-12-10 220626.png>)
>
> An interactive luxury gift showcase featuring dynamic category filtering, price displays, direct WhatsApp ordering, and an intuitive administration dashboard.


---

## Table of Contents | فهرس المحتويات

- [Overview](#overview--نظرة-عامة)
- [Quick Start](#quick-start--بدء-سريع)
- [Quick Facts](#quick-facts--حقائق-سريعة)
- [Why This Project?](#why-this-project--لماذا-هذا-المشروع)
- [System Scope](#system-scope--نطاق-النظام)
- [Screenshots](#screenshots--لقطات-الشاشة)
- [Key Features](#key-features--الميزات-الرئيسية)
- [Module Overview](#module-overview--نظرة-عامة-على-الوحدات)
- [System Workflow](#system-workflow--سير-العمل)
- [Engineering Highlights](#engineering-highlights--نقاط-الإبداع-والتميز)
- [Technology Stack](#technology-stack)
- [Architecture Overview](#architecture-overview--نظرة-عامة-على-المعمارية)
- [Engineering Decisions](#engineering-decisions--القرارات-الهندسية)
- [Performance Considerations](#performance-considerations--اعتبارات-الأداء)
- [Technical Challenges](#technical-challenges--التحديات-التقنية)
- [UI/UX Design](#uiux-design)
- [Installation & Configuration](#installation--configuration--التثبيت-والإعداد)
- [Project Structure](#project-structure)
- [Services Provided](#services-provided)
- [API Overview](#api-overview)
- [Database Overview](#database-overview--نظرة-عامة-على-قاعدة-البيانات)
- [Security](#security--الأمان)
- [Deployment](#deployment--النشر)
- [Roadmap](#roadmap--خارطة-الطريق)
- [Development Team](#development-team)

---

## Overview | نظرة عامة

🇺🇸 **English**

"For You Gifts" is a specialized web catalog and e-commerce platform designed for luxury gift stores, flower arrangements, chocolates, and customized event packages. It enables customers to seamlessly explore products by occasion, filter through categorized collections, view high-definition image lightboxes, and place instant customized orders via WhatsApp. The platform also provides store managers with a secure control panel to manage categories, subcategories, products, and dynamic header showcase settings.

🇸🇦 **العربية**

منصة ومتجر "من أجلك للهدايا" هي بيئة ويب متخصصة لعرض وتسويق الهدايا الفاخرة، باقات الورد، الشوكولاتة، وتنسيقات المناسبات المخصصة. يتيح الموقع للعملاء تصفح الهدايا بسلاسة حسب المناسبة، وتصفية المجموعات حسب الفئات، ومعاينة الصور بدقة عالية عبر المعرض التفاعلي، وإرسال طلبات الشراء المباشرة عبر واتساب. كما يوفر للنظام لوحة تحكم إدارية آمنة تمكّن الإدارة من إدارة الفئات والأقسام والمنتجات وتعيين الفئات المميزة في رأس الموقع.

---

## Quick Start | بدء سريع

🇺🇸 **English**

The application is built on modern PHP and MySQL with a custom router. Clone the repository, import the SQL schema into your MySQL server, and update the database configuration file.

🇸🇦 **العربية**

التطبيق مبني باستخدام PHP وMySQL مع موجه مسارات مخصص. قم باستنساخ المستودع، واستيراد مخطط قاعدة البيانات إلى خادم MySQL، وتحديث ملف إعدادات الاتصال.

```bash
git clone https://github.com/mosaa65/foryou-ecommerce-platform.git
cd foryou-ecommerce-platform
# Import database schema located at sql/schema.sql and sql/add_settings_table.sql into your MySQL database
# Configure database credentials in app/config/database.php
```

Configure your environment settings as documented in [Installation & Configuration](#installation--configuration--التثبيت-والإعداد).

---

## Quick Facts | حقائق سريعة

| Item | Value |
| --- | --- |
| Project type | E-Commerce Gift Catalog & Administration Platform |
| Architecture | Custom MVC-inspired PHP Front Controller with PDO Data Layer & Modular Layouts |
| Frontend | HTML5, Vanilla CSS3 (Custom Properties & Dark/Light Mode), Modular ES6+ JS, Tajawal Font, FontAwesome 6.4 |
| Backend | PHP 8.x Native Routing, PDO Abstraction Layer, Session Auth Guard |
| Database | MySQL 8.0 / MariaDB (InnoDB Engine, Foreign Key Constraints, Indexed Attributes) |
| Deployment | Web Hosting / Apache with `.htaccess` rewrite rules ([Live Preview](https://inma-soft.vercel.app)) |
| License | Proprietary (Inama Soft — Collaborative Development Group) |

---

## Why This Project? | لماذا هذا المشروع؟

🇺🇸 **English**

Gift commerce relies heavily on visual elegance, emotional engagement, and instant communication. Traditional shopping carts often introduce friction for customized gift ordering (such as custom names, flower colors, or specific delivery times). "For You Gifts" solves this by pairing a high-end visual showcase with an automated WhatsApp order generator, allowing customers to communicate specific personalization details directly with store personnel while providing managers with a zero-complexity catalog management workflow.

🇸🇦 **العربية**

تعتمد تجارة الهدايا على الجاذبية البصرية والتواصل الفوري والتخصيص الدقيق. غالباً ما تسبب سلات التسوق التقليدية تعقيداً عند طلب هدايا تتطلب لمسات خاصة (مثل كتابة الأسماء، اختيار ألوان الورد، أو تحديد مواعيد التسليم). يحل متجر "من أجلك" هذه المشكلة عبر الدمج بين عرض بصري راقٍ ومولد طلبات واتساب تلقائي يتيح للعميل استكمال التفاصيل مباشرة مع الإدارة، مع تزويد المتجر ببيئة إدارية سهلة لضبط المنتجات والفئات.

---

## System Scope | نطاق النظام

🇺🇸 **English**

- **Customer Storefront:** Interactive home showcase, categorized gift catalog, occasion filters, price tags, image lightbox gallery, and dynamic theme switching (Dark/Light).
- **Instant Checkout & Engagement:** Automated WhatsApp deep-linking with pre-formatted product summary, price, description, and high-res image link payload.
- **Catalog Management:** Comprehensive admin CRUD interfaces for categories, subcategories, products, and multi-image galleries.
- **Dynamic Site Governance:** Admin panel setting (`header-settings.php`) to select up to 3 featured categories for primary header navigation stored as JSON data.
- **Security & Access Control:** Admin session management, BCrypt password hashing, CSRF token validation, and SQL injection protection via PDO.
- **Search Engine Optimization:** Schema.org JSON-LD structured data (`ItemList`, `Product`, `BreadcrumbList`), Open Graph, and Twitter Cards integration.

🇸🇦 **العربية**

- **واجهة العملاء:** واجهة رئيسية تفاعلية، معرض هدايا مصنف، فلترة حسب المناسبات، وضعية الليل والنهار (Dark/Light Mode)، ومعرض صور مكبر (Lightbox).
- **الطلب الفوري:** توليد رابط طلب مباشر عبر واتساب يتضمن ملخص المنتج، السعر، الوصف، ورابط الصورة عالي الدقة.
- **إدارة الفهرس:** لوحة تحكم كاملة لإضافة وتعديل وحذف الفئات الرئيسية، الأقسام الفرعية، المنتجات، وصور المنتجات.
- **حاكمة الموقع:** إمكانية تخصيص الفئات المعروضة في رأس الموقع (حتى 3 فئات) عبر لوحة التحكم وتخزينها بصيغة JSON.
- **الأمان والتحكم:** إدارة الجلسات للمدراء، تشفير كلمات المرور بـ BCrypt، حماية CSRF، وحماية PDO ضد هجمات حقن SQL.
- **تحسين محركات البحث:** دعم بيانات Schema.org هيكلية (`ItemList`, `Product`, `BreadcrumbList`) وبطاقات السوشيال ميديا Open Graph وTwitter Cards.

---

## Screenshots | لقطات الشاشة

🇺🇸 **English**

Select any image to view it at full size. Captured interface screens and video recordings document the public storefront, admin panel, and mobile experience.

🇸🇦 **العربية**

اضغط على أي صورة لعرضها بالحجم الكامل. توثق اللقطات والتسجيلات أدناه الواجهة العامة، لوحة التحكم الإدارية، وتجربة الجوال.

### Video Demos | العروض المرئية والتفاعلية

| Full Storefront Walkthrough Video | Interactive Navigation & Catalog Demo |
| --- | --- |
| <video src="Screenshots/الرئيسية _ من أجلك للهدايا - Google Chrome 2026-01-08 19-09-13.mp4" controls width="100%"></video><br><sub>🎥 Video Demo — Complete storefront walkthrough</sub><br>[▶ Watch Full Screen Video](<Screenshots/الرئيسية _ من أجلك للهدايا - Google Chrome 2026-01-08 19-09-13.mp4>) | <video src="Screenshots/الرئيسية _ من أجلك للهدايا - Google Chrome 2026-01-08 20-35-42.mp4" controls width="100%"></video><br><sub>🎥 Video Demo — Interactive catalog & lightbox browsing</sub><br>[▶ Watch Full Screen Video](<Screenshots/الرئيسية _ من أجلك للهدايا - Google Chrome 2026-01-08 20-35-42.mp4>) |

### Public Storefront | الواجهة العامة للمتجر

| Home Page Showcase | Occasions & Collections |
| --- | --- |
| [![Home Page Showcase](<Screenshots/Screenshot 2025-12-10 220626.png>)](<Screenshots/Screenshot 2025-12-10 220626.png>)<br><sub>Storefront — Hero section showcase</sub> | [![Occasions & Collections](<Screenshots/Screenshot 2025-12-10 220703.png>)](<Screenshots/Screenshot 2025-12-10 220703.png>)<br><sub>Storefront — Occasion packages and gift sections</sub> |

| Gift Catalog & Categories | Product Grid Showcase |
| --- | --- |
| [![Gift Catalog](<Screenshots/Screenshot 2025-12-11 002246.png>)](<Screenshots/Screenshot 2025-12-11 002246.png>)<br><sub>Catalog — Filterable category buttons and product counts</sub> | [![Product Grid](<Screenshots/Screenshot 2025-12-11 040828.png>)](<Screenshots/Screenshot 2025-12-11 040828.png>)<br><sub>Catalog — Gift card grid with prices</sub> |

| Product Detail & WhatsApp Order | WhatsApp Direct Order Action |
| --- | --- |
| [![Product Detail](<Screenshots/Screenshot 2025-12-11 043023.png>)](<Screenshots/Screenshot 2025-12-11 043023.png>)<br><sub>Product — Price, description, and WhatsApp order trigger</sub> | [![WhatsApp Order Action](<Screenshots/Screenshot 2025-12-11 043057.png>)](<Screenshots/Screenshot 2025-12-11 043057.png>)<br><sub>Checkout — Automated WhatsApp deep-link trigger</sub> |

| Interactive Lightbox | Multi-Image Gallery Modal |
| --- | --- |
| [![Interactive Lightbox](<Screenshots/Screenshot 2025-12-11 043105.png>)](<Screenshots/Screenshot 2025-12-11 043105.png>)<br><sub>Gallery — Full-screen image zoom viewer</sub> | [![Multi-Image Gallery Modal](<Screenshots/Screenshot 2025-12-12 014039.png>)](<Screenshots/Screenshot 2025-12-12 014039.png>)<br><sub>Gallery — Interactive gift image modal dialog</sub> |

### Administration Console | لوحة التحكم الإدارية

| Admin Authentication | Dashboard Statistics Overview |
| --- | --- |
| [![Admin Login](<Screenshots/Screenshot 2025-12-12 021641.png>)](<Screenshots/Screenshot 2025-12-12 021641.png>)<br><sub>Admin — Secure BCrypt authentication page</sub> | [![Admin Dashboard](<Screenshots/Screenshot 2025-12-12 225307.png>)](<Screenshots/Screenshot 2025-12-12 225307.png>)<br><sub>Admin — Quick stats and recent products table</sub> |

| Product & Category Management | Header Category Selection Grid |
| --- | --- |
| [![Product Management](<Screenshots/Screenshot 2025-12-13 000237.png>)](<Screenshots/Screenshot 2025-12-13 000237.png>)<br><sub>Admin — CRUD product creation and image upload</sub> | [![Header Category Selection](<Screenshots/Screenshot 2026-04-05 210544.png>)](<Screenshots/Screenshot 2026-04-05 210544.png>)<br><sub>Admin — Dynamic 3-category selection grid</sub> |

| Subcategory Governance | Saved Header Configuration |
| --- | --- |
| [![Subcategory Governance](<Screenshots/Screenshot 2026-01-08 214328.png>)](<Screenshots/Screenshot 2026-01-08 214328.png>)<br><sub>Admin — Subcategories management and icons</sub> | [![Saved Header Configuration](<Screenshots/Screenshot 2026-04-05 210615.png>)](<Screenshots/Screenshot 2026-04-05 210615.png>)<br><sub>Admin — Saved header selection state</sub> |

### Mobile Experience | تجربة الجوال

| Mobile Hero Showcase | Mobile Catalog Browsing | Mobile Occasion Filters |
| --- | --- | --- |
| [![Mobile Hero Showcase](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.48 AM.jpeg>)](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.48 AM.jpeg>)<br><sub>Mobile — Home hero section</sub> | [![Mobile Catalog Browsing](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.48 AM (1).jpeg>)](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.48 AM (1).jpeg>)<br><sub>Mobile — Gift catalog grid</sub> | [![Mobile Occasion Filters](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.48 AM (2).jpeg>)](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.48 AM (2).jpeg>)<br><sub>Mobile — Occasions bar</sub> |

| Mobile Category Selection | Mobile Gift Search & Counter | Mobile Product Card Detail |
| --- | --- | --- |
| [![Mobile Category Selection](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.49 AM.jpeg>)](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.49 AM.jpeg>)<br><sub>Mobile — Category filter</sub> | [![Mobile Gift Search](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.49 AM (1).jpeg>)](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.49 AM (1).jpeg>)<br><sub>Mobile — Product counter</sub> | [![Mobile Product Card](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.49 AM (2).jpeg>)](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.49 AM (2).jpeg>)<br><sub>Mobile — Price & details</sub> |

| Mobile WhatsApp Order Trigger | Mobile Instant WhatsApp Message | Mobile Order Confirmation |
| --- | --- | --- |
| [![Mobile WhatsApp Trigger](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.49 AM (4).jpeg>)](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.49 AM (4).jpeg>)<br><sub>Mobile — Order via WhatsApp button</sub> | [![Mobile Instant Message](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.49 AM (5).jpeg>)](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.49 AM (5).jpeg>)<br><sub>Mobile — Auto-generated message</sub> | [![Mobile Order Confirmation](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.49 AM (6).jpeg>)](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.49 AM (6).jpeg>)<br><sub>Mobile — Merchant chat flow</sub> |

| Mobile Interactive Lightbox | Mobile Multi-Image Modal | Mobile Responsive Menu Drawer |
| --- | --- | --- |
| [![Mobile Interactive Lightbox](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.50 AM (1).jpeg>)](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.50 AM (1).jpeg>)<br><sub>Mobile — Full-screen image zoom</sub> | [![Mobile Multi-Image Modal](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.50 AM (2).jpeg>)](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.50 AM (2).jpeg>)<br><sub>Mobile — Image gallery modal</sub> | [![Mobile Menu Drawer](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.50 AM (3).jpeg>)](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.50 AM (3).jpeg>)<br><sub>Mobile — Navigation drawer</sub> |

| Mobile Dark Theme View | Mobile Light Theme View | Mobile Admin Login Screen |
| --- | --- | --- |
| [![Mobile Dark Theme](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.51 AM.jpeg>)](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.51 AM.jpeg>)<br><sub>Mobile — Dark mode UI</sub> | [![Mobile Light Theme](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.51 AM (2).jpeg>)](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.51 AM (2).jpeg>)<br><sub>Mobile — Light mode UI</sub> | [![Mobile Admin Login](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.51 AM (3).jpeg>)](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.51 AM (3).jpeg>)<br><sub>Mobile — Admin auth page</sub> |

| Mobile Admin Dashboard | Mobile Product CRUD View | Mobile Header Category Settings |
| --- | --- | --- |
| [![Mobile Admin Dashboard](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.51 AM (5).jpeg>)](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.51 AM (5).jpeg>)<br><sub>Mobile — Admin stats overview</sub> | [![Mobile Product CRUD](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.52 AM (3).jpeg>)](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.52 AM (3).jpeg>)<br><sub>Mobile — Manage products table</sub> | [![Mobile Header Settings](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.52 AM (5).jpeg>)](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.52 AM (5).jpeg>)<br><sub>Mobile — Header selection grid</sub> |

| Mobile Category Selection Action | Mobile Saved Admin Settings | Mobile Responsive Footer |
| --- | --- | --- |
| [![Mobile Selection Action](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.52 AM (6).jpeg>)](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.52 AM (6).jpeg>)<br><sub>Mobile — Dynamic 3-category selection</sub> | [![Mobile Saved Settings](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.53 AM.jpeg>)](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.53 AM.jpeg>)<br><sub>Mobile — Configuration saved</sub> | [![Mobile Responsive Footer](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.53 AM (1).jpeg>)](<Screenshots/WhatsApp Image 2026-07-31 at 1.15.53 AM (1).jpeg>)<br><sub>Mobile — Storefront footer</sub> |



---

## Key Features | الميزات الرئيسية

🇺🇸 **English**

- 🎁 **Occasion-Based Gift Catalog:** Browse gifts dynamically filtered by birthday, graduation, wedding, newborn, natural flowers, chocolates, perfumes, and custom packaging.
- 💬 **One-Tap WhatsApp Order Directing:** Generates structured WhatsApp messages containing product metadata, formatted pricing, and absolute image links for instant ordering.
- ⚙️ **Dynamic Header Category Control:** Store admins can select up to 3 featured categories to display in the header menu, updating `site_settings` JSON configuration in real-time.
- 🖼️ **Full-Screen Lightbox & Modal System:** Seamless client-side JavaScript modal and lightbox viewer supporting multi-image product showcases.
- 🔐 **Robust Admin Authentication Guard:** Multi-user administrative login with BCrypt password hashing, session activity timestamps (`last_login`), and CSRF protection.
- 🌓 **RTL-Native Dark/Light Theme:** Native Arabic layout with Tajawal typography, smooth CSS custom property transitions, and local storage theme persistence.
- 📈 **SEO & Structured Data Architecture:** Integrated Schema.org `Product` and `ItemList` JSON-LD payloads for rich Google search result previews.

🇸🇦 **العربية**

- 🎁 **فهرس هدايا مقسّم حسب المناسبات:** تصفح الهدايا المفلترة حسب أعياد الميلاد، التخرج، الزواج، المواليد، الورد الطبيعي، الشوكولاتة، العطور، والتغليف الخاص.
- 💬 **طلب مباشر بنقرة واحدة عبر واتساب:** بناء رسائل واتساب مهيكلة تتضمن بيانات المنتج، السعر المنسق، ورابط الصورة المباشر للطلب السريع.
- ⚙️ **تحكم ديناميكي بـ 3 فئات في رأس الموقع:** تتيح للإدارة اختيار حتى 3 فئات رئيسية للعرض في الهيدر وتحديثها فورياً في جدول الإعدادات بصيغة JSON.
- 🖼️ **معرض صور مكبر ومعاينات تفاعلية:** نظام نافذة منبثقة (Modal) ومعرض مكبر (Lightbox) متجاوب بالكامل لمعاينة كافة تفاصيل الهدايا.
- 🔐 **حماية متقدمة للوحة التحكم:** تسجيل دخول آمن للمدراء بتشفير BCrypt، وتتبع آخر تسجيل دخول (`last_login`)، وحماية من تزوير الطلبات CSRF.
- 🌓 **دعم كامل للغة العربية والوضع الليلي:** تخطيط عربي أصيل (RTL) بخط "تاجوال"، وتغيير سلس بين وضع النهار والليل مع حفظ التفضيل محلياً.
- 📈 **تهيئة محركات البحث والبيانات الهيكلية:** دعم JSON-LD لمخططات Schema.org لضمان ظهور المنتجات بشكل احترافي في نتائج بحث Google.

---

## Module Overview | نظرة عامة على الوحدات

🇺🇸 **English**

The modules are structured around clear architectural responsibilities across the public front-end and backend admin workspace.

🇸🇦 **العربية**

تُنظَّم الوحدات التالية وفق مسؤولياتها التشغيلية في الواجهة العامة ولوحة التحكم الإدارية.

| Module | Purpose | Responsibilities and Main Capabilities |
| --- | --- | --- |
| Custom Router (`index.php`) | Request Routing & Dispatching | Intercepts HTTP requests, normalizes URI paths, and dispatches them to internal page controllers or form handlers. |
| Home & Sections (`pages/home.php`) | Storefront Showcase | Assembles modular sections including Hero, Occasions, Premium Collections, Gift Gallery, and Service Pillars. |
| Products & Gallery (`pages/products.php`) | Catalog & Filtering | Queries active categories/subcategories/products, handles live AJAX/JS filtering, and renders JSON-LD structured schemas. |
| Product Details (`pages/product-detail.php`) | Product Page & Order Link | Displays complete product description, price, primary/secondary images, and generates deep WhatsApp ordering links. |
| Admin Dashboard (`admin/index.php`) | Store Overview & Quick Actions | Aggregates database metrics (category count, active products) and renders recent product additions table with quick links. |
| Admin Product Management (`admin/products.php`) | Product Lifecycle (CRUD) | Handles creation, editing, deletion, image uploads, sorting order, and toggle of product active states. |
| Header Settings (`admin/header-settings.php`) | Dynamic Site Configuration | Enables managers to choose up to 3 featured categories for the header menu, updating `site_settings` JSON entries. |
| Authentication (`admin/includes/auth.php`) | Security Guard & Session Control | Manages admin authentication sessions, password verification, CSRF token generation/validation, and login state guards. |

---

## System Workflow | سير العمل

🇺🇸 **English**

The workflow below illustrates the end-to-end customer order process, from browsing the catalog to launching an automated WhatsApp request.

🇸🇦 **العربية**

يوضح سير العمل التالي مسار طلب العميل الكامل بدءاً من تصفح الفهرس وحتى إرسال الطلب الآلي عبر واتساب.

```mermaid
flowchart LR
    A[Store Visitor] --> B[Browse Catalog / Filter Occasions]
    B --> C[Select Gift / Open Modal or Detail Page]
    C --> D[System constructs WhatsApp Payload]
    D --> E[User clicks 'Order via WhatsApp']
    E --> F[WhatsApp App Opens with Pre-filled Message]
    F --> G[Direct Communication & Fulfillment with Store Manager]
```

---

## Engineering Highlights | نقاط الإبداع والتميز

🇺🇸 **English**

- Built-in zero-dependency PHP Front Controller router eliminating heavyweight framework overhead while maintaining total URI flexibility.
- Database-backed dynamic JSON configuration pattern (`site_settings` table) allowing non-technical store managers to customize header navigation dynamically.
- 100% prepared SQL statements via PHP PDO with strict exception handling protecting the system against SQL injection vectors.
- Automated client-side and server-side WhatsApp message generator encoding product title, formatted pricing, description, and direct image links.
- Fully structured Schema.org JSON-LD integration (`ItemList`, `Product`, `BreadcrumbList`) generating rich search snippets natively.

🇸🇦 **العربية**

- موجه مسارات (Front Controller Router) خفيف بدون مكتبات خارجية يلغي أعباء الأطر المعقدة ويضمن مرونة كاملة لروابط الويب.
- نمط إعدادات ديناميكي يعتمد على JSON داخل قاعدة البيانات (`site_settings`) تتيح للمدراء تخصيص رأس الموقع دون تعديل الكود.
- حماية بنسبة 100% ضد استعلامات SQL الخبيثة باستخدام الاستعلامات المجهزة PDO المعززة بمعالجة صريحة للاستثناءات.
- مولّد رسائل واتساب ذكي يقوم بترميز اسم المنتج، السعر المنسق، الوصف، ورابط الصورة المباشر في حمولة واحدة قابلة للإرسال بنقرة.
- دمج بنيوي كامل لبيانات Schema.org بترميز JSON-LD لضمان ظهور المنتجات بشكل مميز في نتائج البحث.

---

## Technology Stack

| Category | Technology | Version / Evidence |
| --- | --- | --- |
| Programming Languages | PHP | 8.0+ |
| Programming Languages | SQL | MySQL 8.0 / MariaDB |
| Programming Languages | JavaScript | ES6+ Standard |

### Frontend and UI

| Category | Technology | Version / Evidence |
| --- | --- | --- |
| Templating Engine | Custom Modular PHP Views | `templates/layouts/` and `templates/sections/` |
| UI Styling | Vanilla CSS3 | Custom CSS Variables, Tajawal Font, Dark/Light theme toggle |
| Typography | Google Fonts (Tajawal) | Weight 400, 500, 700, 800 |
| Icons | Font Awesome | v6.4.0 (Free CDN) |
| Component Features | Native JavaScript Lightbox & Modal System | `public/js/projects.js` and `public/js/header-scroll.js` |

### Backend, Database, and Authentication

| Category | Technology | Version / Evidence |
| --- | --- | --- |
| Backend Runtime | PHP Native Web Server / Apache | Standard PHP Execution Environment |
| Architecture | Custom MVC / Router Pattern | `index.php` routing table |
| Database Engine | MySQL / MariaDB | InnoDB Engine, UTF8MB4 Collation |
| Database Abstraction | PHP PDO (PHP Data Objects) | `app/config/database.php` with prepared statements |
| Authentication | Native PHP Sessions & BCrypt Hashing | `password_hash()`, `password_verify()`, `$_SESSION` management |

### State, Validation, and Operations

| Category | Technology | Version / Evidence |
| --- | --- | --- |
| Session & State | PHP Session Management & LocalStorage | Native PHP `session_start()` & JS Theme persistence |
| Data Sanitization | Custom Input Sanitizer & CSRF Protection | `cleanInput()`, `generateCSRFToken()`, `validateCSRFToken()` |
| Ordering Integration | WhatsApp Deep Link API | Custom `wa.me` URL construction with `rawurlencode` |
| SEO & Metadata | Open Graph, Twitter Cards, Schema.org JSON-LD | Integrated in `templates/layouts/header.php` & `pages/products.php` |

---

## Architecture Overview | نظرة عامة على المعمارية

🇺🇸 **English**

"For You Gifts" follows a lightweight, modular MVC-inspired architecture written in clean, dependency-free PHP. Incoming HTTP requests pass through `index.php` (Front Controller Router), which matches the URL path against a predefined routing table and dispatches execution to the corresponding page controller in `pages/` or action handler in `app/handlers/`.

The data layer is encapsulated in `app/config/database.php`, providing a centralized `Database` class and singleton `getDB()` function powered by PDO. HTML view layouts are cleanly separated into `templates/layouts/` (header, footer) and `templates/sections/` (reusable homepage components). Administrative routes operate independently inside `/admin`, enforcing authentication session checks via `admin/includes/auth.php`.

🇸🇦 **العربية**

يعتمد متجر "من أجلك للهدايا" على معمارية معيارية مستوحاة من نمط MVC مكتوبة بلغة PHP خالية من المكتبات المعقدة. تمر جميع طلبات HTTP عبر `index.php` (موجه المسارات الرئيسي)، والذي يطابق مسار URL مع جدول التوجيه ويحيل التنفيذ إلى كود الصفحة المناسب في `pages/` أو معالج العمليات في `app/handlers/`.

تتركز طبقة البيانات في `app/config/database.php` عبر كلاس `Database` ودالة `getDB()` باستخدام PDO. وتفصل واجهات العرض بين القوالب الهيكلية `templates/layouts/` والأجزاء القابلة لإعادة الاستخدام `templates/sections/`. وتعمل لوحة التحكم في مسار مستقل `/admin` مع فرض قيود الأمان والجلسات عبر `admin/includes/auth.php`.

```mermaid
flowchart TB
    Client[Browser / Client] --> Router[Front Controller Router - index.php]
    Router --> PublicPages[Public Pages - pages/*.php]
    Router --> AdminPages[Admin Console - admin/*.php]
    Router --> Handlers[Form Handlers - app/handlers/*.php]
    
    PublicPages --> Templates[Templates Layer - templates/layouts & sections]
    AdminPages --> AuthGuard[Session Auth Guard - admin/includes/auth.php]
    
    PublicPages --> DB[Database Abstraction Layer - app/config/database.php]
    AdminPages --> DB
    Handlers --> DB
    
    DB --> MySQL[(MySQL Database - schema.sql)]
```

---

## Engineering Decisions | القرارات الهندسية

🇺🇸 **English**

The technical decisions listed below were intentionally selected to deliver a fast, secure, and easily maintainable codebase.

🇸🇦 **العربية**

تم اختيار القرارات الهندسية التالية بعناية لضمان تقديم منصة سريعة، آمنة، وسهلة الصيانة.

| Decision | Repository Evidence | Engineering Rationale |
| --- | --- | --- |
| Custom Router vs Heavy Framework | `index.php` defines `$routes` array mapping URI slugs to internal files. | Eliminates framework overhead, lowers server memory footprint, and provides instant response times on basic PHP hosting. |
| Direct WhatsApp Integration vs Complex Payment Gateway | `pages/products.php` constructs dynamic `https://wa.me/` URLs with encoded parameters. | Removes checkout friction for personalized gift items where customers need to communicate custom names, colors, or delivery notes. |
| Dynamic JSON Settings in Database | `sql/add_settings_table.sql` & `admin/header-settings.php` store settings as JSON string. | Allows flexible site layout adjustments (e.g. changing 3 header categories) without altering database tables or schema. |
| PDO Prepared Statements Exception Mode | `app/config/database.php` uses `PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION`. | Guarantees complete protection against SQL injection while ensuring database failures fail gracefully and log errors silently. |
| Schema.org JSON-LD Integration | `pages/products.php` renders `$gallerySchema` and `$breadcrumbSchema` JSON script blocks. | Enhances organic search visibility by supplying Google crawlers with rich product names, categories, prices, and images. |

---

## Performance Considerations | اعتبارات الأداء

🇺🇸 **English**

The implementation focuses on lightweight execution and minimized asset footprint to deliver ultra-fast loading times.

🇸🇦 **العربية**

يركز التنفيذ على خفة الوزن وتقليل استهلاك الموارد لضمان سرعات تحميل فائقة.

| Evidence | Implementation Detail | Practical Effect / Boundary |
| --- | --- | --- |
| Single Database Query per Page | Controllers fetch categories, subcategories, and active products in single JOIN queries. | Eliminates N+1 query problems when rendering complex catalog pages. |
| CSS & JS Asset Preloading | `templates/layouts/header.php` uses `<link rel="preload">` for Google Tajawal font and FontAwesome. | Minimizes render-blocking resources and improves Core Web Vitals (LCP, CLS). |
| Native Web Standard Images | Product images use `loading="lazy"` and `fetchpriority` hints. | Reduces initial page bandwidth consumption on mobile networks. |
| Single-File Minified Style Base | Clean Vanilla CSS custom properties without compiled framework bloat. | Keeps CSS execution lightning fast across low-spec smartphones. |

---

## Technical Challenges | التحديات التقنية

🇺🇸 **English**

- **Personalized Ordering Friction:** Custom gifts require tailored details (messages, recipient info, colors). Standard checkout forms often fail here. The system solves this by synthesizing structured WhatsApp deep-link payloads containing exact product specs.
- **RTL & Localization Integrity:** Ensuring consistent right-to-left layout alignment across modals, cards, drawer navigation, and lightboxes. Solved via dedicated CSS custom property design system and native Tajawal typography.
- **Dynamic Site Layout Configuration:** Allowing non-technical admins to control header navigation without breaking layout structure. Addressed via a JSON-validated setting constraint limiting choices to max 3 categories.
- **Hierarchical Relational Integrity:** Managing foreign keys across categories, subcategories, products, and images. Enforced using InnoDB `ON DELETE CASCADE` constraints and relational JOIN indexes.

🇸🇦 **العربية**

- **مرونة طلب الهدايا المخصصة:** تتطلب الهدايا تفاصيل خاصة (كروت المعايدة، أسماء المستلمين، الألوان). تم تجاوز تعقيد نماذج الشراء التقليدية عبر صياغة روابط واتساب ذكية تشمل كافة بيانات المنتج.
- **سلاسة الواجهة العربية RTL:** ضمان اتساق اتجاه النص والتخطيط عبر كافة النوافذ المنبثقة والمعارض المضاءة والشاشات المختلفة، عبر نظام ستايل مخصص ودعم أصيل لخط تاجوال.
- **التحكم الإداري بتخطيط الموقع:** تمكين المدير من تغيير الفئات في الهيدر دون تخريب المظهر العام، عن طريق فرض قيود برمجية تفحص عدد الخيارات (أقصاها 3 فئات) وتخزينها بصيغة JSON.
- **سلامة العلاقات في قاعدة البيانات:** التعامل مع العلاقات المتعددة بين الفئات والأقسام والمنتجات، باستخدام قيود المفاتيح الخارجية `ON DELETE CASCADE` وقواعد InnoDB.

---

## UI/UX Design

| Element | Tool/Library |
| --- | --- |
| Color System | Custom CSS variables with luxury purple (`#7c3aed`) and dark slate themes |
| Typography | Google Tajawal Font (Arabic) & System Sans-Serif |
| Design System | Custom Responsive Grid & Glassmorphism Card System |
| Icons | Font Awesome 6.4.0 (Free CDN Edition) |
| Layout & Responsiveness | Native CSS Flexbox, Grid, Mobile Touch Drawer, and Modal Lightbox |
| Theme Toggle | Native JS Dark Mode & Light Mode switcher with LocalStorage persistence |

---

## Installation & Configuration

1. **Environment Requirements:** Ensure PHP 8.0+ and MySQL 8.0+ / MariaDB are installed on your web server (Apache / Nginx / XAMPP / WAMP).
2. **Clone the Repository:**

```bash
git clone https://github.com/mosaa65/foryou-ecommerce-platform.git
cd foryou-ecommerce-platform
```

3. **Database Setup:** Create a new MySQL database named `foryou_gifts` and import the schema files:

```bash
mysql -u root -p foryou_gifts < sql/schema.sql
mysql -u root -p foryou_gifts < sql/add_settings_table.sql
```

4. **Configure Database Connection:** Edit `app/config/database.php` (or `app/config/site.php`) with your database credentials:

```php
// app/config/site.php or app/config/database.php
define('DB_HOST', 'localhost');
define('DB_NAME', 'foryou_gifts');
define('DB_USER', 'your_database_user');
define('DB_PASS', 'your_database_password');
```

5. **Apache Rewrite Configuration:** Ensure `mod_rewrite` is enabled on Apache. The included `.htaccess` file handles URL rewriting for the router.

6. **Default Admin Login Credentials:**
   - **Username:** `admin`
   - **Password:** `admin123`
   - **Login Path:** `/admin/login.php`

---

## Project Structure

```text
foryou-ecommerce-platform/
├── admin/
│   ├── assets/
│   ├── includes/
│   │   ├── auth.php
│   │   ├── footer.php
│   │   ├── header.php
│   │   └── sidebar.php
│   ├── categories.php
│   ├── header-settings.php
│   ├── index.php
│   ├── login.php
│   ├── logout.php
│   ├── products.php
│   └── subcategories.php
├── app/
│   ├── config/
│   │   ├── database.php
│   │   └── site.php
│   ├── database/
│   └── handlers/
│       └── contact.php
├── pages/
│   ├── 404.php
│   ├── about.php
│   ├── contact.php
│   ├── home.php
│   ├── privacy.php
│   ├── product-detail.php
│   ├── products.php
│   ├── services.php
│   └── testimonials.php
├── public/
│   ├── css/
│   ├── images/
│   ├── js/
│   ├── campne_name.png
│   ├── favicon.ico
│   ├── favicon.png
│   └── inama-soft-logo.ico
├── sql/
│   ├── add_settings_table.sql
│   └── schema.sql
├── templates/
│   ├── components/
│   ├── layouts/
│   └── sections/
├── .htaccess
├── index.php
└── README.md
```

---

## Services Provided

| Service | Value Delivered |
| --- | --- |
| Gift Showcase & Catalog | Presents products in high-resolution, categorized cards with price indicators and occasion filtering. |
| One-Click Ordering | Generates structured WhatsApp message payloads to connect buyers directly with customer service. |
| Store Administration | Provides a secure dashboard for adding, editing, and sorting categories, subcategories, and products. |
| Header Customization | Allows store owners to feature up to 3 highlighted categories dynamically in the header navigation menu. |
| Search Engine Optimization | Supplies search engines with JSON-LD structured schemas to display rich product snippets in search results. |

---

## API Overview

> **Integration Boundary:** "For You Gifts" does not expose an application-owned external REST/GraphQL API. The application communicates with MySQL internally via PHP PDO and integrates externally with the WhatsApp Web/App deep-link messaging scheme.

| Area | Integration / Mechanism | Responsibility |
| --- | --- | --- |
| Data Layer | PHP PDO Prepared Statements | Manages CRUD queries for categories, subcategories, products, and administrative settings. |
| Ordering Integration | WhatsApp Deep-Linking Scheme | Formats product metadata into a `wa.me` URL payload for direct customer messaging. |
| SEO & Social | Schema.org JSON-LD & Open Graph | Delivers structured data to Google crawlers and social media preview generators. |

---

## Database Overview | نظرة عامة على قاعدة البيانات

🇺🇸 **English**

The database is built on MySQL using the InnoDB storage engine with `utf8mb4_unicode_ci` collation. It consists of six key relational tables designed for catalog management, multi-image product attachments, dynamic settings, and administrative access control. Relationships enforce referential integrity using `ON DELETE CASCADE` foreign keys.

Key indexes are applied to performance-critical columns including `slug`, `sort_order`, `is_active`, `category_id`, `subcategory_id`, and `product_id`.

🇸🇦 **العربية**

تعتمد قاعدة البيانات على خادم MySQL ومحرك InnoDB بترميز `utf8mb4_unicode_ci`. وتتكون من 6 جداول علائقية رئيسية صُممت لإدارة الفهرس، الصور المرفقة، الإعدادات الديناميكية، وحسابات المدراء. وتحافظ العلاقات على اتساق البيانات عبر القيود الخارجية `ON DELETE CASCADE`.

تغطي الفهارس المفصلية الحقول الأكثر استخداماً في البحث والفرز مثل `slug` و `sort_order` و `is_active` و `category_id` و `subcategory_id`.

```mermaid
erDiagram
    ADMIN_USERS {
        int id PK
        string username UK
        string email UK
        string password_hash
        string full_name
        boolean is_active
        datetime last_login
    }
    
    CATEGORIES {
        int id PK
        string name
        string slug UK
        string icon
        int sort_order
        boolean is_active
    }
    
    SUBCATEGORIES {
        int id PK
        int category_id FK
        string name
        string slug
        string icon
        int sort_order
        boolean is_active
    }
    
    PRODUCTS {
        int id PK
        int subcategory_id FK
        string name
        string slug
        text description
        decimal price
        string image_path
        int sort_order
        boolean is_active
        int views_count
    }
    
    PRODUCT_IMAGES {
        int id PK
        int product_id FK
        string image_path
        int sort_order
        boolean is_primary
    }
    
    SITE_SETTINGS {
        int id PK
        string setting_key UK
        text setting_value
        string setting_type
    }

    CATEGORIES ||--o{ SUBCATEGORIES : "contains"
    SUBCATEGORIES ||--o{ PRODUCTS : "groups"
    PRODUCTS ||--o{ PRODUCT_IMAGES : "has many"
```

---

## Security | الأمان

🇺🇸 **English**

- **Authentication:** Admin access requires session authentication verified through BCrypt (`password_verify()`).
- **SQL Injection Prevention:** 100% of database interactions use PDO prepared statements with parameter binding.
- **Cross-Site Scripting (XSS):** User inputs rendered in templates pass through `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')` via helper function `cleanInput()`.
- **CSRF Protection:** Form handlers enforce session CSRF token validation via `generateCSRFToken()` and `hash_equals()`.
- **Session Security:** Unauthenticated requests to `/admin/` routes are blocked and redirected to `login.php` by `requireLogin()`.

🇸🇦 **العربية**

- **المصادقة:** تتطلب لوحة التحكم جلسة موثقة يتم التحقق منها بتشفير BCrypt عبر `password_verify()`.
- **الوقاية من حقن SQL:** تعتمد 100% من استعلامات قاعدة البيانات على الاستعلامات المجهزة PDO بربط البارامترات.
- **الوقاية من البرمجة عبر الموقع (XSS):** تمر جميع المخرجات عبر `htmlspecialchars` ونظام تنظيف المدخلات `cleanInput()`.
- **حماية CSRF:** تفحص معالجات الاستمارات توقيعات CSRF باستخدام `generateCSRFToken()` ودالة مقارنة التوقيع المحصنة `hash_equals()`.
- **أمان الجلسات:** تُحظر المحاولات غير الموثقة للوصول إلى صفحات `/admin/` وتُعاد توجيهها فوراً إلى `login.php`.

---

## Deployment | النشر

🇺🇸 **English**

The application can be deployed to any standard PHP-enabled Apache or Nginx web hosting environment. Ensure Apache `mod_rewrite` is active to enable custom clean URLs defined in `.htaccess`. Point your domain to the root directory and ensure `app/config/site.php` matches your domain name and protocol (`SITE_URL`).

🇸🇦 **العربية**

يمكن نشر التطبيق على أي بيئة استضافة تدعم PHP وApache/Nginx. يرجى التأكد من تفعيل موديل `mod_rewrite` في خادم Apache لدعم الروابط النظيفة المحددة في `.htaccess`. وربط الدومين بالمجلد الرئيسي وتحديث ملف `app/config/site.php` ليتطابق مع رابط موقعك ومبروتوكول HTTPS.

---

## Roadmap | خارطة الطريق

🇺🇸 **English**

- [ ] Online Payment Gateway integration (Credit Card, M-Mpesa, Local Wallet APIs).
- [ ] Multi-currency price toggle (YER, SAR, USD).
- [ ] Expanded analytics dashboard for tracking product page view counts (`views_count`).
- [ ] Automated PDF invoice & order summary generation.
- [ ] Customer review and rating system per gift item.

🇸🇦 **العربية**

- [ ] دمج بوابات الدفع الإلكتروني (البطاقات الائتمانية والفظفظة المحلية).
- [ ] دعم التحويل الديناميكي بين العملات (ريال يمني، ريال سعودي، دولار).
- [ ] لوحة تحليلات متقدمة لتتبع عدد مشاهدات المنتجات (`views_count`).
- [ ] إنشاء وتنزيل فواتير وملخصات الطلب بصيغة PDF.
- [ ] إضافة نظام تقييمات وآراء العملاء لكل هدية.

---

## Development Team
| Name                                         | Responsibilities                                                                                                                         |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **المهندس موسى** (Mousa Gamil Al-Awadhi)     | Technical Leadership, System Architecture, Backend Engineering, Frontend Engineering, Database Design, Documentation                     |
| **المهندس عماد** (EMAD FASIL ALGOMAY)        | Backend Engineering, Frontend Engineering • GitHub: [https://github.com/Emad20112](https://github.com/Emad20112)                         |
| **المهندس أحمد** (Ahmed Ali Musleh Al-Hetar) | Backend Engineering, Frontend Engineering • GitHub: [https://github.com/alhetarahmed83-collab](https://github.com/alhetarahmed83-collab) |

---

<div align="center">

![Inama Soft logo](public/inama-soft-logo.ico)

**Made with ❤️ by Inama Soft — Collaborative Development Group**

Mousa Gamil Al-Awadhi

Ibb, Yemen · [mousa.mc13@gmail.com](mailto:mousa.mc13@gmail.com) · [+967 772 217 218](tel:+967772217218)

[Website](https://inma-soft.vercel.app) · [LinkedIn](https://www.linkedin.com/in/mousa-al-awadhi-6518633a8) · [GitHub](https://github.com/mosaa65) · [Live Project](https://inma-soft.vercel.app)

تم التطوير بواسطة فريق Inama Soft © 2026

</div>
