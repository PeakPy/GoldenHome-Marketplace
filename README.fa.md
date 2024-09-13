<div align="center" dir="rtl">

  <!-- بنر/لوگو -->
  <img src="docs/brand/goldenhome-banner.png" alt="GoldenHome Marketplace" width="860" />

  <!-- عنوان -->
  <h1 style="margin: 16px 0;">🛒 گلدن‌هوم مارکت‌پلیس</h1>

  <!-- زیرعنوان حرفه‌ای برای رزومه/فنی‌ها -->
  <p style="max-width: 920px; line-height:1.9; font-size: 15.5px;">
    پلتفرم خصوصی B2B برای <strong>بازرگانی کدیور</strong> جهت عرضه و خرید عمده‌ی لوازم خانه ـ با تمرکز تخصصی بر
    لوازم آشپزخانه. این سامانه با مدل <strong>چندفروشندگی</strong> کار می‌کند: فروشندگان منتخب پس از اتصال به
    نرم‌افزار حسابداری و انبارداری خود، کاتالوگ‌شان را همگام کرده و در کنار کاتالوگ بازرگانی، در یک
    <strong>کاتالوگ یکپارچه</strong> نمایش داده می‌شود. تسویه‌ها <strong>پورسانتی و شفاف</strong> توسط بازرگانی انجام می‌گردد.
  </p>

  <!-- دکمه‌های سوییچ زبان -->
  <p>
    <!-- اگر این فایل نسخه فارسی است، لینک انگلیسی به README.md درست است -->
    <a href="./README.md">
      <img alt="English Version"
           src="https://img.shields.io/badge/English%20Version-000?style=for-the-badge&logo=readme&logoColor=fff" />
    </a>
  </p>

  <!-- شیلدهای تکنولوژی -->
  <p>
    <img src="https://img.shields.io/badge/Backend-Django%20%7C%20DRF-0C4B33?style=for-the-badge&logo=django&logoColor=fff" alt="Backend: Django & DRF" />
    <img src="https://img.shields.io/badge/Frontend-React%20Native%20%7C%20Expo-4630EB?style=for-the-badge&logo=react&logoColor=fff" alt="Frontend: React Native & Expo" />
    <img src="https://img.shields.io/badge/Database-PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=fff" alt="Database: PostgreSQL" />
    <img src="https://img.shields.io/badge/Cache-Redis-D82C20?style=for-the-badge&logo=redis&logoColor=fff" alt="Cache: Redis" />
    <img src="https://img.shields.io/badge/Infra-Docker%20%7C%20Nginx-2496ED?style=for-the-badge&logo=docker&logoColor=fff" alt="Infra: Docker & Nginx" />
  </p>

  <!-- لینک‌های کمکی عمومی -->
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

  <!-- شیلدهای ریپو (چون پابلیک است) -->
  <p>
    <a href="https://github.com/PeakPy/GoldenHome-Marketplace/commits">
      <img src="https://img.shields.io/github/commit-activity/m/PeakPy/GoldenHome-Marketplace?style=flat-square&logoColor=000&label=commit%20activity&labelColor=fafafa&color=4630EB" alt="Commit Activity">
    </a>
  </p>

</div>

<hr/>

<!-- نوت حقوق انتشار -->
<blockquote dir="rtl">
  <strong>نکته حقوقی:</strong> این ریپازیتوری صرفاً شامل نسخهٔ ارائه‌پذیر پروژه است. نسخه‌های جدیدتر/نهایی عملیاتی
  حق انتشار عمومی ندارند و کلیهٔ حقوق آن‌ها متعلق به <strong>بازرگانی کدیور</strong> است.
</blockquote>

---
## 🚀 شروع کار

**گلدن‌هوم مارکت‌پلیس** به‌صورت یک **مونو‌ریپو (Monorepo)** طراحی شده تا مدیریت هم‌زمان بک‌اند و فرانت‌اند ساده و حرفه‌ای انجام شود.
این ساختار باعث می‌شود توسعه، استقرار و نگهداری پروژه یکپارچه، سریع و استاندارد باشد.

---

### 📂 اسکریپت‌های ریشه (`package.json`)

* **`configure:path`** → اجرای [`configurePath.js`](./configurePath.js) برای تنظیم صحیح مسیرها (Path) در بک‌اند.
* **`configure:backend`** → اجرای [`configureBackend.js`](./configureBackend.js) برای آماده‌سازی محیط Django (پکیج‌های پایتون و متغیرهای محیطی).
* **`setup:backend`** → اجرای پشت‌سرهم `configure:path` و `configure:backend`.
* **`start:backend`** → اجرای اسکریپت استارت تعریف‌شده در [`backend/package.json`](./backend/package.json).
* **`start:frontend`** → اجرای اسکریپت استارت تعریف‌شده در [`frontend/package.json`](./frontend/package.json).
* **`dev`** → اجرای هم‌زمان بک‌اند و فرانت‌اند با `concurrently` برای توسعه راحت‌تر.

---

### ⚙️ بک‌اند [`backend/package.json`](./backend/package.json)

* **`start`** → اجرای [`start.sh`](./backend/start.sh) که شامل مراحل زیر است:

  * فعال‌سازی محیط مجازی (venv)
  * اعمال مایگریشن‌های دیتابیس
  * اجرای سرور توسعه Django

> 🔹 در ویندوز از **Git Bash** یا **WSL** استفاده کنید.
> 🔹 مطمئن شوید فایل قابل اجراست: `chmod +x backend/start.sh`

---

### 🎨 فرانت‌اند [`frontend/package.json`](./frontend/package.json)

* **`start`** → اجرای اپلیکیشن با دستور `expo start`.

---

## 🛠️ راه‌اندازی پروژه

### پیش‌نیازها

* Node.js (LTS) + Yarn
* Python (نسخه 3.11 یا بالاتر)
* Git
* (اختیاری) PostgreSQL و Redis برای اجرای کامل بک‌اند

### مراحل نصب

1. **کلون کردن ریپو**

   ```bash
   git clone https://github.com/PeakPy/GoldenHome-Marketplace.git
   cd GoldenHome-Marketplace
   ```

2. **نصب وابستگی‌ها**

   ```bash
   yarn install
   ```

   (تمام وابستگی‌ها با استفاده از Yarn Workspaces نصب می‌شوند.)

3. **پیکربندی بک‌اند**

   ```bash
   yarn setup:backend
   ```

4. **اجرای هم‌زمان بک‌اند و فرانت‌اند**

   ```bash
   yarn dev
   ```

 یا جداگانه:

   ```bash
   yarn start:backend
   yarn start:frontend
   ```

---

## 🔧 نکات پیکربندی

* آدرس **API بک‌اند** باید در فرانت‌اند از یک منبع واحد مدیریت شود:

  * [`frontend/src/config.ts`](./frontend/src/config.ts)
  * یا [`frontend/src/constants/backend.constants.ts`](./frontend/src/constants/backend.constants.ts)

* پیشنهاد می‌شود برای مدیریت تفاوت‌های **DEV/PROD** از متغیرهای محیطی (`.env`) یا پیکربندی Expo (`app.config.ts`) استفاده کنید.

---

## ✅ TODO

* [ ] مقدار `API_URL` را در یکی از فایل‌های بالا مشخص کنید و مبنا قرار دهید.
* [ ] سوییچ DEV/PROD را با متغیرهای محیطی یا پیکربندی بیلد مدیریت کنید.

> نسخه قدیمی فرانت‌اند به یک بک‌اند غیرفعال (Heroku) متصل بود؛ باید آدرس جدید بک‌اند جایگزین شود.

---

## 📜 اسکریپت‌های پیکربندی (Configuration Scripts)

* **`configurePath.js`** → تنظیم مسیرهای موردنیاز بک‌اند.
* **`configureBackend.js`** → آماده‌سازی محیط بک‌اند (متغیرها و پکیج‌ها).
* **`start.sh`** → اجرای بک‌اند شامل:

  * فعال‌سازی venv
  * اعمال مایگریشن‌ها
  * اجرای سرور Django

---
## 📂 ساختار پوشه‌ها

پروژه در قالب یک **مونو‌ریپو** طراحی شده است. بخش بک‌اند و فرانت‌اند هر کدام ساختار ماژولار و تست‌پذیر دارند. این موضوع نشان‌دهنده‌ی معماری حرفه‌ای، مقیاس‌پذیر و آماده برای توسعه‌ی تیمی است.

<details>
<summary><em><b>نمای کلی دایرکتوری‌ها</b></em></summary>
<br>

```
.
├── backend/                 # سرویس بک‌اند Django/DRF
│   ├── account/              # اپ مدیریت حساب کاربری + پرداخت
│   │   ├── migrations/
│   │   ├── tests/            # تست‌های واحد (مدل، سریالایزر، ویو، URL)
│   │   ├── models.py
│   │   ├── serializers.py
│   │   ├── views.py
│   │   └── urls.py
│   ├── order/                # مدیریت سفارش و سبد خرید
│   ├── store/                # مدیریت محصولات
│   ├── vendor/               # مدیریت فروشندگان
│   ├── core/                 # هسته پروژه (settings, urls, schema, ...)
│   ├── documentation/        # داکیومنت‌های پروژه
│   ├── media/                # فایل‌های بارگذاری‌شده
│   ├── static/               # فایل‌های استاتیک
│   ├── staticfiles/          # خروجی جمع‌آوری استاتیک
│   ├── manage.py
│   ├── requirements.txt
│   ├── Procfile              # دیپلوی روی سرویس‌ها (مثل Heroku/Render)
│   ├── package.json
│   ├── start.sh
│   └── README.md
│
├── frontend/                # اپلیکیشن فرانت‌اند (React Native/Expo)
│   ├── src/
│   │   ├── components/        # کامپوننت‌های UI (اکانت، محصولات، سفارشات...)
│   │   ├── context/           # مدیریت state با Context API
│   │   ├── navigation/        # استک‌نویگیشن‌ها
│   │   ├── screens/           # صفحات اصلی
│   │   ├── hooks/             # هوک‌های سفارشی
│   │   ├── services/          # ارتباط با API بک‌اند
│   │   ├── utils/             # توابع کمکی
│   │   ├── constants/         # ثابت‌ها
│   │   ├── types.ts           # تایپ‌های TypeScript
│   │   └── core.tsx
│   ├── native/               # بخش Native اختصاصی
│   ├── web-build/            # خروجی build وب
│   ├── assets/               # تصاویر و منابع فرانت‌اند
│   ├── App.tsx
│   ├── tsconfig.json
│   ├── package.json
│   └── README.md
│
├── docs/                    # مستندات و دارایی‌های گرافیکی (لوگو، بنر، ...)
├── configureBackend.js       # اسکریپت پیکربندی بک‌اند
├── configurePath.js          # اسکریپت تنظیم مسیرها
├── package.json              # اسکریپت‌های سطح ریشه
├── yarn.lock
├── LICENSE                   # لایسنس پروژه (MIT)
├── CONTRIBUTING.md           # راهنمای مشارکت
├── CODE_OF_CONDUCT.md        # قوانین همکاری
├── SECURITY.md               # سیاست امنیتی
└── README.md
```

</details>

---

<p align="right"><a href="#readme-top">⬆️ بازگشت به بالا</a></p>

---
## 📑 فهرست مطالب

* [🎨 تجربه کاربری (UX)](#-تجربه-کاربری-ux)

  * [User Stories](#user-stories)
  * [Wireframes](#wireframes)

* [⚡ ویژگی‌ها (Features)](#-ویژگیها-features)

  * [ویژگی‌های موجود](#existing-features)
  * [ویژگی‌های در حال توسعه](#features-left-to-implement)

* [🛠️ فناوری‌ها (Technologies)](#-فناوریها-technologies)

  * [فریم‌ورک‌ها و کتابخانه‌ها](#frameworks-and-libraries)
  * [نرم‌افزارها و ابزارها](#programs-and-software)

* [🧪 تست‌ها (Testing)](#testing)

* [🚀 استقرار (Deployment)](#deployment)

* [📎 منابع (Credits)](#credits)

  * [محتوا و رسانه‌ها](#content-and-media)

* [🙏 قدردانی (Acknowledgments)](#acknowledgments)

* [📜 لایسنس (License)](#license)

---
## 🎨 تجربه کاربری (UX)

### 👤 سناریوهای کاربر (User Stories)

#### 🆕 اهداف کاربر جدید

* آشنایی سریع با امکانات پلتفرم.
* امکان ثبت‌نام ساده و سریع.

#### 🔑 اهداف کاربر بازگشتی

* ورود امن به حساب کاربری.
* ایجاد آگهی برای محصولات.
* مشاهده و مدیریت آگهی‌های فعال و غیرفعال.
* ویرایش جزئیات آگهی.
* حذف آگهی‌های ناموجود.
* علامت‌گذاری آگهی به‌عنوان «فروخته‌شده».
* ارتباط مستقیم با خریدار برای هماهنگی.
* پردازش امن پرداخت‌ها.
* امکان لغو توافق خرید.

#### 🔄 اهداف کاربر پرتکرار

* جستجو در میان آگهی‌های خود.
* مرور آگهی‌های دیگران.
* ذخیره‌ی آگهی‌های مورد علاقه.
* مدیریت لیست ذخیره‌ها (افزودن/حذف).
* امکان حذف حساب کاربری.

---

### 🖼️ وایرفریم‌ها (Wireframes)

این پلتفرم به‌گونه‌ای طراحی شده که شبیه یک **شبکه اجتماعی خصوصی** عمل می‌کند:
کاربران می‌توانند محصولات خود را منتشر کنند، قیمت‌ها را مقایسه نمایند و فرآیند خریدوفروش را در یک محیط امن مدیریت کنند.

<details><summary><b>🛍️ فروشگاه (Store)</b></summary>
<br>
<div align="center">
  <img src="docs/assets/MS3_Wireframes_01.jpg" width="600" alt="Store Wireframe">
</div>
</details>
<hr>

<details><summary><b>📂 دسته‌بندی‌ها (Categories)</b></summary>
<br>
<div align="center">
  <img src="docs/assets/MS3_Wireframes_02.jpg" width="600" alt="Categories Wireframe">
</div>
</details>
<hr>

<details><summary><b>🔎 جستجو (Search)</b></summary>
<br>
<div align="center">
  <img src="docs/assets/MS3_Wireframes_03.jpg" width="600" alt="Search Wireframe">
</div>
</details>
<hr>

<details><summary><b>💳 عضویت و پرداخت (Membership / Payments)</b></summary>
<br>
<div align="center">
  <img src="docs/assets/MS3_Wireframes_02.jpg" width="600" alt="Payments Wireframe">
</div>
</details>

---

<p align="right"><a href="#readme-top">⬆️ بازگشت به بالا</a></p>

---
## ⚡ ویژگی‌ها (Features)

### ✅ ویژگی‌های موجود (Existing Features)

#### 🏬 فروشگاه (Store)

امکانات مرتبط با مدیریت محصولات و فروشنده‌ها. فروشندگان می‌توانند فروشگاه خود را سازمان‌دهی کنند تا محصولاتشان به‌صورت مرتب و قابل مرور نمایش داده شود.

**قابلیت‌ها**

* **مدیریت محصول**: افزودن، ویرایش و حذف محصولات.
* **سازمان‌دهی دسته‌بندی‌ها**: گروه‌بندی محصولات برای مرور آسان‌تر.
* **آپلود تصویر**: بارگذاری و مدیریت تصاویر برای هر محصول.

**اکشن‌ها**

* افزودن، ویرایش و حذف محصول *(فروشنده ثبت‌شده)*
* دسته‌بندی و ایجاد زیردسته‌ها *(فروشنده ثبت‌شده)*
* آپلود و مدیریت تصاویر محصول *(فروشنده ثبت‌شده)*
* ذخیره و لغو ذخیره‌ی یک محصول *(کاربر ثبت‌شده)*

---

#### 👤 ثبت‌نام فروشنده (Vendor Registration)

هر کاربر می‌تواند به‌عنوان «فروشنده» ثبت‌نام کند و فروشگاه اختصاصی خود را مدیریت نماید.
مدیریت حساب شامل ثبت‌نام، ورود، خروج و همچنین تعاملات با خریداران است.
برای امنیت بیشتر، فقط `username` در localStorage نگهداری می‌شود و `tokens` در حافظه؛ خروج از سیستم در همه تب‌ها با یک event listener مدیریت می‌شود.

**قابلیت‌ها**

* **ثبت‌نام فروشنده**: کاربران می‌توانند فروشنده شوند.
* **مدیریت حساب**: بروزرسانی پروفایل و اطلاعات تماس.
* **مدیریت سفارش‌ها**: پردازش و ارسال سفارش‌ها.
* **شبکه‌سازی**: افزودن فروشندگان دیگر به‌عنوان «دوست» برای همکاری.

**اکشن‌ها**

* ثبت‌نام به‌عنوان فروشنده *(کاربر جدید)*
* ورود به حساب *(فروشنده ثبت‌شده)*
* خروج از حساب *(فروشنده ثبت‌شده)*
* بروزرسانی اطلاعات حساب *(فروشنده ثبت‌شده)*
* افزودن دوستان/ارتباط با فروشندگان دیگر *(فروشنده ثبت‌شده)*
* مشاهده و مدیریت سفارش‌ها *(فروشنده ثبت‌شده)*
* مشاهده و پیگیری تاریخچه فروش *(فروشنده ثبت‌شده)*

---

#### 📦 سفارش‌ها (Order)

بخش سفارش مسئول فرایند خرید و فروش است. کاربران می‌توانند سفارش ثبت کنند و فروشندگان وضعیت سفارش را مدیریت کنند.

**قابلیت‌ها**

* **ایجاد سفارش**: مشتریان می‌توانند برای محصولات ثبت‌شده سفارش بگذارند.
* **وضعیت سفارش**: فروشندگان می‌توانند وضعیت سفارش (درحال پردازش، ارسال‌شده، تکمیل‌شده) را بروزرسانی کنند.
* **تاریخچه سفارش**: هر دو طرف (کاربر و فروشنده) می‌توانند سفارش‌های گذشته را مشاهده کنند.

**اکشن‌ها**

* ثبت سفارش *(کاربر ثبت‌شده)*
* بروزرسانی وضعیت سفارش *(فروشنده ثبت‌شده)*
* مشاهده تاریخچه سفارش‌ها *(کاربر ثبت‌شده و فروشنده)*

---

### 🛠️ ویژگی‌های در حال توسعه (Features Left to Implement)

#### 📚 کالکشن‌ها (Collections)

قابلیت گروه‌بندی محصولات در قالب «کالکشن» یا معاملات عمده (`bulk deals`).
هر کالکشن شامل یک نام و لیست محصولات است که در حالت ویرایش به‌صورت فرم و در حالت نمایش به‌صورت لیست ارائه می‌شود.

**اکشن‌ها**

* ایجاد، ویرایش و حذف کالکشن *(مالک ثبت‌شده)*
* افزودن یا حذف محصولات از کالکشن *(مالک ثبت‌شده)*

---

#### 🔎 جستجو (Search)

جستجو روی فیلدهای عنوان و توضیحات محصولات انجام می‌شود و امکان فیلتر براساس `tags` و `product_type` وجود دارد.
UI طراحی شده است تا نتایج به‌صورت سریع و فیلترشده نمایش داده شوند.

**اکشن‌ها**

* جستجوی محصولات سایر کاربران *(همه کاربران)*
* فیلتر محصولات براساس نوع *(همه کاربران)*
* فیلتر محصولات براساس تگ‌ها *(همه کاربران)*
* ذخیره و لغو ذخیره‌ی نتایج جستجو *(کاربر ثبت‌شده)*
* انجام عملیات CRUD روی محصولات از طریق جستجو *(مالک ثبت‌شده)*

---
## 🛠️ فناوری‌ها (Technologies)

### 📦 فریم‌ورک‌ها و کتابخانه‌ها (Frameworks & Libraries)

* ### [📱 فرانت‌اند (`cd frontend`)](https://github.com/PeakPy/GoldenHome-Marketplace/tree/master/frontend)

  بخش فرانت‌اند با **React Native** و **TypeScript** توسعه داده شده است. جزئیات کامل فریم‌ورک‌ها و کتابخانه‌های مورد استفاده در [دایرکتوری frontend](https://github.com/PeakPy/GoldenHome-Marketplace/tree/master/frontend) موجود است.

  ➡️ [رفتن به frontend](https://github.com/PeakPy/GoldenHome-Marketplace/tree/master/frontend)

* ### [⚙️ بک‌اند (`cd backend`)](https://github.com/PeakPy/GoldenHome-Marketplace/tree/master/backend)

  بخش بک‌اند با **Python/Django** و **Django Rest Framework** توسعه داده شده است. توضیحات تکمیلی در مورد فریم‌ورک‌ها و کتابخانه‌ها در [دایرکتوری backend](https://github.com/PeakPy/GoldenHome-Marketplace/tree/master/backend) قرار دارد.

  ➡️ [رفتن به backend](https://github.com/PeakPy/GoldenHome-Marketplace/tree/master/backend)

---

### 💻 برنامه‌ها و نرم‌افزارها (Programs & Software)

* [📝 **VSCode**](https://code.visualstudio.com/) — محیط توسعه (IDE) اصلی برای کدنویسی پروژه.
* [🌿 **Git**](https://git-scm.com/) — سیستم کنترل نسخه مورد استفاده برای commit و push به گیت‌هاب.
* [🐙 **GitHub**](https://github.com/) — هاست اصلی سورس‌کد و مدیریت همکاری تیمی.
* [🎨 **Adobe XD**](https://www.adobe.com/sea/products/xd.html) — ابزار طراحی و ماکاپ وایرفریم‌ها.

---

<p align="right"><a href="#readme-top">⬆️ بازگشت به بالا</a></p>

---
## 🧪 تست‌ها (Testing)

### 👥 تست کاربری (User Testing)

برای اطمینان از تجربه‌ی روان کاربر، سناریوهای تست واقعی طراحی و اجرا شد.

#### 🆕 کاربر جدید

* **درک سریع از پلتفرم**: ورود به صفحه اصلی → نمایش توضیحات «Marketplace» → کاربر متوجه عملکرد سامانه می‌شود.
* **ثبت‌نام حساب کاربری**: کلیک روی `Sign up` → پر کردن فرم (نام کاربری، ایمیل، رمز عبور) → مدیریت خطای «نام کاربری تکراری» با toast → هدایت به صفحه پروفایل → ثبت موفق.

#### 🔑 کاربر بازگشتی

* **ورود امن**: کلیک روی `Sign in` → پر کردن ایمیل/پسورد → نمایش toast موفقیت → هدایت به پروفایل.
* **ایجاد محصول**: کلیک روی `Add New Product` → فرم (عنوان، توضیحات، تگ‌ها، تصویر) → ارسال → toast موفق → نمایش محصول در پروفایل.
* **مشاهده محصول**: ورود به پروفایل → نمایش لیست محصولات کاربر.
* **ویرایش محصول**: کلیک روی `Edit this product` → تغییر توضیحات، تصویر و تگ‌ها → ارسال → toast موفق → بروزرسانی در پروفایل.
* **حذف محصول**: کلیک روی `Delete` در فرم ویرایش → نمایش modal تأیید → حذف موفق با toast.
* **مدیریت کالکشن‌ها**: ایجاد، مشاهده، ویرایش و حذف کالکشن محصولات (با فرم انتخابی و modal تأیید).
* **ارتباط با خریدار/فروشنده**: گزینه‌ی `Interested Buyer` یا `Contact Seller` → باز شدن چت/پیام‌رسان داخلی.
* **پرداخت و تراکنش‌ها**: مشاهده/پرداخت/لغو تراکنش‌ها از طریق gateway امن.

#### 🔄 کاربر پرتکرار

* **جستجوی محصولات**: کلیک روی `Search Products` → نتایج براساس متن/تگ/نوع محصول + قابلیت فیلتر و pagination.
* **ذخیره/لغو ذخیره**: ذخیره محصولات مورد علاقه یا حذف آن‌ها از لیست «Saves».
* **مدیریت ذخیره‌ها**: مشاهده لیست کامل «Saved Listings».
* **حذف حساب کاربری**: کلیک روی `Delete My Account` → modal تأیید → حذف از دیتابیس → غیرفعال‌شدن ورود.

---

### 💻 تست کد (Code Testing)

#### 📱 فرانت‌اند

* **Performance / Accessibility / Best Practices / SEO / PWA**:
  از ابزار [Lighthouse](https://developers.google.com/web/tools/lighthouse) در Vercel استفاده شد.

  * هر `git push` تست جدید اجرا و نتایج به‌صورت badge با [lighthouse-badges](https://github.com/Daniellsty/lighthouse-badges) ذخیره شد.
  * متریک‌های اصلی (Performance و Accessibility) در هر push بررسی و مشکلات برطرف شدند.

  ```bash
  lighthouse-badges \
    -o docs/badges -r \
    -u https://goldenhome.vercel.app/ [... urls دیگر]
  ```

* **Accessibility Testing**:
  با [ChromeVox](https://chrome.google.com/webstore/detail/chromevox-classic-extensi/kgejglhpjiefppelpmljglcjbhoiplfn) پروژه به‌صورت کامل با screen reader تست شد.

  * اصلاح tabindex در navigation
  * بازبینی عناصر HTML5 برای وضوح `role`

* **Browser Testing**:
  سازگاری در مرورگرها و دستگاه‌های مختلف بررسی شد:

  * Chrome 83
  * Firefox 82
  * Opera 72
  * Safari 14
    روی iPhone 11 Pro، MacBook Pro 15" و iPad Pro 12.9"

---

<p align="right"><a href="#readme-top">⬆️ بازگشت به بالا</a></p>

---
## 🚀 استقرار (Deployment)

فرانت‌اند پروژه با **TypeScript** و **React Native** پیاده‌سازی شده و با استفاده از **Expo** بوت‌استرپ شده است. نسخه‌های دموی سریع از طریق **Snack** تست و اجرا می‌شوند.
بک‌اند با **Python/Django Rest Framework** توسعه داده شده و یک پایگاه داده **PostgreSQL** را از طریق APIهای RESTful سرو می‌کند.

### 📱 [فرانت‌اند (`cd frontend`)](https://github.com/PeakPy/GoldenHome-Marketplace/tree/master/frontend)

جزئیات کامل مراحل استقرار فرانت‌اند در [دایرکتوری frontend](https://github.com/PeakPy/GoldenHome-Marketplace/tree/master/frontend) موجود است.

➡️ [رفتن به frontend](https://github.com/PeakPy/GoldenHome-Marketplace/tree/master/frontend)

---

### ⚙️ [بک‌اند (`cd backend`)](https://github.com/PeakPy/GoldenHome-Marketplace/tree/master/backend)

راهنمای استقرار بک‌اند و تنظیمات مربوط به پایگاه داده و سرور در [دایرکتوری backend](https://github.com/PeakPy/GoldenHome-Marketplace/tree/master/backend) قرار دارد.

➡️ [رفتن به backend](https://github.com/PeakPy/GoldenHome-Marketplace/tree/master/backend)

---

<p align="right"><a href="#readme-top">⬆️ بازگشت به بالا</a></p>

---
## 🙌 منابع و قدردانی (Credits & Acknowledgments)

### 📎 محتوا و رسانه (Content & Media)

* داده‌های تستی و محصولاتی که برای پر کردن دیتابیس استفاده شدند، نمونه‌های تصادفی جمع‌آوری‌شده در طول توسعه بودند.
* لینک‌ منابع هر محصول در فیلدهای `source` ثبت شده‌اند تا ردیابی شفاف باشد.

---

### 🙏 قدردانی‌ها (Acknowledgments)

#### ⚙️ تنظیمات ESLint و TypeScript

* [ESLint + TypeScript + Prettier](https://dev.to/benweiser/how-to-set-up-eslint-typescript-prettier-with-create-react-app-3675)
* [TypeScript + ESLint + Prettier با راهنمای Airbnb در VSCode](https://medium.com/react-courses/react-create-react-app-v3-4-1-a55f3e7a8d6d)
* [راهنمای سبک کدنویسی Airbnb — نکات کلیدی](https://medium.com/docon/airbnb-javascript-style-guide-key-takeaways-ffd0370c053)
* [تنظیم ESLint و Prettier در اپلیکیشن React + TypeScript](https://rajduraisamy.medium.com/config-eslint-prettier-in-typescript-react-app-c92ebf14a896)

#### ⚛️ رفرنس‌های ReactJS و TypeScript

* [نوشتن کامپوننت‌های ReactJS با TypeScript (راهنمای کامل برای مبتدیان)](https://medium.com/react-courses/instant-write-reactjs-typescript-components-complete-beginners-guide-with-a-cheatsheet-e32a76022a44)

#### 🔗 DRF + React/NextJS

* [ساخت فروشگاه آنلاین با Next.js و Django Rest Framework](https://www.youtube.com/watch?v=AuRmc9OTC1s)

---

<p align="right"><a href="#readme-top">⬆️ بازگشت به بالا</a></p>

---
## 📜 لایسنس (License)

این پروژه تحت لایسنس [MIT License](/LICENSE) منتشر شده است.
تمامی حقوق متعلق به **PeakPy (Ehsan Akbari)** می‌باشد.

---

<p align="right"><a href="#readme-top">⬆️ بازگشت به بالا</a></p>
