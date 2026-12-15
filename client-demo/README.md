# Solo Hotels & Homes — client presentation demo

All website files are inside this folder. No ZIP download or build is needed.

## Open the demo

For the connected admin and guest flows, use the same browser and localhost origin:

- Website: http://localhost:4173/
- Admin: http://localhost:4173/admin/index.html
- Guest booking management: http://localhost:4173/manage.html

If the local server is not running, run `python3 -m http.server 4173 --directory client-demo` from the Solo Hotels & Homes workspace. Individual pages can also open directly from index.html, but browsers differ in how they share file:// storage. Use localhost for the integrated presentation. Optional Google Fonts need internet; photos are bundled and typography has local fallbacks.

## Client walkthrough

1. Show the homepage and larger typography. Search by dates, rooms and guests. Compare two of the four sample properties. Click a property image, name or Explore stay to open a complete property page with gallery, room card, amenities, location, policies and booking panel.
2. Open Admin demo, choose Solo portfolio admin and enter the workspace. Overview shows sample arrivals, departures, bookings, booked value, net collected and pending refunds.
3. Open Rates & availability. Change a weekday/weekend price or sellable room count and save. Open the matching guest property page in another tab. Friday/Saturday use weekend rates. A room count of 0 closes the property to new bookings. Confirmed sample bookings reduce available rooms for their stay dates.
4. Make a guest test booking. Try SOLO10, a deposit or full payment. Use fictional details. Show confirmation, sample receipt and unsent message preview. The booking is saved in this browser and appears under admin Reservations.
5. Click Manage this booking, or open Manage booking. Enter the reference and matching fictional email. For the preloaded example use SOLO-DEMO-1043 with aarav@example.com. Change dates, review the revised price and confirm. Cancel after reviewing the sample charge/refund, then show the refund timeline. Dates and cancellations also affect sample availability and admin reports.
6. In Admin > Revenue reports, select a month. Show daily and monthly data, Excel-compatible CSV download and Print / Save PDF. Reports use booking creation date. Booked value excludes cancellations and includes illustrative tax. Net collected subtracts processed refunds; pending refunds are shown separately.
7. In Admin > Guest ID records, open Elora Tower. Search SOLO-DEMO-0831 (October 2026) and view its fictional archived ID. Choose an individual guest and front/back document side. Download the dummy PNG or select your own dummy JPG/PNG/PDF (max 5 MB). Interruption is enabled by default: save, see pending status, retry and see one saved file. Return to records to retrieve it within this tab. Select another property in the ID search to show Access denied. Manager demo roles expose only their assigned property's operational views.
8. Test booking exceptions from the checkout scenario menu: last-room conflict, failed payment and paid-but-confirmation-delayed. These demonstrate intended behaviour; they do not test a real payment gateway or inventory service.

Use Reset sample data in Admin to restore rates, inventory and bookings after presenting. It requests confirmation before clearing local demo changes. Reopening Admin requires choosing a demo role again; there is no production login.

## Data and limitations

Four properties are shown deliberately, from the nine in website requirements.pdf. Property names and palette follow the PDF. Real property photos come from the existing Solo website CMS. Rates, taxes, room details, capacities, distances, availability, policies, guest names and bookings are illustrative.

Rates and fictional booking records persist in localStorage for this browser/origin. Cross-tab changes use the browser storage event. If browser storage is unavailable, only this page's memory is used. No data is sent to a backend. Guest ID files are never placed in localStorage: selected files and ID status stay in tab memory, are discarded on refresh, and do not appear in analytics. The preloaded archived dummy card is a bundled fictional asset. Never use real guest IDs.

Role selection, reference/email lookup and property access checks are UI demonstrations, not authentication or server security. The demo has no live PMS/channel manager, OTA sync, gateway, email/WhatsApp sending, Google reviews, actual refunds, secure ID archive, migration or production analytics. No fake Google ratings or testimonials are presented. Reports now include native .xlsx as well as Excel-compatible CSV; PDF uses the browser's Print / Save PDF facility. This is a presentation prototype, not a production website or commercial quote.

## Source and implementation direction

Source: ../website requirements.pdf, all four pages. Existing website reviewed: https://www.solohotelsandhomes.com/ on 14 December 2026. Keep the property/brand identity and photography; improve search, price transparency, direct checkout and staff workflows. Choosing upgrade versus rebuild requires Aventus code/hosting access, database/ID exports, PMS/channel-manager documentation, payment/analytics ownership, verified policies and migration evidence. Optional features and commercial quotations are outside this limited demo.

## Separate admin console

All admin-specific code, standalone dashboard CSS, data engine, staff runtime and bundled admin images are in `admin/`. Open `admin/index.html`. The former admin.html address redirects to the new console. The guest website imports the shared demo data engine from admin/data-store.js so rates and bookings remain consistent. The console uses its own sans-serif dashboard layout rather than the guest website stylesheet.

## Requirements recheck additions

See [REQUIREMENTS-REVIEW.md](REQUIREMENTS-REVIEW.md) for the page-by-page coverage and remaining provider dependencies. Admin now also has Properties & rooms, Offers & coupons, Special stay enquiries, Sync & payment demos, and Privacy & launch readiness. Rates include seasonal overrides. The guest site has four accommodation categories, offers, tailored enquiry previews and completed-stay feedback. The admin Excel button exports native .xlsx, independently reopened with openpyxl during verification.

## Mobile layout correction

Guest search uses constrained grid tracks at narrow widths, has a working mobile navigation menu, and avoids small native input text. Admin tables become labelled mobile cards so status, amounts and action buttons remain visible. Tested with touch/mobile viewport emulation at 320, 360, 375, 390, 414 and 768 CSS pixels, checking against the actual configured viewport width rather than the potentially expanded layout viewport.

## Guest entry update

The admin now has a visible Add guest / Walk-in entry button in Reservations and an Add guest shortcut in the top bar. It captures contacts, stay, sample rooms/units, individual guest names and front/back ID cards in one form. Website checkout guest names, email and phone also appear automatically in the admin register. Each booking row exposes ID cards and a saved/missing status. See admin/README.md for the presentation steps and demo data lifetime.

## Family and group guest entry

Both the Reservations button and the navbar shortcut open the same guest form. The first panel now explicitly offers Single guest / Family-group, a total guest count (including the primary guest), and Add another guest / remove controls. Up to 12 fictional people can be entered under one shared reservation.

Each member gets a separate name, optional phone/email, room/unit assignment, document type and front/back ID section. Group/family name is optional. The booking details show the complete member roster and individual ID actions. Room capacity is validated per assigned room. Names, optional contacts and selected dummy ID files survive changing the guest count within the open draft; only active members are included when saving.
