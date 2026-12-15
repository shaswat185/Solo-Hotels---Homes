# Solo Property Manager — separate admin console

Open http://localhost:4173/admin/index.html while the existing demo server is running. Or open index.html in this folder for the standalone UI preview. For synchronized guest/admin data, use the same browser at the same localhost address.

Files in this folder:
- index.html: admin entry point
- admin.css: independent dashboard design, with mobile navigation
- admin.js: accounts, overview, bookings, rate controls and reports
- runtime.js: dialogs, formatting and guest ID upload demonstrations
- data-store.js: shared fictional rates/bookings data engine, also imported by the guest website
- assets/: all images required by the admin console

Choose Portfolio administrator to see all 4 demo properties, or a property manager for a scoped view. Use the global search to find a booking/guest. Rates saved here affect the guest website. Reports include native Excel .xlsx, CSV and browser Print/Save PDF. PDF export uses Print / Save PDF. Guest files stay in memory only.

This remains a presentation prototype with fictional data, local browser persistence and simulated role checks. There is no real authentication, payment, PMS or secure ID storage. Do not use real guest information.

Additional files: `admin-extra.js` contains property editing, seasonal rates, coupon controls, enquiries, integration simulators and privacy/readiness views; `export-xlsx.js` creates native OOXML workbooks without external dependencies. Read `../REQUIREMENTS-REVIEW.md` for the source-to-demo coverage matrix.

## Guest register and walk-in entry

Open Reservations > Add guest / Walk-in entry, or use Add guest in the top bar. Enter primary guest name, phone, optional email/address, entry source, property, dates, rooms, sample unit assignments and guest count. Add each additional guest's name and choose an ID type. The ID cards step has front/back JPG, PNG and PDF inputs with 5 MB limits, previews and a skip/remove action. Save the entry to create a reservation, reduce sample availability and include the amount in reports. Each row has a visible ID cards action and missing/saved status.

Website checkout bookings also populate the register automatically, including the phone number. In the guest ID workspace, staff can correct guest names/ID types, upload later, preview documents and retry interrupted uploads. Walk-in records are marked Front desk; website bookings are marked Website.

All guest names/contact details must be fictional. They persist locally in this browser for the demo. Selected ID files stay only in this admin tab's memory and are cleared by refresh; they are never serialized into browser localStorage or analytics. There is no production guest database or document service.

## Family and group guest entry

Both the Reservations button and the navbar shortcut open the same guest form. The first panel now explicitly offers Single guest / Family-group, a total guest count (including the primary guest), and Add another guest / remove controls. Up to 12 fictional people can be entered under one shared reservation.

Each member gets a separate name, optional phone/email, room/unit assignment, document type and front/back ID section. Group/family name is optional. The booking details show the complete member roster and individual ID actions. Room capacity is validated per assigned room. Names, optional contacts and selected dummy ID files survive changing the guest count within the open draft; only active members are included when saving.

## Group contact fields — visibility correction

Every person's editable name and optional contact fields are now together in step 1 (Details), immediately after the primary guest. They are no longer inside the later ID-card step. Selecting Family / group adds Guest 2 immediately; Add another guest adds Guest 3 and beyond. Guest-number buttons jump directly to each person's contact card. Step 3 contains only document/room controls for those same named guests. Versioned admin CSS and guest-entry script links ensure the updated layout is requested after refresh.
