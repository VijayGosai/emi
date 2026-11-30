# IoT Platform — Timesheet

Work on the IoT monitoring platform (web, server and mobile app).

| Period | File | Hours |
|---|---|---|
| 29 Oct – 30 Nov 2026 | [2026-11.csv](2026-11.csv) | 310 |

## 29 Oct – 30 Nov 2026

| Date | Task | Details | Hours |
|---|---|---|---|
| 29 Oct | Sensor page | Added an average-value tile to the sensor page and made the sensor title larger and clearer above the gauge. | 1 |
| 29 Oct | Reports | Gaps in sensor readings now count as downtime in reports. Added Downtime and Average options to the report screen. | 3 |
| 30 Oct | Settings: sensor card design | Settings to customize the sensor card's size, text and colors, with a live preview of the result. Settings page now uses the full screen width. | 6 |
| 2 Nov | Location maps | New location maps: upload a floor plan, place live sensor boxes on it, and draw rooms, walls, doors, windows, entries, exits and stairs. Server storage and access rules per user role. | 10 |
| 3 Nov | Map editor | Map editor with autosave, undo/redo, right-click menus, and sensor box shape, size and color options. | 8 |
| 3 Nov | History Undo | Actions recorded in History can now be undone from the History page. | 4 |
| 4 Nov | Users page | Details card when hovering a user's name, and a right-click menu with the common user actions. | 3 |
| 4 Nov | Settings: test push notification | Admin can send a test push notification to a chosen user's phone to check delivery. | 2 |
| 4 Nov | Location maps | Sensor values on the map shown in their status color (OK, warning, down and so on). | 1 |
| 4 Nov | HTTP devices | Started HTTP device support: devices can send readings over HTTP instead of MQTT. | 4 |
| 5 Nov | Location maps | View on Map popup from any sensor, snap to grid in the editor, and Back returns to the page you came from. | 5 |
| 5 Nov | Settings: test SMS | Admin can send a test SMS to a chosen user to check SMS delivery. | 2 |
| 5 Nov | HTTP sensor simulator | Web-based simulator that sends device readings in the PRTG HTTP push format, for testing HTTP devices without hardware. | 4 |
| 5 Nov | Mobile app: sensor status and alerts | Android app: a sensor shows Disconnected only after the server confirms its device is offline. Colored count badges and an All chip on each location. Sensor page with the gauge range, the period's min/max and 6H to 100D charts. Tapping an alert opens its sensor; mark read and remove alerts. Hebrew sensor names correct in the PDF report. | 6 |
| 6 Nov | HTTP devices | Finished HTTP devices: readings received on port 5055 in PRTG format alongside MQTT, offline detection when a device goes silent, and a per-owner removal timeout. | 4 |
| 6 Nov | Web and mobile app sync | Acknowledge, un-acknowledge, resolve and Clear on alerts now stay in sync between the web and the phone app, live. Users can turn their own email/SMS/push notifications on or off, synced both ways. | 8 |
| 6 Nov | Mobile app: live sync and Personalize | Alert acknowledge, un-acknowledge, resolve and clear stay in sync with the web, live. An alert's push is removed from the phone once it is handled. Push, Email and SMS switches synced with the web. Personalize: light/dark theme, English or Hebrew (right-to-left), text size and start screen. Two new alert sounds. | 8 |
| 7 Nov | Messaging | New messaging system: chats between the master admin, super admins and their users, plus announcements to selected users, groups or locations. Live delivery, push to phones, unread counts. | 10 |
| 7 Nov | Mobile app specifications | Written implementation instructions for the Android app: alert and notification sync, and location maps. | 2 |
| 7 Nov | Mobile app: location maps and messages | Location maps in the app with live sensor boxes and pinch-zoom. Messages: chats, announcements, unread counts, edit and delete, and links to sensors and alerts. Tapping a message notification opens it. | 10 |
| 8 Nov | Server stability | Investigated the repeated 504 errors (server running out of memory). Removed the memory cap and added an automatic watchdog that restarts the web server before it slows down. | 6 |
| 8 Nov | Messaging | Simplified messaging: removed the separate Issue/Service/Help screens; announcements now land in each person's chat so they can reply. | 4 |
| 9 Nov | Messaging | WhatsApp-style layout with a single new-chat button instead of several, and clearer wording for selected users, groups and locations. | 4 |
| 9 Nov | Custom notifications | Master admin can write a message and push it to chosen people. It shows on top of their alerts until they clear it, and the admin sees who has cleared it. | 6 |
| 10 Nov | Sensor pause | Pause a sensor from its menu for a set time (15 minutes to 7 days) or until a date and time; it resumes by itself. | 6 |
| 10 Nov | Smaller changes | Phone numbers limited to 9 digits after +972. New users get Email and Push alerts by default (SMS optional). Alert table actions always visible. | 3 |
| 10 Nov | Mobile app specifications | Written implementation instructions for the Android app: messaging, custom notifications and timed pause. | 2 |
| 11 Nov | Sensor pause schedules | Planned pause from one date and time to another, and a daily pause on every day or selected days. The server starts and ends them automatically. | 6 |
| 11 Nov | HTTP devices | New HTTP sensors are named in the Device_key format (e.g. 4C9A5E_temp3) with short unit names. | 2 |
| 11 Nov | Server stability | Fixed location pages showing 'page not found'. The automatic restart now waits for the old server to stop fully, and its health check also tests location pages. | 2 |
| 12 Nov | Sensor pause follow-ups | A sensor with a planned pause shows in blue, and one click on 'Resume Pause' cancels the plan. Saving a sensor's settings no longer cancels a planned pause. Sensor preview no longer opens over the right-click menu. | 3 |
| 12 Nov | Mobile app: alerts by group and sensor menu | Alerts grouped into Group and Location boxes with Group and Location filters, Mark read / Mark unread, and a phone notification opens Alerts at that alert. Long-press a sensor: the web's pause options, rename, acknowledge, view on map and send a message about it. Announcement recipients as checklists with Select all. | 10 |
| 13 Nov | Mobile app: notification settings | Edit a sensor's notification rules in the app: pick a template, change the Warning, Down and Unusual rules, gauge range and unit, then save for this sensor or as a new template, with the same checks as the web. Negative readings show the minus sign on the left. | 5 |
| 13 Nov | Mobile app: watchlist and sensor history | Sensor menu by role, as on the web: Settings, Watchlist, History and Remove sensor for master and super admins. Watchlist page with live values. Sensor history shows who paused, acknowledged or renamed it and how long each pause or acknowledge lasted. | 5 |
| 14 Nov | Production server | Production deployment kit (push from dev, release folders, rollback). Production database copied from dev, readings compression on production, faster loading of location users, Nginx header fix. | 6 |
| 14 Nov | Dev server move | Dev server moved to dserver.from-il.com. | 2 |
| 16 Nov | Sign out | Sign out now returns to the login screen. | 1 |
| 17 Nov | Sensor filters | Sensor status filters on the dashboards; alert rows link to their sensor. | 3 |
| 18 Nov | Phone layout | Web pages fit phone screens. | 3 |
| 18 Nov | UI redesign | New look matching the design boards: blue main color, light sidebar, phone bottom bar, dashboards, sensor and device pages, Alerts, History, Report, list pages, Messages, Settings and maps. Sensor card New/Standard design choice in Settings. | 10 |
| 18 Nov | Mobile app: server and search | App moved to the production server. Sensors with no recent reading show as Disconnected, as on the web. Master admin search finds devices and sensors, not only groups. | 6 |
| 19 Nov | UI redesign: pop-ups | All pop-up windows and confirmations match the design boards, on desktop and phone. | 3 |
| 20 Nov | UI redesign: menus and buttons | Icons in the side menu and right-click menus, bigger status dots, back/forward buttons on every page, delete buttons always last. | 2 |
| 20 Nov | Groups and Users lists | Hover lists of users, locations, devices and sensors (with status colors) on the Groups list; Role and Owner columns on the Users list. | 1 |
| 20 Nov | Alerts | Tab totals, paging past 200 alerts, new column order, filters by type with counts, one Ack/Un-ack button, clearing only resolved alerts with checkboxes. | 3 |
| 20 Nov | Personalize | Group header strip; box border, separator line and strip colors; Personalize page with a live preview of the real pages beside the controls. | 2 |
| 20 Nov | Sensor settings | Min/Max scale for the gauge and chart; calibration (multiply, divide, offset) applied to new readings. | 2 |
| 20 Nov | Smaller changes | Notification templates View button, Messages and Report layout fixes, alert delivery switch on the dev server, production SSH access for a client PC. | 1 |
| 20 Nov | Device MQTT commands | Commands to Tasmota devices from the right-click menu (and a button on phones and the device page): Check Now, Set TelePeriod, device and network information (Status 0 / 5), device name, Restart and Reset. The device's answer is shown, every command is recorded in History, and the Tasmota simulator answers commands for testing. | 5 |
| 20 Nov | Device console | Terminal-style console for a device (master admin): type any Tasmota command and see the raw answer, with earlier commands recalled. On phones a full-screen terminal that types at the prompt, fits above the keyboard and keeps the keyboard open, with one-tap quick commands. | 3 |
| 20 Nov | Battery sensors and Check Now | Mark a sensor as a battery with full (100%) and empty (0%) voltages; cards and the sensor page show the level in % with a battery icon. Check Now added to the sensor menu. | 2 |
| 23 Nov | Sensor cards | Values on sensor cards, the sensor page and the hover preview always use the status color, green for OK. | 1 |
| 23 Nov | User page | Add User in Assigned Locations: opens Create User in the same group with the same locations already ticked. | 1 |
| 24 Nov | Live sensor values | Connected Devices, All Group Dashboard and the User page re-read opened sensors' values every 30 seconds, so cards no longer turn gray while their sensors are still reporting. | 3 |
| 24 Nov | Locations list | Sortable Location Name, Group, Sensors and Users columns. Users column lists who is assigned to each location. Right-click (long-press on phones) to open, edit or add users; the Add User form matches Create User. | 5 |
| 24 Nov | Groups and Alerts | Sortable Group Name, Owner, Locations, Users, Devices and Sensors columns on Groups. Clear All Resolved and Send notification on their own row under the Alerts filters. | 1 |
| 24 Nov | User page | Edit Location and + Add Location buttons in Assigned Locations. | 1 |
| 25 Nov | Alert emails: open in app | Sensor alert emails get an Open sensor link that opens the sensor in the Android app when installed (Android App Links), or on the website otherwise. | 3 |
| 25 Nov | Connected Devices | Correct sensor status counts (only devices still connected), refreshed every minute. A status filter opens every matching device and shows only its sensors in that state. | 3 |
| 25 Nov | Sensor cards and charts | Device MAC and sensor ID on every card. Trend chart value axis zooms to the readings so small changes are visible. Card mini chart matches the hover preview chart. | 3 |
| 25 Nov | User page: Add Map | + Add Map button opens a new blank map for one of the user's locations. | 1 |
| 26 Nov | Per-sensor chart timeframe | Each sensor can have its own chart timeframe, set from the sensor menu for one or many sensors. It sets the card chart, hover preview and the sensor page's Trend chart. Trend chart draws straight lines between readings. | 5 |
| 26 Nov | Logo size | Small, Medium or Large size for the platform logo in Settings > Personalize. | 1 |
| 26 Nov | Mobile app: dashboard refresh | Dashboard values and statuses update by themselves: live readings, every minute, after an alert changes and when returning to the app. No need to press reload. | 4 |
| 27 Nov | Time zone per user | Each user can have their own time zone, which overrides the group's on every page, chart, alert, History entry, message and PDF. Time zone lists show the current offset; summer and winter time follow by themselves. | 4 |
| 27 Nov | Sign out when unused | Master admin sets how long the website or phone app can be left unused before logging in again (15 minutes to 7 days, or Never; 1 hour by default). The login page says why. | 3 |
| 27 Nov | Virtual sensors | New sensors computed from a formula over other sensors (sum, average, difference, minimum, maximum and so on), with a live result while editing, alerts like a normal sensor and history of their values. | 8 |
| 27 Nov | Virtual sensor guide | Short guide for virtual sensors with screenshots and a use-case diagram. | 1 |
| 28 Nov | Help Center | New Help page with guides for the signed-in role (master admin, super admin, admin, manager, user), a help button on every page, and Show me how tours that lead to the right page and point at each button step by step. In English and Hebrew. | 8 |
| 28 Nov | Virtual sensors: follow-ups | Master admin only for now. Inputs can only be sensors placed in the group's locations, and the picker shows each sensor's current value and status on hover. | 3 |
| 28 Nov | Bluetooth devices | Unnamed Bluetooth devices that gateways hear nearby (UnknownXXXXXX RSSI) are no longer added as sensors. | 1 |
| 28 Nov | SMS delivery check | Tested SMS sending by sending the SMS gateway email to a test inbox and checked what is sent. Found the email account has reached its daily sending limit, mostly from a test sensor alerting every minute. | 2 |
| 29 Nov | PRTG migration script | Reusable script that copies a customer's PRTG setup into the platform through PRTG's API: groups, locations, gateways, sensor names, users and who can see what. A dry run shows what it will do before anything is saved, and running it again only adds what is missing. | 6 |
| 29 Nov | PRTG migration | Cleared the old groups and test users, ran the migration on the dev server, created passwords for the new users with a PDF of their logins to hand out, and checked the super admin's access after the migration. | 3 |
| 30 Nov | Help Center: every page | Guides for every page and feature: 42 new guides (52 in all) in 10 areas: getting started, groups and locations, dashboards and maps, sensors, devices, alerts, messages, history, users and settings. Each is shown only to the roles that can use it, with Show me how tours, in English and Hebrew. | 6 |
| 30 Nov | Project documentation | Implementation log brought up to date with a summary of the work since September. | 1 |
| 30 Nov | Mobile app: web app page, charts, gauge and PDF | App connected to the dev server (dserver). Web app page in the menu for master and super admins, signed in automatically. 30D and 100D charts drawn like the web, without flat lines. Gauge needle always shown. Hebrew month names the right way round in the PDF report. | 12 |
| | **Total** | | **310** |

## Adding entries

One CSV per billing period, named `YYYY-MM.csv`, with one row per task per day: `Date` (`YYYY-MM-DD`), `Task`, `Details` (what was delivered) and `Hours`. Add the period's total to the table at the top when it closes.
