# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- **Run Application**: `python myPersonalProject/app.py` (Starts Flask server on `http://127.0.0.1:6060` with SocketIO)
- **Run Desktop Wrapper**: `python myPersonalProject/desktop_app.py` (Starts pywebview desktop window pointing to localhost app)
- **Install Dependencies**: `pip install -r myPersonalProject/requirements.txt`

## Project Overview & Concept

- **Product**: Web-based B2B SaaS for local service businesses with walk-ins (initially barbershops and hair salons with 1-2 chairs).
- **Core Value Proposition**: Unified real-time timeline combining fixed appointments and spontaneous walk-ins. Customers scan a QR code at the entrance, join the queue, and view live position and realistic estimated wait times on mobile.
- **Dynamic Queue & Overrun Management**: If a service overruns, the system automatically shifts subsequent slots. USP: Honest, dynamic wait-time calculation for walk-ins.
- **Tech Stack**: Flask, Flask-SocketIO, SQLAlchemy, FullCalendar, Vanilla JS, Jinja templates. SQLite locally (Render deployment with Postgres planned).
- **Key Files**:
  - `myPersonalProject/app.py` (~3700 lines, all routes & backend logic)
  - `myPersonalProject/database_manager.py` (Models: `Provider`, `ProviderCredentials`, `ProviderService`, `ProviderSettings`, `Appointment`, `QueueEntry`, `ProviderStaff`, `ProviderSubscription`)
  - `myPersonalProject/templates/` (`dashboard.html`, `settings.html`, `customer_queue_join.html`, `customer_queue_status.html`, etc.)
- **Central Functions**: `build_timeline`, `find_free_slot`, `load_appointments_for_timeline(provider_id, staff_id)`, `load_queue_for_timeline`, `has_conflict`, `parse_staff_id`, `emit_to_user`, `save_staff`, `reminder_worker`.

## Current Project Status

- **Phase**: Feature freeze / stabilization for 2-3 free pilot shops (pricing model: ~€10/month planned afterwards).
- **Staff Management**: Implemented. `staff_id` is stored on creation. `save_staff` update in progress for ID-based updates. Staff login does not exist yet.
- **Registration/Reset Data**: Currently stored in RAM dictionaries (`registration_data`, `password_reset_data`).

## Known Issues & Priority Fixes

1. **QR Join Bug**: `customer_join_queue` and status data routes call loaders without `staff_id` (`TypeError`, missing default `staff_id=None`). Entries get committed with `start=None`, crashing routes like `next_appointment`. QR entries currently lack staff assignment. Planned fix: Dropdown with "Any" (or hidden/automatic if single staff without drop-down), validated against `provider_id`, using `pick_least_busy_staff(session_db, provider_id)` (choosing least busy minutes, random tie-breaker).
2. **Stored XSS**: Customer names are rendered via `innerHTML` in the dashboard. Must switch to `textContent` and enforce server-side length limits.
3. **Socket.IO Security**: `join_room` accepts any room from any client, `emit_to_user` broadcasts to all if `room_id` is missing. CORS is wildcard (`*`).
4. **Deployment Readiness**: SQLite hardcoded (Render ephemeral filesystem needs `DATABASE_URL` / Postgres); timezone unset (Render runs in UTC); `socketio.run(debug=True)` without `__main__` guard; incomplete `requirements.txt` (missing `dnspython`, `pillow`, `simple-websocket`, `psycopg2-binary`); background reminder thread starts on import.
5. **Security & Data Privacy**: `.env` was leaked (rotate secrets); `delete_account` lacks password verification and cascade deletion (orphan data, GDPR non-compliant); no rate-limiting on QR join and login.
6. **Timeline & Multi-Staff**: `build_timeline` treats all staff as a single chair, causing discrepancies in "All Staff" view. Also, `GET /timeline` writes to DB. Fix: Group by `staff_id`, use group-aware logic in customer routes.
7. **Calendar Bug**: Calendar occasionally renders empty (suspected `start=None` entries or SQLite locks).
8. **Minor Bugs**: `/dashboard` redirects to `/login` (non-existent, should be `/provider-login-page`); `/timeline` lacks `@login_required`; templates `appointment_invalid.html` and `upgrade.html` missing.

## Important Architectural Decisions

- **Staff Context**: For `move`, `resize`, and `edit`, `staff_id` comes from the database row, not the URL. On creation, it comes from `request.form`. List route parameters remain as filters processed via `parse_staff_id`.
- **Future Roadmap**: Active flag per staff member, staff login with scoped permissions (staff see only their dashboard, update status, and add walk-ins for themselves; appointments managed by owner).
