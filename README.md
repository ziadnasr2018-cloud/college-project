# College Project — MASKAN (Feel At Home)

A desktop student-housing and rental platform built with **Python + Tkinter only**, with SQLite for storage. Same product as the MASKAN web app, rebuilt as a native desktop application.

Three roles are fully implemented: **Tenant**, **Host**, and **Admin**.

## Requirements

- Python 3.9 or newer (Tkinter ships with the standard Python installer)
- Pillow, optional but recommended for rounded cards and photos:

```bash
pip install -r requirements.txt
```

On Linux, Tkinter may need a system package: `sudo apt install python3-tk`.
Without Pillow the app still runs; images fall back to plain rectangles.

## Run

```bash
python gui.py
```

The database file `maskan.db` is created and seeded with demo data on the first run.

## Demo accounts

| Role | Email | Password |
| --- | --- | --- |
| Tenant (student) | `tenant@maskan.demo` | `Maskan2026!` |
| Host | `host@maskan.demo` | `Maskan2026!` |
| Admin | `admin@maskan.demo` | `Maskan2026!` |

Other seeded tenants: `salma.worker@maskan.demo` and `lukas.guest@maskan.demo` (same password).

## Features

**Tenant**
- Onboarding that captures city, budget, room type, facilities, and commute preferences
- Match Score computed from real preferences, with a per-factor breakdown (budget, location, type, facilities)
- Natural-language search in Arabic or English ("furnished room in Benha under 4000 EGP")
- Search filters, property details, favorites, side-by-side comparison
- Rental requests with status tracking, and a contact-the-host form

**Host**
- Dashboard with listing and request counts
- Create and edit listings with photo upload and a primary image
- Listing improvement checklist and auto-drafted description from the listing fields
- Accept or reject requests; accepting marks the property as occupied

**Admin**
- Platform statistics and per-city bar chart
- User management (activate / deactivate, roles)
- Property verification (verify / reject with reason) and publish / unpublish
- Request overview

**Interface**
- Full English LTR and Arabic RTL support, with Arabic letter shaping on Linux
- Light and dark themes, toggled from the top bar
- 17 screens across the three roles

## Project structure

```
gui.py         Tkinter interface: app shell, screens, cards, dialogs, theming, i18n
logic.py       Business logic: validation, match engine, assistant, service facade
database.py    SQLite schema, seeding, and CRUD
assets/images  Listing photos used by the demo data
```

Layering is one-way: `gui.py` → `logic.py` → `database.py`.

## Notes

- All listings and users in the demo data are **fictional samples** for coursework, not real properties.
- The assistant is rule-based and runs fully offline. No API keys, no network calls.
- Money is shown in EGP. No payment processing is implemented.
