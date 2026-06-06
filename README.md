# 🔥 HabitFlow - Habit Tracker ASP.NET Core MVC

## 📋 متطلبات التشغيل
- Visual Studio 2022
- .NET 8 SDK
- SQL Server / LocalDB

---

## 🚀 خطوات التشغيل

### 1. افتح المشروع
```
File → Open → Folder → اختار مجلد HabitTracker
```

### 2. Connection String
في `appsettings.json` — الـ connection string جاهز للـ LocalDB:
```json
"DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=HabitTrackerDb;Trusted_Connection=True"
```

### 3. Migration (عمل قاعدة البيانات)
في **Package Manager Console**:
```
Add-Migration InitialCreate
Update-Database
```

### 4. شغّل المشروع
`Ctrl + F5` أو زرار Run

---

## 👤 بيانات الأدمن (Seeded تلقائيًا)
| Field | Value |
|-------|-------|
| Email | admin@habittracker.com |
| Password | Admin@123456 |

---

## 🏗️ هيكل المشروع
```
HabitTracker/
├── Controllers/
│   ├── HomeController.cs
│   ├── AccountController.cs      ← Register / Login / Logout
│   ├── DashboardController.cs    ← الصفحة الرئيسية بعد Login
│   ├── HabitsController.cs       ← CRUD كامل
│   ├── DailyCheckController.cs   ← تسجيل اليوم
│   └── AdminController.cs        ← Admin only
├── Models/
│   ├── ApplicationUser.cs        ← extends IdentityUser
│   ├── Habit.cs                  ← الموديل الرئيسي
│   ├── DailyCheck.cs
│   └── ViewModels/ViewModels.cs
├── Data/
│   ├── ApplicationDbContext.cs   ← DbContext + Relationships
│   └── DbInitializer.cs          ← Seed Admin + Roles
├── Services/
│   ├── IHabitService.cs
│   └── HabitService.cs
├── Views/
│   ├── Home/Index.cshtml         ← Landing Page
│   ├── Account/                  ← Register, Login
│   ├── Dashboard/Index.cshtml    ← Stats + Cards
│   ├── Habits/                   ← Index, Create, Edit, Delete, Details
│   ├── DailyCheck/Index.cshtml   ← Check/Uncheck
│   ├── Admin/                    ← Index, Users, Habits
│   └── Shared/_Layout.cshtml     ← Sidebar Layout
└── wwwroot/css/site.css
```

---

## 🗄️ العلاقات في قاعدة البيانات
```
AspNetUsers  ──(1:N)──►  Habits  ──(1:N)──►  DailyChecks
AspNetUsers  ──(M:N)──►  AspNetRoles  (عبر AspNetUserRoles)
```

---

## ✅ المتطلبات المنجزة

| المتطلب | الحالة |
|---------|--------|
| ASP.NET Core Identity | ✅ |
| Register / Login / Logout | ✅ |
| كل User يشوف عاداته بس | ✅ (Authorization) |
| Dashboard مع إحصائيات | ✅ |
| CRUD كامل على Habits | ✅ |
| Daily Check Page | ✅ |
| Admin Panel | ✅ |
| ERD + Relationships | ✅ |
| Models + Annotations | ✅ |
| DbContext + Services | ✅ |
| [Authorize] على كل الصفحات | ✅ |
| [Authorize(Roles = "Admin")] | ✅ |
