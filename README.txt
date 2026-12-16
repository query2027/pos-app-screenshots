pOS (query2027/pos-app-2027) - screenshots
==========================================
App run in the browser (headless Chromium, mobile viewport 390x844 @2x) using the app's own local demo mode
(node server/node/index.ts --local) with the built-in sample data. Roles: owner, tenant (Tenzin Dorjee), staff (Ramesh Naik).

contact-sheets/  18 sheets, 5 screens each (this is a partial set, see notes)
screenshots/     individual full-resolution PNGs, grouped by area

Notes on what you have (partial set, captured in a first pass):
- Route screenshots under 3_owner / 4_tenant / 5_staff are viewport-only (top of each screen, no scrolled continuations).
- Owner/tenant/staff route shots were taken BEFORE some demo-data touch-ups: Invites & people is empty, requests show 'Unassigned',
  staff Expenses is empty, and the staff avatar reads 'R(' (invite name 'Ramesh Naik (caretaker)').
- 6_misc-probes holds exploration/debug captures; kept as requested ('any condition').
- Not captured: desktop/wide layout, scrolled sections of long pages, payment/pay-link/verify-receipt result screens.

Index
-----
1_getting-started/01_a01_welcome_signin.png  -  Welcome · Sign in
1_getting-started/02_a02_welcome_signup.png  -  Welcome · Create account
1_getting-started/03_a03_onboarding.png  -  Onboarding · Set up workspace
1_getting-started/04_a04_owner_tour_1.png  -  Owner · Tour (welcome)
1_getting-started/05_a05_owner_tour_3.png  -  Owner · Tour (spotlight)
1_getting-started/06_t_a_join.png  -  Join · Enter invite PIN
1_getting-started/07_t_a_join2.png  -  Join · PIN accepted
1_getting-started/08_t_a_join3.png  -  Join · Tenant sign-up form
1_getting-started/09_s_a_join3.png  -  Join · Staff sign-up form
2_invites-and-extras/01_o_inv_tenant_new.png  -  New invite · Tenant
2_invites-and-extras/02_o_inv_tenant_created.png  -  Invite created · Tenant (PIN)
2_invites-and-extras/03_o_inv_staff_new.png  -  New invite · Staff
2_invites-and-extras/04_o_inv_staff_created.png  -  Invite created · Staff (PIN)
2_invites-and-extras/05_t_tour_1.png  -  Tenant · Tour
2_invites-and-extras/06_s_tour_1.png  -  Staff · Tour
2_invites-and-extras/07_s_add_expense.png  -  Staff · New expense sheet
3_owner/01_s_home.png  -  Owner · Home
3_owner/02_s_rent.png  -  Rent ledger
3_owner/03_s_rent_calendar.png  -  Rent calendar
3_owner/04_s_collect.png  -  Collection round
3_owner/05_s_scan.png  -  Scan payment
3_owner/06_s_tenants.png  -  Tenants
3_owner/07_s_tenants_1.png  -  Tenant detail (Ananya)
3_owner/08_s_tenants_2.png  -  Tenant detail (Farhan)
3_owner/09_s_tenants_1_settlement.png  -  Move-out settlement
3_owner/10_s_requests.png  -  Requests
3_owner/11_s_requests_1.png  -  Request detail (sink)
3_owner/12_s_requests_2.png  -  Request detail (geyser)
3_owner/13_s_more.png  -  More
3_owner/14_s_more_properties.png  -  Properties
3_owner/15_s_more_expenses.png  -  Expenses
3_owner/16_s_more_invites.png  -  Invites & people
3_owner/17_s_more_receipts.png  -  Receipts & agreements
3_owner/18_s_more_meters.png  -  Meter readings
3_owner/19_s_more_automations.png  -  Automations
3_owner/20_s_more_reports.png  -  Reports & insights
3_owner/21_s_more_recurring.png  -  Recurring expenses
3_owner/22_s_more_backup.png  -  Backup & restore
3_owner/23_s_more_statements.png  -  Rent statements
3_owner/24_s_more_qr.png  -  QR codes
3_owner/25_s_notifications.png  -  Notifications
3_owner/26_s_outbox.png  -  Outbox
3_owner/27_s_settings.png  -  Settings
3_owner/28_s_verify.png  -  Verify a receipt
3_owner/29_s_whats-new.png  -  What's new
3_owner/30_s_privacy.png  -  Privacy policy
3_owner/31_s_terms.png  -  Terms of use
4_tenant/01_s_tenant_home.png  -  Tenant · Home
4_tenant/02_s_tenant_history.png  -  History
4_tenant/03_s_tenant_requests.png  -  Requests
4_tenant/04_s_tenant_requests_2.png  -  Request detail
4_tenant/05_s_tenant_profile.png  -  Profile
4_tenant/06_s_tenant_lease.png  -  My lease
4_tenant/07_s_tenant_statements.png  -  Rent statements
4_tenant/08_s_tenant_notifications.png  -  Notifications
4_tenant/09_s_tenant_outbox.png  -  Outbox
4_tenant/10_s_tenant_settings.png  -  Settings
4_tenant/11_s_tenant_scan.png  -  Add payment proof
5_staff/01_s_staff_home.png  -  Staff · Today
5_staff/02_s_staff_requests.png  -  Requests
5_staff/03_s_staff_requests_2.png  -  Request detail
5_staff/04_s_staff_units.png  -  Units
5_staff/05_s_staff_meters.png  -  Meter readings
5_staff/06_s_staff_expenses.png  -  Expenses
5_staff/07_s_staff_notifications.png  -  Notifications
5_staff/08_s_staff_settings.png  -  Settings
5_staff/09_s_staff_tenants_6.png  -  Tenant detail
6_misc-probes/01_x_charge.png  -  Rent · Charge / record-payment sheet
6_misc-probes/02_x_addtenant.png  -  Tenants · New tenant sheet
6_misc-probes/03_x_qs.png  -  Quick search overlay
6_misc-probes/04_dbg.png  -  Staff · New expense (debug capture)
6_misc-probes/05_probe_welcome.png  -  Welcome (probe)
6_misc-probes/06_probe_signup.png  -  Sign-up (probe)
6_misc-probes/07_probe_signup_filled.png  -  Sign-up filled (probe)