# Live demo verification

Checked: 15 December 2026  
Website: https://solo-hotels.vercel.app  
Admin: https://solo-hotels.vercel.app/admin/index.html  
Verified application revision: `208c271`

## Result

44 functional checks passed. One additional check confirmed a missing feature: reports support a single month, without a custom two- or three-month date range. The exercised flows produced no uncaught JavaScript errors or failed same-site asset requests.

One initial mobile navigation timed out. A separate retest passed three homepage loads, mobile navigation, reservations and group entry at 390px. This is a functional check, not an uptime or load guarantee.

## Working demonstration flows

| Area | Verified |
| --- | --- |
| Guest website | Homepage, images, area/type filters, date validation, room/guest counts, comparison and all four sample property detail pages with galleries and map links |
| Guest booking | Checkout without an account, coupons, full/deposit/pay-at-property options, receipt and unsent message previews |
| Payment scenarios | Failed-payment retry, delayed confirmation reconciliation, duplicate-event handling and last-room alternatives using simulated events |
| Manage booking | Reference/email lookup, date amendment, revised quote, cancellation preview, refund timeline and completed-stay feedback |
| Admin | All ten sections, booking search/status filters, website booking visibility, property editing/addition, photo validation, rates, seasonal pricing and offer controls |
| Guest register | Walk-in entry, family/group entry with individual guest details and IDs, guest-count changes preserving names and capacity validation |
| Dummy ID files | Front/back upload, type/size validation, interrupted-upload retry, preview, older-record search, editing and deletion; mobile PDF upload exercised |
| Roles | All four property-manager views restrict the visible property; cross-property ID retrieval shows access denied in the demo UI |
| Reports | Monthly revenue, Excel and CSV downloads and browser Print/Save PDF. Exported Excel and PDF were reopened successfully |
| Other controls | Tailored enquiry preview/admin inbox, hold/sync simulators, retention acknowledgement, local event preview, reset confirmation and sample restoration |
| Responsive layouts | Guest/admin layouts checked at 320, 360, 390, 768 and 1440px, including mobile menus and guest-entry dialog |

## Fixed and deployed

Retrying a failed payment previously discarded the entered guest details and selected payment options. The deployed fix preserves name, email, phone, payment plan, method and consent during retry. This was verified locally and on the live deployment.

## Remaining boundaries

- **Four of nine properties:** the remaining catalogue, verified inventory, final prices, policies and property information still need completion.
- **Integrations are demonstrations:** payment collection/refunds, PMS/channel-manager/OTA updates, email/WhatsApp delivery and Google reviews are not connected. Message previews do not send messages. Simulated last-room checks do not prove safe concurrent production bookings.
- **No production backend/security:** fictional bookings/settings use the same browser's local storage. They do not synchronize between unrelated devices or staff browsers. Uploaded ID contents remain in tab memory and disappear after refresh. Role restrictions are UI demonstrations, not secure server authorization. Private encrypted storage, real authentication, access logs, retention jobs, backup/restore and migration need implementation and verification.
- **Report date range:** monthly export works; a combined arbitrary two- or three-month report is not available.
- **Optional flows:** complete loyalty, gift-voucher, automated reminder and digital pre-check-in flows are not implemented. Early/late arrival needs can be recorded in an enquiry.
- **Testing scope:** desktop Chrome with automated mobile viewport emulation; no real payment, messaging, OTA, physical-phone camera, cross-browser, security penetration or production load testing was performed.

Only fictional records and dummy files were used in isolated test-browser sessions. The user's normal browser data was not used for test mutations. This demo is suitable for presenting the verified sample flows; it is not a complete production booking system.
