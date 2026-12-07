# HireSwipe — Swipe-Based Job Matching & Recruitment Platform (Phase 1)

**Tagline:** *Efficient recruitment processes*

HireSwipe is a full-stack PHP 8.x & MySQL recruitment web application built with a clean custom MVC architecture, PDO prepared statements, Bootstrap 5, Leaflet.js, Cropper.js, and SweetAlert2.

---

## 1. Technology Stack
- **Backend:** Core PHP 8.x (OOP, MVC, PDO, Sessions, CSRF & Role Middleware)
- **Database:** MySQL / MariaDB (InnoDB, `utf8mb4_unicode_ci`, 23 tables, Foreign Keys, Transactions, Soft Deletes)
- **Frontend:** HTML5, CSS3, Bootstrap 5.3, Bootstrap Icons, jQuery, Fetch API, SweetAlert2, Cropper.js, Leaflet.js + OpenStreetMap

---

## 2. Project Folder Structure
```text
HireSwipe/
├── app/
│   ├── Controllers/      # Auth, Onboarding, Employer, JobSeeker, Job, Interaction, Invitation, Interview, Notification, Profile, Subscription, File
│   ├── Core/             # Database, Router, Controller, Model
│   ├── Helpers/          # auth.php, common.php, response.php, upload.php, validation.php
│   ├── Middleware/       # AuthMiddleware, RoleMiddleware, CsrfMiddleware, SubscriptionMiddleware
│   ├── Models/           # User, EmployerProfile, JobSeekerProfile, Job, Industry, EmploymentType, Interaction, Invitation, Interview, Notification, Subscription
│   ├── Services/         # AuthService, MatchingService, UploadService, MeetingService, NotificationService, SubscriptionService, ValidationService
│   └── Views/            # auth, onboarding, employer, seeker, profile, notifications, subscriptions, interviews, layouts, components, errors
├── config/               # app.php, database.php, google.php, meeting.php
├── database/             # 01_schema.sql, 02_master_data.sql, 03_demo_data.sql, HireSwipe_Database.sql, seed_demo.php
├── public/               # index.php, .htaccess, assets/ (css, js, images, icons)
├── routes/               # web.php, api.php
├── storage/              # uploads/ (profiles, logos, cvs, tickets, temp), logs/
├── tests/                # ValidationAndMatchingTest.php, ACCEPTANCE_CHECKLIST.md
├── .env.example
├── composer.json
└── README.md
```

---

## 3. Database Architecture (23 Tables)

### Entity-Relationship Diagram
```mermaid
erDiagram
    users ||--o| employer_profiles : has
    users ||--o| job_seeker_profiles : has
    users ||--o{ user_remember_tokens : has
    users ||--o{ phone_verifications : has
    users ||--o{ user_subscriptions : subscribes
    subscription_plans ||--o{ user_subscriptions : defines
    users ||--o{ notification_settings : configures
    users ||--o{ notifications : receives
    notification_types ||--o{ notification_settings : categorizes
    notification_types ||--o{ notifications : categorizes

    industries ||--o{ employer_profiles : classifies
    employment_types ||--o{ employer_profiles : scopes
    employment_types ||--o{ job_seeker_profiles : prefers
    workplace_types ||--o{ job_seeker_profiles : prefers

    job_seeker_profiles ||--o{ job_seeker_tickets : holds
    job_seeker_profiles ||--o{ job_seeker_industries : selects
    industries ||--o{ job_seeker_industries : tagged
    job_seeker_profiles ||--o{ job_seeker_preferences : selects
    company_preferences ||--o{ job_seeker_preferences : tagged

    employer_profiles ||--o{ jobs : posts
    employment_types ||--o{ jobs : uses
    job_types ||--o{ jobs : uses
    workplace_types ||--o{ jobs : uses

    employer_profiles ||--o{ employer_candidate_rejections : rejects
    job_seeker_profiles ||--o{ employer_candidate_rejections : rejected_by

    jobs ||--o{ job_interactions : tracks
    job_seeker_profiles ||--o{ job_interactions : participates
    job_interactions ||--o| invitations : triggers
    job_interactions ||--o| interviews : creates
```

---

## 4. Local Installation & Setup (XAMPP on Windows)

1. **Install XAMPP** with PHP 8.1+ and MySQL/MariaDB.
2. **Place project** at `C:\xampp\htdocs\HireSwipe`.
3. **Configure Environment:**
   ```powershell
   copy .env.example .env
   ```
   Edit `.env` and set `DB_USERNAME=root` and `DB_PASSWORD=` (or your MySQL credentials).
4. **Create & Import Database:**
   - Start **Apache** and **MySQL** in the XAMPP Control Panel.
   - Open `http://localhost/phpmyadmin` and import `database/HireSwipe_Database.sql` (includes schema, master data, and optional demo data).
   - Generate local bcrypt password hashes for demo accounts:
     ```powershell
     C:\xampp\php\php.exe database\seed_demo.php
     ```
5. **Configure Apache Document Root (Recommended Virtual Host):**
   In `C:\xampp\apache\conf\extra\httpd-vhosts.conf`:
   ```apache
   <VirtualHost *:80>
       ServerName hireswipe.local
       DocumentRoot "C:/xampp/htdocs/HireSwipe/public"
       <Directory "C:/xampp/htdocs/HireSwipe/public">
           AllowOverride All
           Require all granted
       </Directory>
   </VirtualHost>
   ```
   Add `127.0.0.1 hireswipe.local` to `C:\Windows\System32\drivers\etc\hosts`, restart Apache, and open `http://hireswipe.local`.
   - **Alternative URL:** `http://localhost/HireSwipe/public/` (protected by root `.htaccess`).
6. **Optional Composer Dependencies (for PHPUnit tests):**
   ```powershell
   composer install
   ```

---

## 5. Sample Demo Credentials (Local Testing Only)
All demo accounts use password **`Demo@12345`** (after running `php database/seed_demo.php`):

| Role | Email | Notes |
|---|---|---|
| **Employer** | `employer@example.test` | Apex Logistics Group (active trial) |
| **Employer** | `techcorp@example.test` | Nimbus Cloud Solutions (active trial) |
| **Job Seeker** | `alex@example.test` | Logistics candidate (active trial) |
| **Job Seeker** | `jordan@example.test` | PHP Developer candidate (active trial) |
| **Job Seeker (Expired Trial)** | `taylor@example.test` | Trial expired 6 days ago |
| **Dual-Role (Both)** | `dualrole@example.test` | Has both Employer & Job Seeker profiles |

---

## 6. Configuration Guides

### Google OAuth
Set `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, and `GOOGLE_REDIRECT_URI` (e.g. `http://hireswipe.local/auth/google/callback`) in `.env`. If omitted, the Google Sign-In button is gracefully disabled.

### Test OTP Mode
`OTP_TEST_MODE=true` displays the generated 6-digit OTP in the UI for Phase 1 testing. Set `OTP_TEST_MODE=false` when integrating an SMS gateway in Phase 2.

### External Video Meetings
`MEETING_BASE_URL=https://meet.jit.si` generates unique rooms (`hireswipe-<32-hex>`). Note: External provider room availability/moderation depends on the configured Jitsi instance.

---

## 7. Client Requirements Pending Confirmation (Working Assumptions)
- **Currency & Period:** Configurable via `SALARY_CURRENCY` (`$`) and `SALARY_PERIOD` (`per year`).
- **Subscription Prices:** Paid plan prices remain `NULL` ("Price to be confirmed") and no real payment is collected.
- **Trial Enforcement:** Controlled by `TRIAL_ENFORCEMENT` (`false` by default in `.env.example`, or `true` to block core actions on expired trials while keeping Profile, Subscriptions, and Logout accessible).
- **Rejections:** Rejected jobs and candidates do not return to Home feeds.
- **Invitations:** Every invitation and employer interest action belongs to a specific active job.
- **Interviews:** Created automatically on mutual interest OR accepted invitation; `scheduled_at` remains nullable in Phase 1.

---

## 8. Troubleshooting
- **404 on routes:** Ensure Apache `mod_rewrite` is enabled and `AllowOverride All` is set in `httpd.conf` / `httpd-vhosts.conf`.
- **Database connection failed:** Verify MySQL is running in XAMPP and `.env` credentials match.
- **Uploads failing:** Ensure `storage/uploads/` subdirectories (`profiles`, `logos`, `cvs`, `tickets`, `temp`) and `storage/logs/` are writable by Apache.
