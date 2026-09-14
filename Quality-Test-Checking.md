# ProjectWebAbsensi — Manual QA / Debug Test Plan

Repository: [Mackovlak/ProjectWebAbsensi](https://github.com/Mackovlak/ProjectWebAbsensi). Branch inspected: **master**, pinned to [6f7c40739c83](https://github.com/Mackovlak/ProjectWebAbsensi/commit/6f7c40739c83fcdc23e9370fc9edb8a823605286), 11 September 2026. **290 manual test cases** across 17 modules.

This is a source-informed execution plan, not a report of tests already passed. Repository tree and PHP/SQL/documentation sources were inspected through GitHub. No live application, real database, payroll approval or notification was executed. Expected results marked as policy/security requirements can reveal current defects; they do not assert the code already enforces them. Static code comments/README can be stale; executable behavior takes precedence for implementation characterization, and company-approved requirements take precedence for acceptance.

## How to use

1. Use an isolated QA deployment and disposable/anonymized database. Back up database plus uploaded files before migrations/deletions. Point notifications at a mock or explicitly authorized test recipients.
2. Record deployed commit, PHP/MySQL versions, migration status, business timezone, browser/device and tester/date. Confirm the deployment matches the pinned commit before comparing results.
3. Run P0 end-to-end smoke first, then modules in order: ENV → AUTH → MASTER → PROFILE/FACE → ATT/LATE → LEAVE/DINAS/OT/CAL → PAY → EXPORT/REPORT → SEC/WA → E2E regression.
4. For each case record **Not Run / Pass / Fail / Blocked / N/A**, actual result, screenshot or request/DB evidence, bug link, tester and retest date. Each variant within a row must be checked; split into subcases such as FACE-017a if results differ.
5. **Pass** only when all stated variants match expected outcome. **Blocked** for missing environment, permission or undecided business policy. Use **N/A** only with a reason; a missing promised feature is a gap, not automatically N/A.
6. P0 = access, money, data integrity or core workflow release risk. P1 = important feature/edge behavior. P2 = usability/polish. Priority is not the final severity of an observed bug.
7. Browser DevTools request replay and DB failure/concurrency fixtures need technical assistance. If you cannot perform these, mark Blocked and assign them; do not mark them Pass from the UI alone.

Execution row template:

| Case ID | Status | Actual result | Evidence / bug URL | Tester / date | Retest |
|---|---|---|---|---|---|
| ENV-001 | Not Run | | | | |

Bug template: **[Module] short symptom**; commit/environment; case ID; role/fixture; exact steps; expected; actual; frequency; screenshot/network response; sanitized before/after DB values; severity; retest result. Avoid putting passwords, biometric templates, tokens or real payroll data in issues.

## Fixtures to prepare

| Fixture | Required setup |
|---|---|
| Accounts | Two admins (one linked), one owner, SPV-A and SPV-B, three staff in QA-A, two in QA-B, inactive user, inactive employee, unlinked employee, branchless legacy SPV. Keep separate browser profiles. |
| Master data | QA-A and QA-B with different geofences; QA-A shift 08:00–17:00 plus a second shift; one position eligible for weekly overtime and one ineligible. |
| Attendance | Normal, late, pre-migration NULL raw minutes, missing-in, missing-out yesterday, current open day, short 329-minute day, 330-minute day, Dinas, manual, converted, holiday and weekly-overtime records. |
| Leave | Default 12-day quota plus low/zero quota employee; Pending/Disetujui/Ditolak/Dibatalkan; overlapping and adjacent requests; global and branch holidays. |
| Files | Valid JPEG/PNG/PDF, two visually different capture JPEGs, boundary/oversize images, corrupt/disguised harmless files, transparent signature/stamp. |
| Time tests | Simulated dates/time only on isolated instance; never change production clock. Reverify face after context/date changes. |
| Payroll | Known rates and attendance; editable slip, >5-day-old slip, all approval stages, missing signature/stamp users. |
| Notification | Mock Fonnte requests by default; this plan does not authorize sending messages to actual employees. |

## Implementation facts and acceptance decisions

| Topic | What this commit implements / what needs agreement |
|---|---|
| Roles | admin, owner, supervisor, staff. HRD is not a separate coded role; record which role represents HRD in your deployment. |
| Leave/overtime approval | Pending → Disetujui or Ditolak by an authorized reviewer; no enforced SPV-then-HRD state sequence. If two layers are required, log a feature gap. |
| Face verification | Server descriptor match ≥63% before rounding; challenge and receipt expire after 120s; bound to session/context/photo. This is a similarity score, not probability of identity. Browser-derived descriptors/liveness remain a spoofing boundary. |
| Photo persistence | Migration 007 enables absensi_capture. Capture JPEG limit 512 KiB; width and height each ≤1280px. Current reviewer policy permits admin and scoped SPV, not owner/staff. |
| Lateness | Default grace 10min, next 10min Rp15,000, then each started 5min Rp10,000, cap 180min. Raw minutes retained; new slip calculations use current rates. |
| Half-day conversion | Up to 3 per employee per attendance month; only Hadir without masuk; audit flag; no annual-leave quota consumption. Check concurrent submissions explicitly. |
| Leave quota | Default 12; Cuti/Izin and Sakit without evidence consume quota; Sakit with evidence and special leave do not. These are code rules to obtain business sign-off for, not legal guidance. |
| Overtime | Weekday approved-hour helper uses actual late-out rounded to nearest 0.5h; suggestion is manually added to slip. Weekly overtime uses actual duration and position eligibility. Older fallback calculation paths need regression checks. |
| Salary approval | Intended admin → owner → employee; test direct handlers for ordering/ownership, not only available buttons. Slip edit window is 5 days from creation. |
| Talenta-style export | Fifteen columns; two currently fixed 0:00 placeholders. No Talenta API integration/import compatibility was verified. Raw exported overtime-after is not necessarily approved paid overtime. |
| Policy decisions | Obtain agreement on two-layer approvals; owner photo access; missing-in pay before conversion; approved early-out pay; cancellation after overtime work; historical shift/rate changes; overnight shifts; holiday overtime; approval invalidation after editing pay. |

## Worked payroll oracle

Use explicit form quantities to isolate arithmetic from attendance aggregation. Then separately run attendance-derived quantity tests.

| Component | Calculation | Expected Rp |
|---|---|---:|
| Gaji pokok | Fixed | 5,000,000 |
| Tunjangan CS | Fixed | 200,000 |
| Transport | 10 × 20,000 | 200,000 |
| Overtime | 2 × 25,000 | 50,000 |
| Configured weekly-day incentive | 1.5 × 50,000 | 75,000 |
| Extra income | Fixed | 150,000 |
| Total penghasilan | Sum above | 5,675,000 |
| Late deduction | Days 11min +21min +26min | 75,000 |
| Extra deduction | Fixed | 100,000 |
| Total potongan | 75,000 +100,000 | 175,000 |
| Digenapkan | Adjustment | 500 |
| Gaji bersih | 5,675,000 −175,000 +500 | **5,500,500** |

## Exact attendance Excel mapping

| Position | Header |
|---:|---|
| 1 | Employee ID |
| 2 | Full Name |
| 3 | Date |
| 4 | Check In |
| 5 | Check Out |
| 6 | Late In |
| 7 | Early Out |
| 8 | Schedule Working Hour |
| 9 | Actual Working Hour |
| 10 | Real Working Hour |
| 11 | Overtime Duration Before |
| 12 | Overtime Duration After |
| 13 | Hourly Time Off Taken |
| 14 | Status Masuk |
| 15 | Keterangan |

## Test cases

### ENV — Installation and database migration

Roles: Admin / deployment tester.

Source anchors: [migrate.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/migrate.php), [migration_helpers.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/migration_helpers.php), `migrations/001–010`, [MIGRATIONS.md](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/MIGRATIONS.md), [docker-compose.yml](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/docker-compose.yml), [config.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/config.php).

| ID | Priority | Scenario | Steps / data | Expected result |
|---|---|---|---|---|
| ENV-001 | P0 | Fresh installation | Use a disposable empty QA database; follow deployment setup, then migration status and apply pending migrations. | Application starts; schema migrations 001–010 are accounted for; first-admin setup is reachable. |
| ENV-002 | P0 | Upgrade existing database | Restore an anonymized pre-upgrade database; capture row counts; apply pending migrations. | Existing employees, attendance, payroll and accounts are preserved; new features can read their columns. |
| ENV-003 | P1 | Migration preview | Open migrate.php or run php migrate.php status. | Pending/applied list is accurate; no feature migration is applied merely by previewing; tracking-table bootstrap may occur. |
| ENV-004 | P0 | Migration replay | Run migration apply a second time. | Already-applied migrations are skipped; no duplicate data or destructive repeat changes. |
| ENV-005 | P0 | Migration failure | On a disposable copy, revoke a required DDL permission; apply; restore permission and retry. | Failure is visible; failed migration is not falsely recorded as complete; document partial DDL and recovery. |
| ENV-006 | P0 | Migration authorization | Open web migration runner as guest, staff, supervisor and owner; POST without CSRF as admin. | Only authorized admin can apply changes; invalid requests do not mutate schema. |
| ENV-007 | P0 | Unique employee-account migration | Upgrade fixtures with duplicate user-to-employee links and inactive accounts. | Duplicates are reported/handled explicitly; no silent reassignment or accidental access restoration. |
| ENV-008 | P1 | Holiday uniqueness migration | Upgrade global and branch-specific holidays with duplicate dates. | Intended global/branch uniqueness is enforced; different scopes can coexist. |
| ENV-009 | P0 | Capture schema upgrade | Apply 007 then capture masuk/pulang. | absensi_capture stores separate images linked to correct attendance; old records remain readable. |
| ENV-010 | P0 | Recent schema upgrades | Apply 008, 009 and 010; use lateness, conversion and overtime pages. | Raw lateness, half-day audit fields and pengajuan_lembur work without unknown-column errors. |
| ENV-011 | P1 | Missing capture migration | Use a compatible pre-007 fixture with other prerequisites satisfied; verify face and attend. | Face verification/photo binding still work; persistence/review absence is explicit; no fake saved photo. |
| ENV-012 | P0 | Backup and restore | Back up database and uploaded files; restore to a second isolated instance. | Accounts, photos, evidence, signatures, captures, attendance and slips reconcile with source. |
| ENV-013 | P1 | Container restart | Create QA record and upload; restart/recreate application containers with intended volumes. | Database and uploads persist; credentials and permissions still work. |
| ENV-014 | P1 | Environment misconfiguration | Test invalid DB credentials, missing registration key and unwritable upload folder separately. | Action fails clearly without false success, secret disclosure or partial business record. |
| ENV-015 | P1 | Timezone and HTTPS | Compare PHP/MySQL/browser date near local midnight; open through actual HTTPS proxy. | Business date/time is consistent; camera/GPS and session cookies work behind proxy. |
| ENV-016 | P1 | Utility exposure | As guest try check_db.php, seed utilities, schema/config URLs and directory browsing. | No unauthorized data dump, seeding or configuration disclosure; treat any exposure as defect. |
| ENV-017 | P1 | Seed/backfill utilities | In disposable DB inspect preview/options, then run documented seed/backfill and repeat. | Generated range is correct; existing real-fixture rows are not silently overwritten; repeated effects documented. |

### AUTH — Login, account creation and account lifecycle

Roles: Guest / Admin / Owner / Staff / Supervisor.

Source anchors: [login.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/login.php), [buat_akun.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/buat_akun.php), [buat_akun_owner.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/buat_akun_owner.php), [daftar_admin.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/daftar_admin.php), [daftar_supervisor.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/daftar_supervisor.php), [proses_buat_akun_mandiri.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_buat_akun_mandiri.php), [master_process.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/master_process.php), [security_functions.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/security_functions.php).

| ID | Priority | Scenario | Steps / data | Expected result |
|---|---|---|---|---|
| AUTH-001 | P0 | First administrator | With no admin, create valid first account, log out and log in. | Admin created with hashed password and correct dashboard; bootstrap closes after an admin exists. |
| AUTH-002 | P0 | Bootstrap concurrency | Submit first-admin registration simultaneously in two browser sessions. | No unintended extra bootstrap administrator; record any race. |
| AUTH-003 | P1 | Registration field boundaries | For every registration route try empty fields, username 3/4 chars, password 7/8 chars and mismatched confirmation. | Invalid values rejected server-side; valid minimum accepted per route; differences documented. |
| AUTH-004 | P0 | Owner registration code | Use current valid owner code, wrong code and empty code with unique usernames. | Only valid authorized code permits owner creation. |
| AUTH-005 | P0 | Admin registration code | Register an active unlinked employee with valid admin code; repeat wrong/expired code. | Only valid code works; identity comes from selected employee. |
| AUTH-006 | P0 | Supervisor registration code | Register active unlinked employee with branch and valid supervisor code. | Supervisor links to correct employee/branch; submitted alternate identity cannot change scope. |
| AUTH-007 | P0 | Registration code isolation | Try owner code on admin/SPV endpoints and vice versa; test current 15-minute slot, previous slot and two-slots-old codes. | Only same-role current/previous 15-minute slot accepted; two-slots-old rejected. |
| AUTH-008 | P0 | Missing registration secret | Remove registration key in QA configuration and try generating/verifying codes. | Fails closed; no predictable fallback enabling registration. |
| AUTH-009 | P1 | Registration QR/link card | Generate, copy and download each role's registration card; scan on second device. | Link opens correct form; code displayed matches intended role and time window. |
| AUTH-010 | P0 | Duplicate username | Create same username twice through all creation paths, including simultaneous submit. | Only one matching identity; clear duplicate error. |
| AUTH-011 | P0 | Employee link uniqueness | Create staff then attempt admin/SPV/second staff for same employee. | Existing link is protected; no multiple accounts silently share employee identity. |
| AUTH-012 | P1 | Unavailable employee | Submit unknown, inactive, already linked or branchless employee for SPV. | Rejected without orphan account; branchless SPV blocked. |
| AUTH-013 | P0 | Staff creation by admin | Choose unlinked employee in settings; create with valid password; log in. | Correct staff role, employee ID and profile; password works. |
| AUTH-014 | P0 | Independent staff registration | Use self-registration flow for valid unlinked employee; repeat for linked/unknown employee. | Only eligible employee can create account; existing account is not overwritten. |
| AUTH-015 | P0 | Login all four roles | Login with valid credentials for admin, owner, supervisor and staff. | Correct dashboard and menu for each role. |
| AUTH-016 | P1 | Login by employee ID | Login linked account by username and then employee ID. | Both resolve intended account; no wrong-role identity. |
| AUTH-017 | P1 | Wrong login and lockout | Make five failed attempts, then retry before/after 15-minute window in same session. | Lockout and recovery match implementation; no successful login before allowed window. |
| AUTH-018 | P0 | Inactive user | Set users.is_active=0; try new login and existing logged-in tab. | Login refused and existing session invalidated on next protected request. |
| AUTH-019 | P0 | Inactive employee | Mark linked employee nonaktif; attempt login and public attendance QR. | Login and kiosk attendance rejected for inactive employee; no new attendance row. |
| AUTH-020 | P0 | Session isolation | Login two users in separate profiles; switch/logout and use browser Back. | No cross-user private data or reusable logged-out session. |
| AUTH-021 | P1 | Password change | Change own password with correct/incorrect old password and invalid new values. | Valid change succeeds; old password fails; invalid requests leave hash unchanged. |
| AUTH-022 | P0 | Admin account edit | Edit another user's role, active status and employee link; refresh their existing session. | Intended changes persist; permissions reflect new role/link without stale privilege. |
| AUTH-023 | P1 | Username immutability | Attempt username change through edit modal and crafted POST. | Current edit restriction is enforced server-side; original username retained. |
| AUTH-024 | P0 | Self-lockout protections | Try changing own role/link/active status and removing last active admin. | Protected actions rejected; at least one usable administrator remains. |
| AUTH-025 | P0 | Other-admin password restriction | As admin try resetting another admin password through edit POST. | Current restriction enforced; other admin password unchanged. |
| AUTH-026 | P1 | Optional password edit | Edit user leaving password blank; then edit with valid new password. | Blank retains old hash/login; supplied valid password replaces it. |
| AUTH-027 | P0 | Delete account | Delete disposable staff/owner; attempt login and access their old session. | Account access ends; employee/history retention follows defined policy without orphan failures. |
| AUTH-028 | P0 | Self-delete and last admin | Test own delete flows and last-admin delete in disposable DB. | Session ends for allowed deletion; last-admin protection enforced across all routes. |
| AUTH-029 | P1 | Search and pagination | Filter accounts, change page size, edit/delete last item on page. | Correct rows/counts; selected employee remains correct after filtering. |

### MASTER — Branches, positions, employees and shifts

Roles: Admin; Owner/Supervisor read-only scope checks.

Source anchors: [data_cabang.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/data_cabang.php), [data_jabatan.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/data_jabatan.php), [data_karyawan.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/data_karyawan.php), [jam_kerja.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/jam_kerja.php), [master_process.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/master_process.php), [owner_data_karyawan.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/owner_data_karyawan.php), [supervisor_data_karyawan.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/supervisor_data_karyawan.php).

| ID | Priority | Scenario | Steps / data | Expected result |
|---|---|---|---|---|
| MASTER-001 | P0 | Create branch | Add QA-A with coordinates/radius and QA-B elsewhere. | Both persist with correct values and appear in employee/shift selectors. |
| MASTER-002 | P1 | Edit branch | Change name, address, coordinates and radius; reopen. | Saved values match; geofence uses updated branch configuration. |
| MASTER-003 | P1 | Invalid branch geometry | Submit latitude outside ±90, longitude outside ±180, negative/zero radius and malformed numbers. | Unsafe geometry rejected or explicitly configured; no accidental universal bypass. |
| MASTER-004 | P0 | Delete referenced branch | Delete unused branch, then one linked to staff/shifts/attendance. | Unused deletion clean; referenced deletion blocked or controlled with clear impact. |
| MASTER-005 | P1 | Create/edit position | Set name, allowance and Saturday-overtime eligibility; edit each. | Values persist and payroll eligibility reflects selected position. |
| MASTER-006 | P1 | Position money input | Try zero, decimal, Rp15.000, negative, text and large allowance. | Parsing is consistent; invalid values do not silently become wrong pay. |
| MASTER-007 | P0 | Delete referenced position | Delete position linked to an employee. | No broken employee/payroll joins; restriction or reassignment is explicit. |
| MASTER-008 | P0 | Create employee | Fill required identity, branch, position, dates, contact, rates and quota. | Employee stored once with intended 11-digit ID; available in account/attendance/payroll selectors. |
| MASTER-009 | P1 | Employee validation | Try missing required fields, duplicate ID, bad dates, long names and Unicode/apostrophes. | Clear validation; no truncation, SQL error or corrupted identity. |
| MASTER-010 | P1 | Employee photo | Upload valid photo, replace and delete it. | Correct employee photo everywhere; no other employee file is affected. |
| MASTER-011 | P0 | Move employee branch | Move staff and a linked SPV to QA-B; reopen scoped lists/reviews. | Current branch scope follows intended mapping; no residual access to QA-A. |
| MASTER-012 | P1 | Change payroll rates/quota | Edit base pay, transport, overtime, incentive, legacy lateness and annual quota. | New form defaults match; already-saved slips do not change without explicit edit. |
| MASTER-013 | P0 | Resign/reactivate employee | Set nonaktif and resignation date, then reactivate fixture. | Login behavior and active filters match state; historical reports remain accessible to authorized users. |
| MASTER-014 | P0 | Delete employee with history | Attempt delete of employee with attendance, requests and slips. | No silent payroll/history loss; restriction or explicit controlled cascade verified. |
| MASTER-015 | P0 | Create branch shift | Add 08:00–17:00 shift to QA-A and distinct shift to QA-B. | Attendance uses employee's branch schedule. |
| MASTER-016 | P1 | Multiple shifts | Add second shift; clock around closest-start selection and equal-distance boundary. | Chosen shift matches documented nearest-start logic consistently across reports/payroll. |
| MASTER-017 | P1 | Edit/delete shift | Modify existing shift, then delete unused shift. | CRUD works; historical recalculation impact is identified and approved as policy. |
| MASTER-018 | P1 | No shift/overnight shift | Test branch without shift and 22:00–06:00 shift on disposable fixtures. | No fatal errors; unsupported overnight behavior flagged rather than assumed correct. |
| MASTER-019 | P1 | Master-table interactions | Search, sort, paginate, cancel edits, double-submit and use AJAX/classic responses. | Correct record affected once; error/success states reset cleanly. |

### PROFILE — Biodata, photos, signature and stamp

Roles: All linked roles; Owner for stamp.

Source anchors: [biodata_akun_form.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/biodata_akun_form.php), [proses_biodata.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_biodata.php), [proses_upload_ttd.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_upload_ttd.php), [staff_pengaturan.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/staff_pengaturan.php), [admin_pengaturan.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/admin_pengaturan.php), [owner_pengaturan.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/owner_pengaturan.php).

| ID | Priority | Scenario | Steps / data | Expected result |
|---|---|---|---|---|
| PROFILE-001 | P1 | Biodata update | Edit own biodata and reopen employee detail/report. | Only own linked employee changes; values reconcile across profile/master. |
| PROFILE-002 | P0 | Other-person biodata | Change submitted employee/user ID to another fixture. | Unauthorized modification rejected server-side. |
| PROFILE-003 | P1 | Profile synchronization | Change linked admin/SPV/staff photo and gender; compare users and karyawan. | Both intended representations stay synchronized; correct avatar after refresh. |
| PROFILE-004 | P1 | Profile photo constraints | Try PNG/JPEG within 5 MB, oversize, renamed text file and failed upload. | Valid image accepted; unsafe/oversized payload rejected; old image survives failure. |
| PROFILE-005 | P1 | Signature lifecycle | Upload transparent PNG ≤5 MB, replace, delete and view printed slip. | Signature belongs to correct user; no broken or stale image after intended update. |
| PROFILE-006 | P1 | Stamp lifecycle | Owner uploads/replaces/removes PNG stamp; attempt as other roles. | Owner output correct; unauthorized stamp actions rejected if owner-only policy applies. |
| PROFILE-007 | P0 | Profile request protection | Submit each update/upload/delete without valid session/CSRF and with altered action. | No unauthorized mutation; record handler gaps separately from UI behavior. |
| PROFILE-008 | P1 | WhatsApp token settings | Save dummy QA token, reload, replace and clear. | Value scoped correctly; unavailable to other users/public pages. |

### FACE — QR, face enrollment, liveness and capture

Roles: Staff / linked Admin/SPV; Admin manages reset.

Source anchors: [ambil_qrcode.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/ambil_qrcode.php), [register_face.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/register_face.php), [process_face_register.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/process_face_register.php), [attendance_face.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/attendance_face.php), [verify_attendance_face.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/verify_attendance_face.php), [attendance_capture.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/attendance_capture.php), [foto_capture_absensi.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/foto_capture_absensi.php), [ATTENDANCE_VERIFICATION.md](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/ATTENDANCE_VERIFICATION.md).

| ID | Priority | Scenario | Steps / data | Expected result |
|---|---|---|---|---|
| FACE-001 | P0 | Employee QR/link | Generate/download employee QR and scan on phone. | Correct employee attendance page opens; kiosk can open without login by design. |
| FACE-002 | P1 | Invalid kiosk ID | Open missing, malformed, unknown and another valid ID. | Invalid IDs fail cleanly; valid kiosk shows only intended public attendance scope, never payroll/templates. |
| FACE-003 | P0 | First enrollment | Enroll active linked employee using guided face registration; reload. | Valid templates persist and registration status becomes complete. |
| FACE-004 | P1 | Enrollment permission | Attempt another employee's enrollment and reset without admin permission. | Unauthorized enrollment/reset rejected; existing templates remain. |
| FACE-005 | P1 | Reset lifecycle | Admin allows reset, staff re-enrolls, admin locks/deletes face. | Permissions and template state follow action; attendance requires current valid enrollment. |
| FACE-006 | P1 | Camera denied/unavailable | Deny permission, use busy camera/no camera, then grant and retry. | Helpful recoverable error; no accidental attendance success. |
| FACE-007 | P1 | Model loading failure | Block face-model asset/CDN in browser; retry when restored. | Verification remains unavailable until loaded; no bypass or infinite success state. |
| FACE-008 | P1 | Detection quality | Try no face, multiple faces, poor light, glasses and changed angle. | Clear guidance; invalid detection fails; normal enrollment remains usable. |
| FACE-009 | P0 | Liveness challenge | Complete and fail the on-screen movement/blink instructions. | Normal flow requires challenge; failure does not issue attendance approval. |
| FACE-010 | P0 | Mismatch identity | Employee B tries employee A's QR with B's face. | Server comparison rejects mismatch; no attendance/photo row for A. |
| FACE-011 | P0 | Similarity boundary | Developer-assisted QA: submit controlled descriptors just below/at/above 63% before rounding. | Below threshold rejects even if display rounds to 63%; threshold/above eligible for approval. |
| FACE-012 | P0 | Malformed descriptor | Submit wrong-length, strings, NaN-like values and malformed template fixture. | Rejected cleanly; threshold is not lowered to accommodate corrupt data. |
| FACE-013 | P0 | Forged confidence | Post face_verified=1 and face_confidence=100 without server approval. | Attendance rejected; browser-supplied confidence cannot authorize it. |
| FACE-014 | P0 | Challenge CSRF | Request/verify challenge with missing/wrong CSRF or wrong HTTP method. | Invalid request rejected; no usable receipt. |
| FACE-015 | P0 | Token expiry | Verify face, wait beyond 120 seconds, submit attendance. | Expired approval rejected; new verification required. |
| FACE-016 | P0 | Token replay | Complete attendance; replay same approval and image. | No second attendance mutation or duplicate capture. |
| FACE-017 | P0 | Wrong-session token | Copy valid approval into separate browser session. | Rejected even with same employee/photo. |
| FACE-018 | P0 | Token context swap | After verification alter employee, direction, date context or attendance row. | Context mismatch rejected; reverify required. |
| FACE-019 | P0 | Enrollment changed after verification | Issue approval, reset/re-enroll face, submit old approval. | Old approval rejected due to enrollment fingerprint change. |
| FACE-020 | P0 | Photo substitution | Verify using photo A; submit photo B with same token. | SHA-256 binding rejects substitution; no partial attendance write. |
| FACE-021 | P1 | Capture file boundaries | Test JPEG at/over 512 KiB and 1280px per dimension; PNG, zero-byte and corrupt JPEG. | Only valid JPEG within both limits accepted. |
| FACE-022 | P0 | Paired captures | Perform valid masuk and pulang; inspect review images and DB links. | Distinct correct captures linked to same attendance row/direction; no overwriting masuk with pulang. |
| FACE-023 | P0 | Capture transaction failure | Induce photo-write failure in QA while submitting valid attendance. | Attendance and capture commit together or both roll back; retry requires valid fresh verification. |
| FACE-024 | P0 | Photo reviewer scope | Open same image as admin, own-branch SPV, other-branch SPV, branchless SPV, owner, staff and guest. | Current policy: admin and correctly scoped SPV allowed; all other listed roles denied. |
| FACE-025 | P1 | Legacy capture absence | Review attendance made before capture persistence. | Clear no-photo state; no broken image mistaken for verification failure. |
| FACE-026 | P1 | Photo endpoint headers | Open authorized capture and inspect response/cache; repeat after logout. | Correct JPEG; private evidence does not become publicly reusable through cache/link access. |
| FACE-027 | P1 | Spoofing boundary assessment | With consent, test screen/photo spoof attempt on QA identities; record whether liveness rejects. | Record result as security assessment; browser liveness/descriptors do not prove server-verified live camera origin. |

### ATT — Clock-in, clock-out, GPS and attendance corrections

Roles: Employee kiosk; Admin; Supervisor review scope.

Source anchors: [absen.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/absen.php), [proses_absen.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_absen.php), [security_functions.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/security_functions.php), [histori_absensi.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/histori_absensi.php), [tambah_absensi_manual.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/tambah_absensi_manual.php), [update_absensi.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/update_absensi.php), [update_alasan_karyawan.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/update_alasan_karyawan.php).

| ID | Priority | Scenario | Steps / data | Expected result |
|---|---|---|---|---|
| ATT-001 | P0 | Normal workday | Use enrolled employee inside radius; masuk at shift start; pulang at scheduled end. | One attendance row, correct server times/GPS, Hadir and expected status; two captures. |
| ATT-002 | P0 | Geofence inside/outside | Clock in and out inside radius, exactly at boundary and just outside. | Ordinary attendance follows radius rule both directions; outside rejection does not write attendance. |
| ATT-003 | P1 | GPS permission/recovery | Deny GPS, simulate timeout, then enable and retry. | No false location success; clear retry path. |
| ATT-004 | P0 | Malformed GPS | Post blank, malformed and forged location fields through QA request inspection. | Server validates format/geofence; document client-coordinate spoofing limitation separately. |
| ATT-005 | P1 | Missing branch coordinates | Clear branch GPS configuration on isolated fixture and attend. | Observe configured bypass behavior; classify whether company accepts it before passing policy. |
| ATT-006 | P0 | Double click | Tap submit rapidly; repeat within 10 seconds. | No duplicate row, wrong clock-out or duplicate photo; clear pending/result UI. |
| ATT-007 | P0 | Concurrent sessions | Submit same employee's clock-in simultaneously from two sessions. | At most one valid daily clock-in; no duplicate daily rows/captures. |
| ATT-008 | P1 | Refresh/network retry | Drop connection after submit, reconnect and refresh. | UI reflects persisted state; retry cannot convert unknown success into unintended second action. |
| ATT-009 | P0 | Clock-out already completed | Try pulang again with fresh verification. | Existing pulang and capture unchanged; clear rejection. |
| ATT-010 | P0 | Missing clock-in | Choose pulang without masuk, supply required reason and valid face/location. | Pulang-only row has no invented masuk; report labels Tidak Absen Masuk. |
| ATT-011 | P1 | Missing-in reason validation | Submit missing-in pulang with reason under 5 chars, blank and valid. | Invalid reason blocks; valid reason stored on intended day. |
| ATT-012 | P0 | Missing clock-out | Leave yesterday's masuk without pulang; compare history and payroll. | Past incomplete day follows half-day treatment; current in-progress day not prematurely treated the same. |
| ATT-013 | P1 | Public forbidden statuses | Craft kiosk OFF/Alpha/special-leave submissions. | Rejected rather than bypassing authorized leave/manual flows. |
| ATT-014 | P0 | Kiosk Cuti/Sakit route | Submit Cuti or Sakit with reason from attendance page. | Creates pending pengajuan_izin; does not silently create approved absence or bypass quota. |
| ATT-015 | P1 | Kiosk leave collision | Submit when overlapping pending/approved leave exists or daily row already exists. | No duplicate conflicting request; useful message. |
| ATT-016 | P1 | Evidence attachment | Submit valid and oversize/invalid proof for supported reason flow. | Accepted evidence linked correctly; rejected upload does not create misleading successful request. |
| ATT-017 | P0 | Manual attendance add | Admin adds historical row with intended employee/date/time/status. | Exactly one manual row with audit marker/actor; visible in rekap/statistics/payroll. |
| ATT-018 | P0 | Manual duplicate/date conflict | Add manual row over existing physical attendance or approved leave. | No silent duplicate or overwrite; conflict handled explicitly. |
| ATT-019 | P0 | Manual correction | Admin edits masuk/pulang/keterangan on QA late row; inspect raw minutes, reports and payroll. | Dependent values stay consistent; stale menit_terlambat is a defect, not an accepted correction. |
| ATT-020 | P0 | Unauthorized correction | As staff/SPV/guest call add/update endpoints with another row ID. | Only intended authorized role can modify attendance. |
| ATT-021 | P1 | Reason update | Use missing-attendance reason flow; edit own and then another employee's row. | Own eligible reason persists with timestamp; unauthorized update rejected. |
| ATT-022 | P1 | Midnight transition | Leave kiosk open across local midnight; submit with old approval then fresh flow. | Old date-bound approval rejects; new attendance belongs to correct business date. |
| ATT-023 | P1 | Status consistency | Compare same normal/late/missing-in/missing-out/manual row across role dashboards and exports. | Same underlying day classified consistently; documented exceptions clearly labeled. |

### LATE — Tiered lateness and half-day boundaries

Roles: Admin / Employee / Payroll tester.

Source anchors: [keterlambatan_functions.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/keterlambatan_functions.php), [proses_absen.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_absen.php), [izin_functions.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/izin_functions.php), [proses_pengajuan_izin.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_pengajuan_izin.php), [slip_gaji_process.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/slip_gaji_process.php).

| ID | Priority | Scenario | Steps / data | Expected result |
|---|---|---|---|---|
| LATE-001 | P0 | Grace boundary | With 08:00 shift/default settings, test 08:00, 08:10 and 08:11. | 0/10 minutes: Tepat Waktu and Rp0; 11 minutes: Terlambat and Rp15,000. |
| LATE-002 | P0 | Tier-one boundary | Test raw lateness 19,20,21 minutes. | 19/20: Rp15,000; 21: Rp25,000. |
| LATE-003 | P0 | Tier-two interval | Test lateness 25,26,30,31 minutes. | Rp25,000; Rp35,000; Rp35,000; Rp45,000 respectively. |
| LATE-004 | P0 | Three-hour cap | Test lateness 179,180,181 and 240 minutes. | All have capped deduction Rp335,000 under defaults; raw lateness still retains actual minutes. |
| LATE-005 | P1 | Seconds rounding | Test 08:10:00, 08:10:01, 08:10:59 and 08:11:00. | PHP rounds to nearest minute: raw 10,10,11,11 respectively; statuses Tepat Waktu,Tepat Waktu,Terlambat,Terlambat; deductions Rp0,Rp0,Rp15,000,Rp15,000. |
| LATE-006 | P0 | Multiple late days | Seed 11,21,26 minute late days; generate slip. | Per-day sum Rp75,000; not flat-rate × three days. |
| LATE-007 | P0 | Legacy raw-minutes NULL | Use legacy Terlambat row with NULL minutes and fallback Rp12,000. | Daily legacy deduction Rp12,000; distinguish legacy fallback from tiered calculation. |
| LATE-008 | P1 | Change lateness policy | Change configured grace/rates/cap in QA; generate fresh slip and reopen saved slip. | Fresh calculation uses current settings; saved slip changes only through explicit edit. |
| LATE-009 | P0 | Invalid policy settings | Attempt zero interval, negative rates, negative grace and cap below grace via settings/QA DB fixture. | No divide-by-zero or nonsensical payroll; invalid configuration blocked or surfaced as defect. |
| LATE-010 | P0 | Half-day duration boundary | Compare completed Hadir durations 329,330,331 minutes. | Below 330 is half-day under payroll query; 330/331 not duration-based half-day. |
| LATE-011 | P0 | First three conversions | Create four Hadir pulang-only days in same month; convert first three as authorized reviewer. | First three become Izin Setengah Hari with actor/time; no annual quota debit or new leave request. |
| LATE-012 | P0 | Fourth conversion | Convert fourth missing-in day in same employee/month. | Rejected by 3/month cap. |
| LATE-013 | P0 | Conversion period isolation | Convert row in next month and another employee in original month. | Limits apply separately by employee and attendance month/year. |
| LATE-014 | P0 | Invalid/repeated conversion | Convert row with masuk, non-Hadir row and already-converted row. | All rejected without audit/count mutation. |
| LATE-015 | P0 | Concurrent conversion cap | With count=2, submit two different conversions simultaneously. | At most one succeeds; current count-then-update implementation requires explicit race testing. |
| LATE-016 | P0 | Conversion scope | SPV converts own-branch and other-branch row; staff tries direct request. | Only authorized scope succeeds. |
| LATE-017 | P0 | Conversion payroll effect | Generate slip before/after converting a missing-in row; reconcile transport and reports. | Converted row counts 0.5 day and shows conversion label consistently. |

### LEAVE — Leave requests, quota and approval

Roles: Linked Staff/Admin/SPV; Admin/Owner/SPV reviewers.

Source anchors: [staff_pengajuan_izin.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/staff_pengajuan_izin.php), [kelola_pengajuan_izin.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/kelola_pengajuan_izin.php), [proses_pengajuan_izin.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_pengajuan_izin.php), [izin_functions.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/izin_functions.php).

| ID | Priority | Scenario | Steps / data | Expected result |
|---|---|---|---|---|
| LEAVE-001 | P0 | Cuti lifecycle | Submit two effective future days; inspect pending quota; approve as another authorized reviewer. | Pending reserves 2; approval uses 2 and creates correct linked absence rows once. |
| LEAVE-002 | P0 | Izin lifecycle | Repeat with ordinary Izin. | Quota deducted for effective days; correct absence label. |
| LEAVE-003 | P0 | Sakit without proof | Submit valid Sakit without attachment; approve. | Current policy consumes quota for effective days. |
| LEAVE-004 | P0 | Sakit with proof | Submit Sakit with valid doctor-evidence attachment; approve. | Current policy does not consume annual quota; attachment viewable to reviewer. |
| LEAVE-005 | P1 | Special leave types | Repeat Menikah, Menikahkan Anak, Melahirkan and Duka Cita individually. | All supported; no annual quota debit; duration subject to reviewer decision and input limits. |
| LEAVE-006 | P1 | Attachment validation | Try allowed JPG/JPEG/PNG/PDF, >6 MB, corrupt file and disguised executable. | Allowed safe evidence usable; invalid input rejected without orphan successful request. |
| LEAVE-007 | P1 | Date validation | Submit end-before-start, impossible/blank date, cross-year; test 31/32-day normal range and 100/101-day Melahirkan range. | Specific validation error; no request/quota change. |
| LEAVE-008 | P1 | Backdated requests | Test Cuti yesterday; Sakit and Duka Cita exactly 14 days back and 15 days back; other special types yesterday. | Sakit/Duka Cita allow up to 14 days back; other types cannot start in past; timezone edge consistent. |
| LEAVE-009 | P0 | Overlapping range | Create pending/approved request then submit range sharing first/last date. | Inclusive overlap rejected; rejected/cancelled range may be reused. |
| LEAVE-010 | P0 | Insufficient quota | Request exactly available days, then one more; reduce quota while request pending before review. | Valid amount accepted; approval rechecks availability; no negative available quota. |
| LEAVE-011 | P1 | Weekend/holiday exclusion | Request across configured non-working days and branch/global holiday. | Effective-day count excludes applicable non-working dates; preview equals materialized rows. |
| LEAVE-012 | P1 | Zero effective days | Request only holidays/weekend or dates already covered by attendance. | Rejected if no effective eligible day; no quota reservation. |
| LEAVE-013 | P0 | Approval attendance conflict | Submit leave, then add physical/manual attendance before approving. | Approval recalculates/skips occupied dates; never overwrites actual attendance. |
| LEAVE-014 | P0 | Reviewer scope and self-review | Review own request, other-branch request and authorized subordinate request. | Self/other-branch blocked; authorized other-person request accepted. |
| LEAVE-015 | P0 | Reject request | Reject with blank/short note, then valid reason. | Short note blocked; valid rejection frees reserved quota and displays reviewer note. |
| LEAVE-016 | P0 | Cancel pending | Cancel own pending request; try cancelling someone else's. | Own quota reservation released; other-person action rejected. |
| LEAVE-017 | P0 | Cancel approved future leave | Approve future leave then cancel before start. | Eligible generated unconsumed rows removed; quota restored; physical attendance preserved. |
| LEAVE-018 | P0 | Cancel used/started leave | Try cancelling approved request starting today or earlier. | Current handler rejects cancellation; history/quota unchanged. |
| LEAVE-019 | P0 | Double review | Two reviewers approve/reject same pending request simultaneously. | One terminal decision; no duplicate absence rows or quota debit. |
| LEAVE-020 | P1 | Old pending request | Leave request pending past requested date; open and review. | Record actual handling; no assumed automatic expiry or implicit approval. |
| LEAVE-021 | P1 | Yearly quota | Compare December and next January summaries with configured annual quota. | Year isolation correct; prior-year usage does not leak into new year. |
| LEAVE-022 | P0 | Approval-layer policy gap | As admin/owner review pending request before SPV; compare required HRD process. | Current implementation is single final review; mark policy gap if SPV→HRD is required, not a passed two-stage workflow. |

### DINAS — Dinas Luar and early departure

Roles: Employee kiosk; Admin / Supervisor reviewers.

Source anchors: [proses_absen.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_absen.php), [proses_persetujuan_dinas.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_persetujuan_dinas.php), [proses_pulang_cepat.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_pulang_cepat.php), [proses_persetujuan_pulang_cepat.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_persetujuan_pulang_cepat.php), [izin_functions.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/izin_functions.php).

| ID | Priority | Scenario | Steps / data | Expected result |
|---|---|---|---|---|
| DINAS-001 | P0 | Approved Dinas request | Submit/approve future Dinas Luar, then clock in/out outside radius on covered date. | No annual quota debit; employee still clocks physically with face; correct Dinas Luar attendance. |
| DINAS-002 | P0 | Dinas date/identity binding | Try same bypass outside approved dates or for another employee. | No transferred geofence exemption. |
| DINAS-003 | P0 | Unapproved Dinas | Use ad-hoc Dinas kiosk path without approved request; attach reason/proof. | Pending Dinas follows review flow; not immediately paid/treated as approved Dinas. |
| DINAS-004 | P0 | Dinas approve/reject | Review Pending Dinas as admin/own-branch SPV; test other branch. | Correct final conversion or documented deletion on rejection; no cross-branch review. |
| DINAS-005 | P1 | Stale Pending Dinas | Use >4-hour pending fixture and open relevant attendance flow. | Verify current cleanup behavior and evidence/capture consistency; record against desired retention policy. |
| DINAS-006 | P0 | Pending Dinas pulang | Try clock-out before Dinas review completes. | Current pending-state guard works; no bypass to accepted day. |
| DINAS-007 | P0 | Early-out without permission | Clock in normally then attempt pulang before shift end. | Blocked with request path when permission required. |
| DINAS-008 | P1 | Early-out request validation | Request without masuk, after pulang, blank/short reason and twice while pending. | Invalid/duplicate requests blocked; existing attendance times unchanged. |
| DINAS-009 | P0 | Early-out approved | Submit reason; SPV/admin approve; fresh face verification then leave early. | Pulang saved once; approved permission recorded; payroll still reconciles actual-duration rule. |
| DINAS-010 | P0 | Early-out rejected | Reject request then attempt early pulang. | Rejected permission does not authorize early pulang. |
| DINAS-011 | P0 | Early-out reviewer scope | Try owner/staff, other-branch SPV and replayed review. | Only intended admin/scoped SPV review pending request once. |
| DINAS-012 | P1 | Overtime-day early-out | Attend on configured overtime day and leave earlier than normal shift end. | Normal-workday early-out gate does not incorrectly block flexible overtime-day duration. |

### OT — Overtime requests and actual hours

Roles: Linked employees; Approvers; Payroll admin.

Source anchors: [staff_pengajuan_lembur.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/staff_pengajuan_lembur.php), [proses_pengajuan_lembur.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_pengajuan_lembur.php), [kelola_pengajuan_lembur.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/kelola_pengajuan_lembur.php), [lembur_functions.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/lembur_functions.php), [kalender_functions.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/kalender_functions.php), [slip_gaji_form.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/slip_gaji_form.php).

| ID | Priority | Scenario | Steps / data | Expected result |
|---|---|---|---|---|
| OT-001 | P0 | Submit overtime permission | Request today/future dates with ≥5-character purpose. | One Pending request; no absence row or quota debit. |
| OT-002 | P1 | Overtime range limits | Try past start, reversed range, 31 days,32 days and impossible date. | Today/future up to 31 calendar days allowed; invalid range rejected. |
| OT-003 | P0 | Overtime overlaps | Try overlapping Pending/Disetujui requests; then overlap Ditolak/Dibatalkan. | Blocking status ranges rejected; inactive requests do not block reuse. |
| OT-004 | P0 | Review overtime | Approve/reject as authorized reviewer; rejection reason below/at 3 chars. | Correct terminal status, actor/time/note; short rejection reason blocked. |
| OT-005 | P0 | Overtime self/scope review | Review own request and other-branch employee as SPV. | Denied; authorized subordinate review works. |
| OT-006 | P0 | Cancel overtime | Cancel own Pending and Disetujui request, then try other's/terminal request. | Own allowed states cancelled; no quota change; other's/invalid states blocked. |
| OT-007 | P0 | Approved actual work | Approve weekday overtime; employee leaves 90 minutes after shift. | Suggestion shows 1.5 hours from actual attendance, not requested span. |
| OT-008 | P0 | Unapproved actual work | Leave 90 minutes late with no/Pending/Rejected/Cancelled request. | Approved-overtime helper excludes it; verify legacy form/server fallback does not silently pay it. |
| OT-009 | P0 | Rounding boundaries | Create approved late-out durations 14,15,44,45 minutes. | Half-hour rounding yields 0,0.5,0.5,1.0 hours respectively. |
| OT-010 | P0 | Missing attendance | Approved request but no day row, no masuk, no pulang or pulang at/before shift. | No approved overtime hours fabricated. |
| OT-011 | P0 | Weekly overtime eligibility | On configured overtime day work 10:00–14:00; test eligible/ineligible position. | Weekly helper suggests 4h only for eligible position; no weekday double count. |
| OT-012 | P1 | Custom overtime weekday | Change weekly overtime day from Saturday; retest helpers/incentive labels. | Uses configured days; stale Saturday/Ahad labels do not misrepresent calculation. |
| OT-013 | P0 | Add suggestion twice | Use Tambahkan in slip form twice; switch employee/month and reopen saved slip. | No accidental double counting or stale suggestion; explicit manual input remains under control. |
| OT-014 | P0 | Overtime follow-up capture | Finish initial pulang; complete reason/attachment overtime flow, wait/cancel/retry. | Fresh verification required after form; consumed initial approval cannot be reused. |
| OT-015 | P0 | Cancel after payroll saved | Cancel previously approved overtime after slip save. | Saved payroll not silently mutated; discrepancy and recalculation policy explicit. |
| OT-016 | P0 | Holiday/shift-change overtime | Approved overtime on national holiday or after employee branch/shift change. | Compare suggestion against intended payroll policy; current helper uses weekday/current branch shift, so record mismatches. |
| OT-017 | P0 | Overtime approval-layer gap | Admin/owner approves before SPV; inspect status fields. | Current single-step review documented; required two-layer process remains policy gap. |

### CAL — Workweek, holidays and calendars

Roles: Admin; all roles view scoped calendar.

Source anchors: [data_hari_libur.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/data_hari_libur.php), [hari_libur_generator.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/hari_libur_generator.php), [tambah_libur_bersama.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/tambah_libur_bersama.php), [hapus_libur_bersama.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/hapus_libur_bersama.php), [kalender_functions.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/kalender_functions.php), [kalender_widget.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/kalender_widget.php).

| ID | Priority | Scenario | Steps / data | Expected result |
|---|---|---|---|---|
| CAL-001 | P1 | Workweek settings | Save normal workdays and disjoint overtime days; reload every calendar. | Settings persist and day classification matches all role pages. |
| CAL-002 | P1 | Invalid workweek | Save empty normal days, overlapping work/overtime days and invalid day numbers. | Invalid combinations rejected; valid configuration retained. |
| CAL-003 | P1 | Global holiday | Create national holiday and review both branches. | Holiday visible globally; applicable leave days excluded. |
| CAL-004 | P1 | Branch holiday | Create company holiday for QA-A only. | QA-A affected; QA-B not excluded from work/leave calculations. |
| CAL-005 | P1 | Holiday range/edit/delete | Add ≤31-day range, edit single holiday, delete and repeat duplicate date/scope. | Correct dates affected; uniqueness and scope maintained. |
| CAL-006 | P1 | Holiday generation | Generate selected 2026/2027 suggestions, deselect some, repeat import. | Only selected entries saved once; verification-required indicators retained. |
| CAL-007 | P1 | Generator dates | Compare generated output with bundled reference dataset and manually reviewed company calendar. | Discrepancies flagged for human verification; calculated dates not treated as automatically official. |
| CAL-008 | P0 | Libur bersama attendance | Use bulk libur action with absent, already-present and leave-covered employee fixtures. | Existing actual attendance preserved; intended employee/date scope only; no duplicated rows. |
| CAL-009 | P0 | Remove libur bersama | Delete the QA bulk holiday entries. | Only intended generated rows removed; physical attendance/other branch unaffected. |
| CAL-010 | P1 | Calendar navigation | Move month/year including February leap year and Dec→Jan; test mobile. | Correct date grid and labels; no missing/duplicated days. |
| CAL-011 | P1 | Calendar scope/status | Compare pending/approved leave, attendance and holidays for staff/SPV/admin/owner. | Only permitted employee/branch details shown; statuses and badge counts agree. |

### PAY — Payroll calculation, save, edit and approvals

Roles: Admin creates; Owner approves; Employee acknowledges.

Source anchors: [slip_gaji_form.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/slip_gaji_form.php), [slip_gaji_process.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/slip_gaji_process.php), [ajax_save_rate.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/ajax_save_rate.php), [ajax_get_overtime_details.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/ajax_get_overtime_details.php), [proses_acc_gaji.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_acc_gaji.php), [owner_approval_gaji.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/owner_approval_gaji.php), [slip_gaji_karyawan.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/slip_gaji_karyawan.php).

| ID | Priority | Scenario | Steps / data | Expected result |
|---|---|---|---|---|
| PAY-001 | P0 | New payroll | Select employee/month with known attendance and rate fixture; preview/save. | Correct identity/period/components stored; saved values match preview. |
| PAY-002 | P0 | Numeric oracle | Use worked payroll example below; compare form, saved row, PDF and Excel. | Penghasilan Rp5,675,000; potongan Rp175,000; gaji bersih Rp5,500,500. |
| PAY-003 | P0 | Transport half-days | Seed 10 full +2 half Hadir days; apply Rp20,000/day. | 11 paid transport days and Rp220,000 before any intentional manual override. |
| PAY-004 | P0 | Missing-in unconverted | Compare missing-in row before and after half-day conversion. | Show current treatment explicitly; unconverted full-day fallback must be reviewed against company policy. |
| PAY-005 | P0 | Dinas pay | Include approved Dinas Luar attendance with short/incomplete duration. | Reconcile implemented Dinas treatment across transport, late deduction and overtime; flag inconsistent half-day logic. |
| PAY-006 | P0 | Tiered and legacy lateness | Mix raw-minute and legacy NULL late rows; save payroll. | Correct daily sum with explicit legacy fallback; not uniform flat deduction. |
| PAY-007 | P0 | Lateness manual override | Enable override, enter amount; disable and recalculate. | Manual amount used only when explicitly selected; automatic mode recalculates server-side. |
| PAY-008 | P1 | Average-rate rounding | Use daily deductions whose total divided by count is fractional. | Printed rounded nominal × count discrepancy identified; authoritative total remains correct. |
| PAY-009 | P0 | Extra income/deduction rows | Add/remove/reorder multiple descriptions with rate/qty/nominal. | Correct lines and sum persist; deleted lines do not remain after edit. |
| PAY-010 | P0 | Blank extra description | Submit nonzero nominal with blank description and mismatched arrays. | Totals reconcile with persisted detail lines; hidden/unpersisted monetary component is defect. |
| PAY-011 | P1 | Money parsing | Enter Rp formats, decimals, zero, negatives, huge values and empty optional amounts. | No silent factor-of-1000 parsing error, NaN or overflow; unacceptable negatives rejected. |
| PAY-012 | P0 | Payroll tampering | Alter posted employee/period/totals/rates/qty and omit normally-present fields in QA. | Server authorization/validation holds; omitted overtime field must not bypass approved-hour policy. |
| PAY-013 | P0 | Duplicate payroll period | Create same employee/month twice and submit concurrently. | Duplicate prevented or explicit version/replacement policy; never ambiguous two active slips. |
| PAY-014 | P0 | Edit within window | Edit within five days; change component and save. | Existing slip updated; details replaced transactionally; approvals handled according to approved edit policy. |
| PAY-015 | P0 | Edit window edge | Try just before, at and after five days from created_at. | Server enforces defined 5-day boundary; UI and handler agree. |
| PAY-016 | P0 | Edit after approval | Change approved slip inside edit window; inspect all approval flags and employee view. | Changed pay must require intended reapproval; stale signatures approving new amounts are a defect. |
| PAY-017 | P0 | Payroll failure rollback | Induce detail insert failure after header save in QA. | Header and all detail rows roll back; existing slip remains intact. |
| PAY-018 | P0 | Admin approval signature | Approve without signature, then upload signature and approve. | Missing signature blocked; approval actor/time recorded on correct slips. |
| PAY-019 | P0 | Owner approval assets | Approve with missing signature/stamp, then both present. | Missing prerequisites blocked; valid assets allow intended approval. |
| PAY-020 | P0 | Approval sequence enforcement | Call owner approval on non-admin-approved slip; employee acknowledgement before owner approval. | Required admin→owner→employee order enforced by handler; UI-only gate is insufficient and must be logged. |
| PAY-021 | P0 | Employee acknowledgement ownership | Acknowledge own authorized slip; include another employee's ID in same batch. | Other employee slip never acknowledged; mixed-ID behavior explicit. |
| PAY-022 | P0 | Approval batch | Select multiple valid slips then mixed invalid/already-approved/nonexistent IDs. | Only intended valid rows affected; count/status response matches actual updates. |
| PAY-023 | P0 | Approval replay | Repeat same approval request twice. | No unintended timestamp replacement/duplicate notification; idempotency or explicit rejection. |
| PAY-024 | P0 | Rate AJAX access | Save rate as admin; attempt as staff/guest and change employee ID. | Authorized change only; stored rate correct and new form defaults refreshed. |
| PAY-025 | P0 | Payroll visibility | Open staff salary list/detail, owner queue and admin list at each approval stage. | Only intended stages visible; private salaries never leak by changing IDs. |
| PAY-026 | P1 | Empty period/employee switch | Choose no-attendance month then switch employee/year. | No previous employee values retained; zeros/empty state correct. |
| PAY-027 | P1 | Stored-slip stability | Change employee name/rates, shift and company profile after save; reopen/export. | Document which fields are snapshots vs live lookups; monetary totals remain stable until explicit edit. |

### EXPORT — Excel, PDF, print and report reconciliation

Roles: Admin / Owner / Staff with permitted scope.

Source anchors: [export_absensi.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/export_absensi.php), [xlsx_writer.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/xlsx_writer.php), [export_staff_absensi.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/export_staff_absensi.php), [export_statistik.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/export_statistik.php), [export_karyawan_cabang.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/export_karyawan_cabang.php), [export_karyawan_pdf.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/export_karyawan_pdf.php), [export_slip_gaji.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/export_slip_gaji.php), [export_slip_gaji_list.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/export_slip_gaji_list.php), [laporan.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/laporan.php), [laporan_slip_batch.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/laporan_slip_batch.php).

| ID | Priority | Scenario | Steps / data | Expected result |
|---|---|---|---|---|
| EXPORT-001 | P0 | Talenta-style XLSX opens | Export attendance Excel; open in Excel and LibreOffice. | Real XLSX opens without repair/format warnings; sheet/title/date range correct. |
| EXPORT-002 | P0 | Exact export columns | Compare attendance header with 15-column mapping below. | All names/order match code; no shifted columns. |
| EXPORT-003 | P0 | Export filter parity | Select branch, date range and employee search with multiple pages; export. | All matching filtered records exported, not just visible page; no other branch records. |
| EXPORT-004 | P0 | Export server source | Alter posted display data and branch label while exporting Excel. | Rows remain DB-derived and authorized; misleading label/ID mismatch flagged. |
| EXPORT-005 | P0 | Known attendance row | Export 08:21–17:30 against 08:00–17:00 shift with raw late=21. | Late 0:21; schedule 9:00; actual 8:39; real 9:00 (rounded); overtime after 0:30. |
| EXPORT-006 | P0 | Legacy and missing-in rows | Export NULL raw-minute legacy late row and pulang-only row. | Legacy Late In blank; missing-in Actual Working Hour blank and correct status text. |
| EXPORT-007 | P1 | Nonworking-day export | Export overtime-day attendance with normal shift configured. | Schedule/early-out/after-shift columns blank under current logic; real duration still available. |
| EXPORT-008 | P1 | Export placeholders | Export converted half-day and approved overtime examples. | Overtime Duration Before and Hourly Time Off Taken currently 0:00; flag feature gap, not proof of complete Talenta integration. |
| EXPORT-009 | P0 | Excel interpretation policy | Compare Actual/Real working hours and overtime-after with paid approved overtime. | Current export arithmetic is labeled; raw overtime-after is not mistaken for payroll-approved hours. |
| EXPORT-010 | P1 | Special characters | Export names with &, apostrophe, accents, long text and formula-like prefixes. | Valid escaped readable cells; untrusted text never executes spreadsheet formulas. |
| EXPORT-011 | P1 | Empty/large export | Export zero rows, full year and large employee set. | Valid file/clear empty output; complete rows, reasonable runtime and no PHP text in download. |
| EXPORT-012 | P1 | Staff attendance export | Export staff own attendance then alter employee ID request. | Own correct date range only; another employee denied. |
| EXPORT-013 | P1 | Statistics export | Export same month/branch as statistics screen. | Counts/percentages/rank ordering reconcile with screen and raw fixture. |
| EXPORT-014 | P1 | Employee branch Excel | Export employees by branch/status. | Correct employee set, identity, rates/fields and text formatting. |
| EXPORT-015 | P1 | Employee PDF/biodata | Run employee list, branch detail and biodata print routes. | Correct chosen employee/branch; no clipped identity fields/photos. |
| EXPORT-016 | P0 | Single salary PDF | Export saved slip at each approval stage. | All monetary lines/totals/period correct; signatures/stamp reflect authorized stage. |
| EXPORT-017 | P0 | Salary list Excel | Export salary period/list with multiple employees/branches. | Correct selected rows and grand totals; no unauthorized salary data. |
| EXPORT-018 | P1 | Batch slips | Print per-employee and division batch with many slips. | One intended slip per section/page, complete signatures, no mixed employee headers or blank trailing pages. |
| EXPORT-019 | P1 | Payroll reports | Run report-center per-employee, division report, division recap and slip-batch variants. | Correct filter/date scope and totals across each supported variant. |
| EXPORT-020 | P1 | Attendance print variants | Run recap, employee statistics and annual champion report variants. | Correct period, employee/rank and totals; year filter not ignored. |
| EXPORT-021 | P1 | Print layout | Preview A4 portrait/landscape as appropriate with long names and multipage tables. | No clipped columns, overlapping totals, unreadable text or broken page breaks. |
| EXPORT-022 | P0 | Export direct access | Call every export/print URL as guest/staff/SPV/owner/admin; alter record IDs. | Each endpoint enforces intended role and ownership independently of menu visibility. |
| EXPORT-023 | P1 | Invalid export inputs | Submit reversed/missing dates, unsupported format and nonexistent branch. | Clear error/empty state; no unfiltered full database export. |

### REPORT — Dashboards, history, statistics and performance ranking

Roles: All four roles.

Source anchors: [admin_dashboard.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/admin_dashboard.php), [owner_dashboard.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/owner_dashboard.php), [supervisor_dashboard.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/supervisor_dashboard.php), [staff_dashboard.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/staff_dashboard.php), [statistik_absensi.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/statistik_absensi.php), [owner_statistik_absensi.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/owner_statistik_absensi.php), [staff_statistik.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/staff_statistik.php), [klasemen_performance.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/klasemen_performance.php), [staff_ranking_history.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/staff_ranking_history.php).

| ID | Priority | Scenario | Steps / data | Expected result |
|---|---|---|---|---|
| REPORT-001 | P0 | Dashboard reconciliation | Use known mixed attendance fixture; compare counts for all roles. | Totals correct for intended scope; no duplicate count from joins/captures. |
| REPORT-002 | P1 | Attendance history filters | Combine employee, branch, month/date/status filters and pagination. | Displayed rows/counts reflect complete filter intersection. |
| REPORT-003 | P0 | Supervisor branch isolation | Open own/other branch employee detail, history, calendar and review URLs. | Only own scope accessible; changing query IDs cannot bypass scope. |
| REPORT-004 | P1 | Owner views | Navigate branch list/detail, employee list/detail, recap and statistics. | Correct cross-branch read view; links preserve selected context. |
| REPORT-005 | P1 | Staff own views | Open statistics, salary report, ranking history and calendar. | Own data correct; no other employee private detail accessible by ID. |
| REPORT-006 | P1 | Performance ranking fixture | Seed employees with known on-time/late/absence differences and ties. | Recompute displayed score from implementation's formula; sort/ties and period filters stable. |
| REPORT-007 | P1 | Ranking empty/inactive | Test no data, one employee, resigned employee and zero eligible days. | No division by zero, NaN or misleading champion; eligibility policy documented. |
| REPORT-008 | P1 | Annual/monthly boundary | Compare December/January and annual ranking history. | Correct year/month attribution; no cumulative period leak. |
| REPORT-009 | P1 | Notification badge consistency | Create/approve/reject pending izin, Dinas, early-out and overtime requests. | Relevant badge counts/list items update and match reviewer branch scope. |
| REPORT-010 | P1 | Cross-page status parity | Track identical fixture in charts, row detail, recap, print and payroll. | Same meaning for late/half-day/Dinas/OFF/Alpha, or documented business distinction. |

### SEC — Cross-cutting security, robustness and mobile usability

Roles: QA tester using isolated accounts.

Source anchors: `All public routes and mutation/export handlers`, [config.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/config.php), [security_functions.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/security_functions.php), [.htaccess](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/.htaccess).

| ID | Priority | Scenario | Steps / data | Expected result |
|---|---|---|---|---|
| SEC-001 | P0 | Authorization route sweep | For every user-facing PHP endpoint in source index, try guest and each wrong role. | Private endpoints deny access; intentional public kiosk/registration expose only intended data. |
| SEC-002 | P0 | CSRF mutation sweep | Replay each create/edit/delete/approve/upload with missing, invalid and other-session CSRF. | Unauthorized cross-site mutation impossible; document handlers that lack server checks. |
| SEC-003 | P0 | GET mutation sweep | Try known delete/face actions by direct GET without valid CSRF. | No unsafe mutation via unauthenticated/cross-site navigations; existing GET-handler risk logged. |
| SEC-004 | P0 | IDOR sweep | Swap employee, user, slip, request, attendance and capture IDs; include arrays/mixed batches. | No cross-person/cross-branch read or mutation outside permissions. |
| SEC-005 | P0 | Input injection sweep | Use harmless quote/HTML/script-marker strings in names, reasons, searches and report labels. | Text escaped in UI/export; no executed script or SQL error/disclosure. |
| SEC-006 | P0 | File upload security | Try renamed executable, double extension, path-like filename and malformed image on every upload type. | No executable stored/served; server verifies content and safe destination. |
| SEC-007 | P0 | Sensitive files | Request enrollment data, logs, evidence paths, signatures and config/schema artifacts as guest. | No unintended biometric/payroll/token/config disclosure; public asset exceptions explicitly reviewed. |
| SEC-008 | P0 | Role change session | Demote active admin/SPV in another session and immediately call privileged endpoint. | Old session cannot retain removed privilege. |
| SEC-009 | P1 | Network/server errors | Use offline mode, timeout and simulated 500 during each critical form. | No false success, duplicated operation or permanently disabled form; safe retry path. |
| SEC-010 | P1 | Browser coverage | Run smoke journey on Android Chrome, iPhone Safari and desktop Chrome/Edge. | Camera/GPS, QR, uploads, forms and downloads operate or provide clear supported fallback. |
| SEC-011 | P1 | Small screens | At 360px width use menus, modals, date pickers and wide tables. | Primary controls accessible; horizontal scrolling intentional; no hidden submit buttons. |
| SEC-012 | P2 | Theme and accessibility | Switch light/dark, keyboard navigate, inspect focus, labels and errors. | Readable contrast, visible focus and useful input/error labels; theme persists. |
| SEC-013 | P1 | Large lists | Use realistic employee/year attendance volume; filter/search/report and review pages. | No fatal timeout/memory error; loading and pagination usable; record measured timings. |
| SEC-014 | P1 | Concurrent unrelated employees | Have several QA employees attend simultaneously. | No session/identity mixing or unnecessary global blocking; each row/capture belongs correctly. |
| SEC-015 | P0 | Audit trail | Perform create/edit/review/delete/login failures with QA identities. | Available logs have correct actor/action/time; missing audit coverage recorded for sensitive operations. |

### WA — WhatsApp integration and scheduled reminders

Roles: Admin / isolated notification test harness.

Source anchors: [cron_reminder_absensi.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/cron_reminder_absensi.php), [proses_acc_gaji.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_acc_gaji.php), [proses_upload_ttd.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_upload_ttd.php).

| ID | Priority | Scenario | Steps / data | Expected result |
|---|---|---|---|---|
| WA-001 | P1 | Reminder selection | Inspect selected missing-attendance fixtures with known active/status/date conditions using mocked delivery. | Recipient list matches intended rule; no actual employee contacted during fixture runs. |
| WA-002 | P1 | Reminder missing token | Run scheduler test with no configured token and mocked provider. | Clear skip/failure; no fatal loop or misleading sent count. |
| WA-003 | P1 | Provider failure | Mock invalid token, timeout and error response for reminder and salary notification. | Payroll decision remains consistent; notification failure visible and not reported as confirmed delivery. |
| WA-004 | P0 | Salary approval notification | Owner approves QA slip with mocked provider; inspect target, message and URL. | Correct employee/period and deployment HTTPS URL; no salary sent to wrong number. |
| WA-005 | P1 | Repeat scheduler/approval | Run same scheduled interval or approval again against mock. | Duplicate-send behavior measured; required deduplication gap recorded. |
| WA-006 | P1 | Token/recipient isolation | Configure two test admin tokens and missing/invalid employee number. | Selected sender policy understood; no token leakage or fallback to unrelated recipient. |

### E2E — End-to-end release journeys

Roles: QA tester switching isolated role sessions.

Source anchors: `All modules`.

| ID | Priority | Scenario | Steps / data | Expected result |
|---|---|---|---|---|
| E2E-001 | P0 | Employee to paid slip | Create branch/position/shift/employee/staff; enroll; masuk/pulang; generate slip; admin/owner approve; employee acknowledge; export. | One continuous identity/history/payroll chain; correct captures and approved totals. |
| E2E-002 | P0 | Leave to payroll | Submit Cuti across holiday; approve; review quota/calendar/absence; create payroll and export. | Effective leave days, quota, attendance and salary policy reconcile. |
| E2E-003 | P0 | Dinas to payroll | Approve Dinas; attend outside radius; review capture as scoped SPV; generate slip. | Valid face/captures, correct Dinas status and agreed pay without ordinary geofence denial. |
| E2E-004 | P0 | Overtime to payroll | Approve weekday overtime; work extra; add suggestion once; approve/export slip. | Only intended approved actual hours paid; attendance/export/payroll differences explicitly explained. |
| E2E-005 | P0 | Missing-in correction journey | Pulang-only with reason; reviewer converts; inspect month cap; generate slip. | Audit and half-day classification propagate without invented masuk or quota debit. |
| E2E-006 | P0 | Offboarding journey | Create/save payroll/history; deactivate employee/user; try login, old session and QR; view historical reports. | Access ends as intended while authorized historical/payroll data remains consistent. |
| E2E-007 | P0 | Upgrade regression journey | Restore previous-version fixture, apply migrations, then repeat capture, leave, overtime, conversion and payroll/export. | No data loss; old and new records work together and all critical totals reconcile. |

## Debug checks after a failure

Use read-only queries against the QA database, adapting IDs and table columns to the migrated schema. For attendance, compare absensi employee/date/time/status/minutes/conversion audit with its absensi_capture directions. For leave, compare pengajuan_izin status/effective-day count/potong_kuota/id_pengajuan links and quota summary. For overtime, compare approved date range, actual times, selected shift and form suggestion. For payroll, reconcile slip_gaji header with slip_gaji_penghasilan/slip_gaji_potongan, approval flags and exported totals. Check schema_migrations for the feature's required migration.

For manual corrections or seeded boundary fixtures, record exactly what you changed. A direct DB fixture is not proof that the normal UI creates the same data correctly. After debugging, reproduce once through the intended UI/handler.

## Release gate

- All P0 cases executed and passing, or explicitly accepted deviations recorded by the responsible owner. No unresolved unauthorized access, wrong salary, missing photos after successful capture, duplicate attendance/payroll, or data-loss issue.
- Business-policy gaps resolved or explicitly excluded from release scope; do not mark a single-stage approval as passing a two-stage requirement.
- Core E2E journey passes on both an Android and an iPhone test device where those are supported deployment targets.
- Export totals reconcile to saved records; migrations and restore have been demonstrated on QA copies.
- Every failed case has evidence, an owner and a successful retest after fix. Rerun affected downstream modules: attendance changes require payroll/report/export regression.

## Coverage notes

This plan covers the discovered feature families and their handlers, including legacy/ad-hoc attendance paths, master-data changes, migrations, seed/backfill utilities and notification hooks. It is broad manual coverage, not exhaustive input-space coverage or proof of security. Revisit it when master advances. The bundled attendance tests are supplementary: php tests/attendance_face_test.php and node tests/attendance_capture_frontend.cjs; they do not replace device/database/workflow QA and were not executed for this checklist.

## Source route index

Use this inventory for the authorization/CSRF sweep. Includes/helpers are not standalone feature pages; check they do not disclose data when directly requested. SQL/schema and infrastructure files belong to ENV checks.

- [absen.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/absen.php)
- [admin_dashboard.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/admin_dashboard.php)
- [admin_detail_karyawan.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/admin_detail_karyawan.php)
- [admin_footer.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/admin_footer.php)
- [admin_header.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/admin_header.php)
- [admin_kalender.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/admin_kalender.php)
- [admin_pengaturan.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/admin_pengaturan.php)
- [ajax_get_overtime_details.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/ajax_get_overtime_details.php)
- [ajax_save_rate.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/ajax_save_rate.php)
- [alert_messages.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/alert_messages.php)
- [ambil_qrcode.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/ambil_qrcode.php)
- [attendance_capture.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/attendance_capture.php)
- [attendance_face.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/attendance_face.php)
- [biodata_akun_form.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/biodata_akun_form.php)
- [buat_akun.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/buat_akun.php)
- [buat_akun_owner.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/buat_akun_owner.php)
- [check_db.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/check_db.php)
- [config.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/config.php)
- [cron_reminder_absensi.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/cron_reminder_absensi.php)
- [daftar_admin.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/daftar_admin.php)
- [daftar_supervisor.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/daftar_supervisor.php)
- [data_cabang.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/data_cabang.php)
- [data_hari_libur.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/data_hari_libur.php)
- [data_jabatan.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/data_jabatan.php)
- [data_karyawan.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/data_karyawan.php)
- [export_absensi.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/export_absensi.php)
- [export_karyawan_cabang.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/export_karyawan_cabang.php)
- [export_karyawan_pdf.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/export_karyawan_pdf.php)
- [export_slip_gaji.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/export_slip_gaji.php)
- [export_slip_gaji_list.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/export_slip_gaji_list.php)
- [export_staff_absensi.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/export_staff_absensi.php)
- [export_statistik.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/export_statistik.php)
- [foto_capture_absensi.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/foto_capture_absensi.php)
- [hapus_akun_sendiri.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/hapus_akun_sendiri.php)
- [hapus_libur_bersama.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/hapus_libur_bersama.php)
- [hari_libur_generator.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/hari_libur_generator.php)
- [histori_absensi.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/histori_absensi.php)
- [index.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/index.php)
- [izin_functions.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/izin_functions.php)
- [jam_kerja.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/jam_kerja.php)
- [kalender_functions.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/kalender_functions.php)
- [kalender_widget.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/kalender_widget.php)
- [kelola_pengajuan_izin.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/kelola_pengajuan_izin.php)
- [kelola_pengajuan_lembur.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/kelola_pengajuan_lembur.php)
- [keterlambatan_functions.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/keterlambatan_functions.php)
- [klasemen_performance.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/klasemen_performance.php)
- [laporan.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/laporan.php)
- [laporan_absensi_print.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/laporan_absensi_print.php)
- [laporan_biodata_print.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/laporan_biodata_print.php)
- [laporan_gaji_print.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/laporan_gaji_print.php)
- [laporan_karyawan_print.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/laporan_karyawan_print.php)
- [laporan_slip_batch.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/laporan_slip_batch.php)
- [lembur_functions.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/lembur_functions.php)
- [lihat_karyawan_cabang.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/lihat_karyawan_cabang.php)
- [login.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/login.php)
- [logout.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/logout.php)
- [master_process.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/master_process.php)
- [migrate.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/migrate.php)
- [migration_helpers.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/migration_helpers.php)
- [owner_approval_gaji.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/owner_approval_gaji.php)
- [owner_cabang.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/owner_cabang.php)
- [owner_dashboard.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/owner_dashboard.php)
- [owner_data_karyawan.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/owner_data_karyawan.php)
- [owner_detail_cabang.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/owner_detail_cabang.php)
- [owner_detail_karyawan.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/owner_detail_karyawan.php)
- [owner_footer.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/owner_footer.php)
- [owner_hapus_akun.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/owner_hapus_akun.php)
- [owner_header.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/owner_header.php)
- [owner_histori_absensi.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/owner_histori_absensi.php)
- [owner_kalender.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/owner_kalender.php)
- [owner_pengaturan.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/owner_pengaturan.php)
- [owner_rekap_absensi.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/owner_rekap_absensi.php)
- [owner_statistik_absensi.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/owner_statistik_absensi.php)
- [process_face_register.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/process_face_register.php)
- [proses_absen.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_absen.php)
- [proses_acc_gaji.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_acc_gaji.php)
- [proses_biodata.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_biodata.php)
- [proses_buat_akun_mandiri.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_buat_akun_mandiri.php)
- [proses_ganti_password.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_ganti_password.php)
- [proses_pengajuan_izin.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_pengajuan_izin.php)
- [proses_pengajuan_lembur.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_pengajuan_lembur.php)
- [proses_persetujuan_dinas.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_persetujuan_dinas.php)
- [proses_persetujuan_pulang_cepat.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_persetujuan_pulang_cepat.php)
- [proses_pulang_cepat.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_pulang_cepat.php)
- [proses_upload_ttd.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/proses_upload_ttd.php)
- [register_face.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/register_face.php)
- [security_functions.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/security_functions.php)
- [seed_backfill_absensi.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/seed_backfill_absensi.php)
- [seed_dummy_data.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/seed_dummy_data.php)
- [seed_helpers.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/seed_helpers.php)
- [setting_users.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/setting_users.php)
- [slip_gaji.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/slip_gaji.php)
- [slip_gaji_form.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/slip_gaji_form.php)
- [slip_gaji_karyawan.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/slip_gaji_karyawan.php)
- [slip_gaji_process.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/slip_gaji_process.php)
- [staff_dashboard.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/staff_dashboard.php)
- [staff_footer.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/staff_footer.php)
- [staff_header.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/staff_header.php)
- [staff_kalender.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/staff_kalender.php)
- [staff_laporan_gaji.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/staff_laporan_gaji.php)
- [staff_pengajuan_izin.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/staff_pengajuan_izin.php)
- [staff_pengajuan_lembur.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/staff_pengajuan_lembur.php)
- [staff_pengaturan.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/staff_pengaturan.php)
- [staff_ranking_history.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/staff_ranking_history.php)
- [staff_statistik.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/staff_statistik.php)
- [staff_statistik_print.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/staff_statistik_print.php)
- [statistik_absensi.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/statistik_absensi.php)
- [supervisor_dashboard.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/supervisor_dashboard.php)
- [supervisor_data_karyawan.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/supervisor_data_karyawan.php)
- [supervisor_detail_karyawan.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/supervisor_detail_karyawan.php)
- [supervisor_footer.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/supervisor_footer.php)
- [supervisor_header.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/supervisor_header.php)
- [supervisor_kalender.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/supervisor_kalender.php)
- [supervisor_pengaturan.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/supervisor_pengaturan.php)
- [tambah_absensi_manual.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/tambah_absensi_manual.php)
- [tambah_libur_bersama.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/tambah_libur_bersama.php)
- [toggle_face_reset_permission.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/toggle_face_reset_permission.php)
- [update_absensi.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/update_absensi.php)
- [update_alasan_karyawan.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/update_alasan_karyawan.php)
- [verify_attendance_face.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/verify_attendance_face.php)
- [xlsx_writer.php](https://github.com/Mackovlak/ProjectWebAbsensi/blob/6f7c40739c83fcdc23e9370fc9edb8a823605286/xlsx_writer.php)
