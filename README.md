<div align="center">

  <!-- Banner / Logo -->
  <img src="docs/brand/goldenhome-banner.png" alt="GoldenHome Marketplace" width="860" />

  <!-- Title -->
  <h1 style="margin: 16px 0;">🛒 GoldenHome Marketplace</h1>

  <!-- Professional subtitle for resume/technical readers -->
  <p style="max-width: 920px; line-height:1.9; font-size: 15.5px;">
    A private B2B platform developed for <strong>Kadiwar Trading</strong>, designed for wholesale
    distribution of household goods — with a special focus on kitchenware. The platform follows a
    <strong>multi-vendor model</strong>: selected vendors integrate their accounting and inventory systems,
    synchronize their catalogs, and present them alongside Kadiwar’s own products in a unified catalog.
    Settlements are handled <strong>transparently and commission-based</strong> by Kadiwar.
  </p>

  <!-- Language switch buttons -->
  <p>
    <!-- If this file is the English version, the Persian link points to README.fa.md -->
    <a href="./README.fa.md">
      <img alt="Persian Version"
           src="https://img.shields.io/badge/Persian%20Version-000?style=for-the-badge&logo=readme&logoColor=fff" />
    </a>
  </p>

  <!-- Technology shields -->
  <p>
    <img src="https://img.shields.io/badge/Backend-Django%20%7C%20DRF-0C4B33?style=for-the-badge&logo=django&logoColor=fff" alt="Backend: Django & DRF" />
    <img src="https://img.shields.io/badge/Frontend-React%20Native%20%7C%20Expo-4630EB?style=for-the-badge&logo=react&logoColor=fff" alt="Frontend: React Native & Expo" />
    <img src="https://img.shields.io/badge/Database-PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=fff" alt="Database: PostgreSQL" />
    <img src="https://img.shields.io/badge/Cache-Redis-D82C20?style=for-the-badge&logo=redis&logoColor=fff" alt="Cache: Redis" />
    <img src="https://img.shields.io/badge/Infra-Docker%20%7C%20Nginx-2496ED?style=for-the-badge&logo=docker&logoColor=fff" alt="Infra: Docker & Nginx" />
  </p>

  <!-- General helpful links -->
  <p>
    <a href="https://expo.dev/client" target="_blank">
      <img src="https://img.shields.io/badge/Runs%20with%20Expo%20Go-4630EB.svg?style=flat-square&logo=EXPO&labelColor=f3f3f3&logoColor=000" alt="Runs with Expo Go">
    </a>
    <a href="https://www.djangoproject.com/" target="_blank">
      <img src="https://img.shields.io/badge/Django%20%7C%20DRF-0C4B33.svg?style=flat-square&logo=django&logoColor=0C4B33&labelColor=fff" alt="Django & DRF">
    </a>
    <a href="LICENSE">
      <img src="https://img.shields.io/badge/License-MIT-000.svg?style=flat-square" alt="MIT License">
    </a>
    <a href="CODE_OF_CONDUCT.md">
      <img src="https://img.shields.io/badge/Contributor%20Covenant-2.1-4baaaa.svg?style=flat-square" alt="Contributor Covenant 2.1">
    </a>
    <a href="CONTRIBUTING.md">
      <img src="https://img.shields.io/badge/Contributing-Guide-444.svg?style=flat-square" alt="Contributing Guide">
    </a>
  </p>

  <!-- Repo shields (since it is public) -->
  <p>
    <a href="https://github.com/PeakPy/GoldenHome-Marketplace/commits">
      <img src="https://img.shields.io/github/commit-activity/m/PeakPy/GoldenHome-Marketplace?style=flat-square&logoColor=000&label=commit%20activity&labelColor=fafafa&color=4630EB" alt="Commit Activity">
    </a>
  </p>

</div>

<hr/>

<!-- Legal note -->
<blockquote>
  <strong>Legal Notice:</strong> This repository contains only the presentable version of the project.
  Newer/production versions are not publicly available, and all rights are reserved by
  <strong>Kadiwar Trading</strong>.
</blockquote>

---

## 🚀 Getting Started

**GoldenHome Marketplace** is structured as a **Monorepo**, allowing seamless and professional management of both backend and frontend applications.
This architecture ensures the project’s development, deployment, and maintenance are unified, fast, and standardized.

---

### 📂 Root Scripts (`package.json`)

* **`configure:path`** → Runs [`configurePath.js`](./configurePath.js) to properly set up backend environment paths.
* **`configure:backend`** → Runs [`configureBackend.js`](./configureBackend.js) to prepare the Django backend environment (Python packages and environment variables).
* **`setup:backend`** → Sequentially executes `configure:path` and `configure:backend`.
* **`start:backend`** → Runs the backend start script defined in [`backend/package.json`](./backend/package.json).
* **`start:frontend`** → Runs the frontend start script defined in [`frontend/package.json`](./frontend/package.json).
* **`dev`** → Uses `concurrently` to launch both backend and frontend simultaneously for smooth development workflow.

---

### ⚙️ Backend [`backend/package.json`](./backend/package.json)

* **`start`** → Executes [`start.sh`](./backend/start.sh), which includes:

  * Activating the virtual environment (venv)
  * Applying database migrations
  * Starting the Django development server

> 🔹 On Windows, use **Git Bash** or **WSL**.
> 🔹 Ensure the file is executable: `chmod +x backend/start.sh`

---

### 🎨 Frontend [`frontend/package.json`](./frontend/package.json)

* **`start`** → Launches the application with the `expo start` command.

---
## 🛠️ Project Setup

### Prerequisites

* Node.js (LTS) + Yarn
* Python (version 3.11 or higher)
* Git
* (Optional) PostgreSQL and Redis for running the backend in full production-like mode

---

### Installation Steps

1. **Clone the Repository**

   ```bash
   git clone https://github.com/PeakPy/GoldenHome-Marketplace.git
   cd GoldenHome-Marketplace
   ```

2. **Install Dependencies**

   ```bash
   yarn install
   ```

   (All dependencies will be installed using **Yarn Workspaces** for efficient management.)

3. **Configure the Backend**

   ```bash
   yarn setup:backend
   ```

4. **Run Backend and Frontend Concurrently**

   ```bash
   yarn dev
   ```

   Or run them separately:

   ```bash
   yarn start:backend
   yarn start:frontend
   ```

---

> 💡 **Tip:**
> Before starting the backend, make sure **PostgreSQL** and **Redis** are running.
> Otherwise, certain features (authentication, caching, database operations) may not function correctly.

---
## 🔧 Configuration Notes

* The **backend API URL** should be managed from a single source in the frontend:

  * [`frontend/src/config.ts`](./frontend/src/config.ts)
  * or [`frontend/src/constants/backend.constants.ts`](./frontend/src/constants/backend.constants.ts)

* It is recommended to use **environment variables** (`.env`) or Expo’s `app.config.ts` to handle **DEV/PROD** differences.

---

## ✅ TODO

* [ ] Define the `API_URL` in one of the above files and use it consistently.
* [ ] Implement a DEV/PROD switch using environment variables or build configuration.

> The old frontend was still connected to a deprecated Heroku backend; the new backend URL must replace it.

---

## 📜 Configuration Scripts

* **`configurePath.js`** → Sets up necessary backend paths.
* **`configureBackend.js`** → Prepares the backend environment (env variables and packages).
* **`start.sh`** → Initializes the backend by:

  * Activating the virtual environment (venv)
  * Applying database migrations
  * Starting the Django development server

---

> 💡 **Tip:**
> Always update the `API_URL` variable before deploying. Inconsistent API endpoints between DEV and PROD can cause unexpected behavior in the frontend.

---

## 📂 Directory Structure

The project follows a **Monorepo architecture**. Both backend and frontend are modular and fully testable, demonstrating a professional, scalable design ready for team-based development.

<details>
<summary><em><b>Directory Tree Overview</b></em></summary>
<br>

```
.
├── backend/                 # Django/DRF backend service
│   ├── account/              # User account & payment management app
│   │   ├── migrations/
│   │   ├── tests/            # Unit tests (models, serializers, views, URLs)
│   │   ├── models.py
│   │   ├── serializers.py
│   │   ├── views.py
│   │   └── urls.py
│   ├── order/                # Order and shopping cart management
│   ├── store/                # Product management
│   ├── vendor/               # Vendor management
│   ├── core/                 # Project core (settings, urls, schema, ...)
│   ├── documentation/        # Project documentation
│   ├── media/                # Uploaded media files
│   ├── static/               # Static files
│   ├── staticfiles/          # Collected static output
│   ├── manage.py
│   ├── requirements.txt
│   ├── Procfile              # Deployment on services (Heroku/Render, etc.)
│   ├── package.json
│   ├── start.sh
│   └── README.md
│
├── frontend/                # React Native / Expo frontend app
│   ├── src/
│   │   ├── components/        # UI components (account, products, orders, etc.)
│   │   ├── context/           # State management with Context API
│   │   ├── navigation/        # Navigation stacks
│   │   ├── screens/           # Main application screens
│   │   ├── hooks/             # Custom React hooks
│   │   ├── services/          # API communication with backend
│   │   ├── utils/             # Utility functions
│   │   ├── constants/         # App constants
│   │   ├── types.ts           # TypeScript types
│   │   └── core.tsx
│   ├── native/               # Native-specific features
│   ├── web-build/            # Web build output
│   ├── assets/               # Frontend assets (images, icons, fonts)
│   ├── App.tsx
│   ├── tsconfig.json
│   ├── package.json
│   └── README.md
│
├── docs/                    # Documentation and graphic assets (logo, banner, ...)
├── configureBackend.js       # Backend configuration script
├── configurePath.js          # Path setup script
├── package.json              # Root-level scripts
├── yarn.lock
├── LICENSE                   # Project license (MIT)
├── CONTRIBUTING.md           # Contribution guide
├── CODE_OF_CONDUCT.md        # Collaboration rules
├── SECURITY.md               # Security policy
└── README.md
```

</details>

---

<p align="right"><a href="#readme-top">⬆️ Back to top</a></p>

---

## 📑 Table of Contents

* [🎨 User Experience (UX)](#-user-experience-ux)

  * [User Stories](#user-stories)
  * [Wireframes](#wireframes)

* [⚡ Features](#-features)

  * [Existing Features](#existing-features)
  * [Planned Features](#features-left-to-implement)

* [🛠️ Technologies](#-technologies)

  * [Frameworks & Libraries](#frameworks-and-libraries)
  * [Programs & Software](#programs-and-software)

* [🧪 Testing](#testing)

* [🚀 Deployment](#deployment)

* [📎 Credits](#credits)

  * [Content & Media](#content-and-media)

* [🙏 Acknowledgments](#acknowledgments)

* [📜 License](#license)

---
## 🎨 User Experience (UX)

### 👤 User Stories

#### 🆕 New Visitor Goals

* Quickly understand the platform’s capabilities.
* Easily register for an account.

#### 🔑 Returning Visitor Goals

* Securely log in to an account.
* Create new product listings.
* View and manage active/inactive listings.
* Edit listing details.
* Delete unavailable listings.
* Mark listings as “Sold.”
* Communicate directly with buyers for coordination.
* Process payments securely.
* Cancel a purchase agreement if needed.

#### 🔄 Frequent Visitor Goals

* Search through personal listings.
* Browse listings created by other users.
* Save listings of interest for later.
* Manage saved listings (add/remove).
* Delete account when no longer needed.

---

### 🖼️ Wireframes

The platform is designed to function like a **private social network**:
users can publish their products, compare prices, and manage the buying/selling process in a secure environment.

<details><summary><b>🛍️ Store</b></summary>
<br>
<div align="center">
  <img src="docs/assets/MS3_Wireframes_01.jpg" width="600" alt="Store Wireframe">
</div>
</details>
<hr>

<details><summary><b>📂 Categories</b></summary>
<br>
<div align="center">
  <img src="docs/assets/MS3_Wireframes_02.jpg" width="600" alt="Categories Wireframe">
</div>
</details>
<hr>

<details><summary><b>🔎 Search</b></summary>
<br>
<div align="center">
  <img src="docs/assets/MS3_Wireframes_03.jpg" width="600" alt="Search Wireframe">
</div>
</details>
<hr>

<details><summary><b>💳 Membership / Payments</b></summary>
<br>
<div align="center">
  <img src="docs/assets/MS3_Wireframes_02.jpg" width="600" alt="Payments Wireframe">
</div>
</details>

---

<p align="right"><a href="#readme-top">⬆️ Back to top</a></p>

---
## ⚡ Features

### ✅ Existing Features

#### 🏬 Store

All product-related capabilities for vendors. Vendors can organize their store so that their products are presented in a structured and user-friendly way.

**Capabilities**

* **Product Management**: Add, edit, and delete products.
* **Category Organization**: Group products into categories for easier browsing.
* **Image Upload**: Upload and manage product images for each listing.

**Actions**

* Add, edit, and delete products *(Registered Vendor)*
* Categorize products and create subcategories *(Registered Vendor)*
* Upload and manage product images *(Registered Vendor)*
* Save or un-save a product listing *(Registered User)*

---

#### 👤 Vendor Registration

Each user can register as a **Vendor** and manage their own store.
Account management includes sign up, sign in/out, and interactions with buyers.

For security:

* Only the `username` is stored in **localStorage**.
* Tokens are kept **in memory**.
* A logout event triggers a **storage event listener** to clear tokens and usernames across all open tabs.

**Capabilities**

* **Vendor Registration**: Users can register as vendors to sell products.
* **Account Management**: Update profile and contact information.
* **Order Fulfillment**: Manage orders, including processing and shipping.
* **Networking**: Connect with other vendors as “friends” for collaboration.

**Actions**

* Register as a vendor *(New User)*
* Log in *(Registered Vendor)*
* Log out *(Registered Vendor)*
* Update account information *(Registered Vendor)*
* Add friends / connect with other vendors *(Registered Vendor)*
* View and manage orders *(Registered Vendor)*
* Track and manage sales history *(Registered Vendor)*

---

#### 📦 Orders

The order module handles the entire purchase process. Customers can place orders, and vendors can update their status.

**Capabilities**

* **Order Creation**: Customers can place orders for listed products.
* **Order Status**: Vendors can update order status (e.g., processing, shipped, completed).
* **Order History**: Both customers and vendors can view past orders.

**Actions**

* Place orders *(Registered User)*
* Update order status *(Registered Vendor)*
* View order history *(Registered User & Vendor)*

---

### 🛠️ Features Left to Implement

#### 📚 Collections

The ability to group products into **Collections** or **bulk deals**.
Each collection consists of a name and a list of product listings. In **edit mode**, it is displayed as a form; in **view mode**, as a structured list.

**Actions**

* Create, edit, and delete collections *(Registered Owner)*
* Add or remove products from a collection *(Registered Owner)*

---

#### 🔎 Search

Search is enabled on the `title` and `description` fields, with filters for `tags` and `product_type`.
The UI is designed to return filtered, relevant results quickly.

**Actions**

* Search product listings created by others *(Any User)*
* Filter product listings by type *(Any User)*
* Filter product listings by tags *(Any User)*
* Save or un-save search results *(Registered User)*
* Perform CRUD operations on personal product listings *(Registered Owner)*

---

<p align="right"><a href="#readme-top">⬆️ Back to top</a></p>

---

## 🛠️ Technologies

### 📦 Frameworks & Libraries

* ### [📱 Frontend (`cd frontend`)](https://github.com/PeakPy/GoldenHome-Marketplace/tree/master/frontend)

  The frontend is built with **React Native** and **TypeScript**.
  Full details of frameworks and libraries are documented in the [frontend directory](https://github.com/PeakPy/GoldenHome-Marketplace/tree/master/frontend).

  ➡️ [Go to frontend](https://github.com/PeakPy/GoldenHome-Marketplace/tree/master/frontend)

* ### [⚙️ Backend (`cd backend`)](https://github.com/PeakPy/GoldenHome-Marketplace/tree/master/backend)

  The backend is developed with **Python/Django** and **Django Rest Framework (DRF)**.
  More details on frameworks and libraries can be found in the [backend directory](https://github.com/PeakPy/GoldenHome-Marketplace/tree/master/backend).

  ➡️ [Go to backend](https://github.com/PeakPy/GoldenHome-Marketplace/tree/master/backend)

---

### 💻 Programs & Software

* [📝 **VSCode**](https://code.visualstudio.com/) — Main IDE used for development.
* [🌿 **Git**](https://git-scm.com/) — Version control system for commits and collaboration.
* [🐙 **GitHub**](https://github.com/) — Primary code hosting and team collaboration platform.
* [🎨 **Adobe XD**](https://www.adobe.com/sea/products/xd.html) — Design and wireframing tool for UI/UX mockups.

---

<p align="right"><a href="#readme-top">⬆️ Back to top</a></p>

---
## 🧪 Testing

### 👥 User Testing

To ensure a smooth user experience, real-world test scenarios were designed and executed.

#### 🆕 New Visitor

* **Quick understanding of the platform**: Visit homepage → Marketplace description displayed → User understands platform functionality.
* **Account registration**: Click `Sign up` → Fill out form (username, email, password) → Handle duplicate username error with toast alert → Redirect to profile page → Successful registration.

#### 🔑 Returning Visitor

* **Secure login**: Click `Sign in` → Enter email/password → Success toast alert → Redirect to profile.
* **Create product listing**: Click `Add New Product` → Fill out form (title, description, tags, image) → Submit → Success toast → Listing displayed in profile.
* **View product listing**: Visit profile → User’s product listings displayed.
* **Edit product listing**: Click `Edit this product` → Update description, image, and tags → Submit → Success toast → Updated listing in profile.
* **Delete product listing**: Click `Delete` in edit form → Confirmation modal → Success toast → Listing removed.
* **Manage collections**: Create, view, edit, and delete product collections (form-based with confirmation modals).
* **Communicate with buyer/seller**: Use `Interested Buyer` or `Contact Seller` → Internal chat/messaging opens.
* **Payments & transactions**: View, pay, or cancel transactions through a secure payment gateway.

#### 🔄 Frequent Visitor

* **Search products**: Click `Search Products` → Results based on text/tags/product type with filters and pagination.
* **Save/unsave listings**: Save products of interest or remove from “Saves.”
* **Manage saved listings**: View complete list in “Saved Listings.”
* **Delete account**: Click `Delete My Account` → Confirmation modal → Account removed from database → Login disabled.

---

### 💻 Code Testing

#### 📱 Frontend

* **Performance / Accessibility / Best Practices / SEO / PWA**:
  Tested with [Lighthouse](https://developers.google.com/web/tools/lighthouse) on Vercel.

  * A new audit was triggered on every `git push`, and results were stored as badges using [lighthouse-badges](https://github.com/Daniellsty/lighthouse-badges).
  * Key metrics (Performance & Accessibility) were reviewed after each push and issues addressed.

  ```bash
  lighthouse-badges \
    -o docs/badges -r \
    -u https://goldenhome.vercel.app/ [... other urls]
  ```

* **Accessibility Testing**:
  Validated with [ChromeVox](https://chrome.google.com/webstore/detail/chromevox-classic-extensi/kgejglhpjiefppelpmljglcjbhoiplfn).

  * Adjusted `tabindex` in navigation.
  * Refined HTML5 semantic elements for clearer `role` attributes.

* **Browser Testing**:
  Cross-browser/device compatibility was verified using in-browser dev tools and real devices:

  * Chrome 83
  * Firefox 82
  * Opera 72
  * Safari 14

  Tested on **iPhone 11 Pro**, **MacBook Pro 15"**, and **iPad Pro 12.9"**.

---

#### ⚙️ Backend

* **Unit & Integration Tests**:
  The backend leverages **Django’s built-in Test Framework** with `pytest-django` for extended coverage.

  * Tests are organized per app (e.g., `account/tests`, `order/tests`, `store/tests`, `vendor/tests`).
  * Each module contains tests for **models**, **serializers**, **views**, and **URLs**.
  * `pytest` fixtures are used to generate test data for reproducibility.

  ```bash
  # Run all backend tests
  cd backend
  pytest --disable-warnings -q
  ```

* **Continuous Integration (CI)**:
  Test execution is automated in GitHub Actions pipelines:

  * Runs linting (`flake8`, `black`) and security checks (`bandit`).
  * Applies migrations in a fresh PostgreSQL test database.
  * Executes the full test suite before allowing merge to `main`.

* **Coverage Reporting**:
  `pytest-cov` is used to measure code coverage.
  Coverage thresholds are enforced to maintain code quality.

  ```bash
  pytest --cov=apps --cov-report=term-missing
  ```

* **API Testing**:
  DRF’s `APIClient` is used to validate endpoints, authentication flows, and permission logic.
  Example: ensuring vendors cannot access restricted resources without proper tokens.

---

<p align="right"><a href="#readme-top">⬆️ Back to top</a></p>

---

## 🚀 Deployment

The frontend of the project is built with **TypeScript** and **React Native**, bootstrapped with **Expo**.
Quick demo builds can be tested and executed using **Snack**.

The backend is developed with **Python/Django Rest Framework**, serving a **PostgreSQL** database via RESTful APIs.

---

### 📱 [Frontend (`cd frontend`)](https://github.com/PeakPy/GoldenHome-Marketplace/tree/master/frontend)

Full deployment instructions for the frontend are documented in the
[frontend directory](https://github.com/PeakPy/GoldenHome-Marketplace/tree/master/frontend).

➡️ [Go to frontend](https://github.com/PeakPy/GoldenHome-Marketplace/tree/master/frontend)

---

### ⚙️ [Backend (`cd backend`)](https://github.com/PeakPy/GoldenHome-Marketplace/tree/master/backend)

Backend deployment steps, including database and server configuration, are documented in the
[backend directory](https://github.com/PeakPy/GoldenHome-Marketplace/tree/master/backend).

➡️ [Go to backend](https://github.com/PeakPy/GoldenHome-Marketplace/tree/master/backend)

---

<p align="right"><a href="#readme-top">⬆️ Back to top</a></p>

---
## 🙌 Credits & Acknowledgments

### 📎 Content & Media

* Test data and product samples used to populate the database were randomly collected during development.
* Each product’s reference link is stored in the `source` field to ensure transparency and traceability.

---

### 🙏 Acknowledgments

#### ⚙️ ESLint & TypeScript Configuration

* [ESLint + TypeScript + Prettier](https://dev.to/benweiser/how-to-set-up-eslint-typescript-prettier-with-create-react-app-3675)
* [TypeScript + ESLint + Prettier with Airbnb style guides on VSCode](https://medium.com/react-courses/react-create-react-app-v3-4-1-a55f3e7a8d6d)
* [Airbnb JavaScript style guide — Key takeaways](https://medium.com/docon/airbnb-javascript-style-guide-key-takeaways-ffd0370c053)
* [Configuring ESLint & Prettier in a React + TypeScript App](https://rajduraisamy.medium.com/config-eslint-prettier-in-typescript-react-app-c92ebf14a896)

#### ⚛️ ReactJS & TypeScript References

* [Building ReactJS components with TypeScript (complete beginner’s guide + cheatsheet)](https://medium.com/react-courses/instant-write-reactjs-typescript-components-complete-beginners-guide-with-a-cheatsheet-e32a76022a44)

#### 🔗 DRF + React/NextJS

* [Build an e-commerce store with Next.js & Django Rest Framework](https://www.youtube.com/watch?v=AuRmc9OTC1s)

---

<p align="right"><a href="#readme-top">⬆️ Back to top</a></p>

---

## 📜 License

This project is licensed under the [MIT License](/LICENSE).
All rights reserved © **PeakPy (Ehsan Akbari)**.

---

<p align="right"><a href="#readme-top">⬆️ Back to top</a></p>

