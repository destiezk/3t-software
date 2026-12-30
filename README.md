# 3t-software (3t3rn Backend)

![PHP](https://img.shields.io/badge/PHP-mysqli-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql&logoColor=white)
![Frontend](https://img.shields.io/badge/UI-Bootstrap%20%2B%20Particles.js-7952B3?logo=bootstrap&logoColor=white)
![Status](https://img.shields.io/badge/Status-Archived%20Legacy-64748B)

> [!NOTE]
> **Archived Legacy Project:** Full PHP & MySQL backend originally built for the **3t3rn** external software provider, serving ~400 daily active users at its peak. Kept here as a historical portfolio archive.

---

## Architecture

```text
┌──────────────────────────┐     ┌─────────────────────────────────┐
│     Users & Admins       │ ──► │         PHP Web Portal          │ ──┐
│       (Web Panel)        │     │ login · register · home · admin │   │
└──────────────────────────┘     └─────────────────────────────────┘   ▼
                                                                ┌──────────────┐
┌──────────────────────────┐     ┌─────────────────────────────────┐  │    MySQL     │
│      Desktop Loader      │ ──► │           Loader API            │─►│   Database   │
│      (3t3rn Client)      │     │        (softloader/*.php)       │  │   (3t3rn)    │
└──────────────────────────┘     └─────────────────────────────────┘  └──────────────┘
```

---

## Features

- **Invite-Only Registration & Account Portal:** Users register with generated invitation codes (`register.php`), sign in (`login.php`), view their status (`home.php`), and change passwords (`changepassword.php`, `newpw.php`).
- **Admin Control Panel (`admincp.php`):** Admin-gated management interface supporting user lookup (`search_for_user.php`), invite/loader key generation (`key_generator.php`), key assignment (`setkey.php`), and HWID management (`sethwid.php`).
- **Loader Licensing & HWID API (`softloader/`):** Lightweight PHP endpoints used by the desktop loader to verify license keys, activate subscriptions (`1 day`, `1 month`, `3 months`), check expiration dates, and bind/query hardware IDs (HWID).

---

## Loader API Endpoints (`softloader/`)

| Endpoint | Purpose |
|---|---|
| [`softloader/key_query.php`](softloader/key_query.php) | Validates whether a loader key exists in `loader_keys` (`1` / `0`) |
| [`softloader/key_query2.php`](softloader/key_query2.php) | Secondary invite/license key lookup |
| [`softloader/expirytimecheck.php`](softloader/expirytimecheck.php) | Activates a key (`sub_type`: 1 month / 3 months / 1 day), sets `activated_at` & `expires_at`, and marks the key used |
| [`softloader/subscription_expires.php`](softloader/subscription_expires.php) | Checks remaining subscription validity |
| [`softloader/name_by_hwid.php`](softloader/name_by_hwid.php) | Resolves a username from a registered HWID |
| [`softloader/set_hwid_by_username.php`](softloader/set_hwid_by_username.php) | Binds an HWID to a user account if not already set |

---

## Project Structure

| Path | Description |
|---|---|
| [`config.php`](config.php) | Session bootstrap, `mysqli` database connection (`3t3rn`), and error handler |
| [`index.php`](index.php), [`login.php`](login.php), [`register.php`](register.php), [`home.php`](home.php) | Public landing page, authentication, and user dashboard |
| [`admincp.php`](admincp.php), [`search_for_user.php`](search_for_user.php), [`key_generator.php`](key_generator.php), [`sethwid.php`](sethwid.php), [`setkey.php`](setkey.php) | Admin panel and account/license management tools |
| [`softloader/`](softloader/) | Client loader HTTP endpoints (license validation, expiration, HWID binding) |
| [`assets/`](assets/), [`css/`](css/) | Bootstrap, jQuery, Particles.js, and panel stylesheets |

---

## Setup Notes

1. Import/create the `3t3rn` MySQL schema (`users`, `loader_keys`, `keys2`, `expiration` tables).
2. Configure your database credentials in [`config.php`](config.php).
3. Serve the project root with PHP + `mysqli`.

> [!CAUTION]
> **Security Notice:** This is archived legacy code from an early backend build (`display_errors` enabled, `GET`-based loader endpoints, and older auth patterns). It is **not** intended for live production deployment without a full security rewrite.

---

## Credits

- **Backend Development:** [destiezk](https://github.com/destiezk)
- **Client Software Development:** odyssey
