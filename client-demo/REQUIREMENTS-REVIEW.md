# Requirements recheck — client demonstration

Source: `../website requirements.pdf`, all four pages. This is a presentation prototype, as requested, rather than a completed production deployment.

| PDF requirement | What can be demonstrated now | What still needs production access or decisions |
| --- | --- | --- |
| Brand palette, real photos, premium mobile homepage | Ivory/burgundy/gold guest design, larger text, bundled Solo property photos, responsive search | Final approved brand copy and image permissions |
| Story, properties, offers, direct benefits, reviews, attractions, FAQs, policies, contact | Homepage sections, admin-controlled sample offers, local areas, FAQ, tap-to-call/WhatsApp, honest review-integration placeholder | Authorised Google review feed, final policies and exact attraction distances |
| Property details and comparison | Full property pages, gallery, room details, amenities, location links, prices and side-by-side comparison | Full verified catalogue of all nine properties; this demo deliberately shows four |
| Deluxe and 1/2/3 BHK, multiple rooms, occupancy, preserved preferences | Four accommodation categories including Tharayil as a 3 BHK example, type filtering, room/guest count, preserved dates and URL parameters | Real room-type stock, verified capacities and availability from PMS |
| Search to confirmation without account | Guest checkout, sample full payment/deposit/pay-at-property plans, nightly breakdown, taxes, fees and booking reference | Real payment gateway, inventory holds and production authentication/security |
| Coupons and pricing | Admin weekday/weekend/seasonal rates; editable coupons with date/property/minimum-night checks; guest offer display | Tax and commercial offer approval |
| Last-room conflict, expired hold and sync failure | Interactive isolated one-room simulator: Guest A/B conflict, hold expiry, confirmation, sync failure/retry | Atomic server-side holds, PMS/channel manager and OTA integrations |
| Pending, failed or duplicate payments | Checkout failure, paid-but-delayed-confirmation and duplicate-event scenarios; only one local reservation per reference | Signed webhooks, payment reconciliation and actual refunds |
| Confirmations, receipts and stay management | Unsent email/WhatsApp preview, sample receipt, reference/email lookup, date changes with revised quote, cancellation/refund timeline | Authorised message delivery, invoice format and production policies |
| Genuine reviews and completed-stay feedback | No invented Google ratings; private feedback allowed only for completed fictional bookings | Authorised Google source/rating/count/date refresh, API costs, genuine booking verification and guest-media permission |
| Guest ID upload and retry | Property/booking/individual guest, front/back JPG/PNG/PDF, photo capture where supported, preview, limits, progress, interrupted retry and saved status | Real secure upload API and mobile-camera behaviour on target devices |
| Historic ID retrieval and property restrictions | Month/exact-date/reference filters, October dummy archive, missing/pending/saved status, dummy deletion and access-denied UI | Provider data export, actual access enforcement, full migration and historical record reconciliation |
| Privacy, retention and recovery | Role/property views, configurable 3–60 month retention proposal gated by legal-review acknowledgement, configuration audit, privacy/recovery/rollback design checklist | Server-enforced permissions, encryption, private storage, access logging, actual retention/deletion, tested backups and legal approval |
| Property/rate/offer management | Admin property/room/amenities editor, cover-photo replacement, new sample property, seasonal pricing and coupons | Full production CMS and verified property-specific data |
| Daily/monthly revenue and Excel/PDF | Month filter, daily table, property revenue, native .xlsx, CSV and browser Print/Save PDF | Accounting reconciliation and approved tax/invoice rules |
| GA4 mismatch, GTM, Search Console, Ads, Meta and SEO | Local event preview for calls, WhatsApp, enquiries, checkout and deduplicated booking confirmation; no personal details or external trackers | Account access and actual measurement IDs; consent, production tags, URL inventory and redirects |
| Tailored corporate/medical/family/group/extended/crew enquiries | Local unsent enquiry form with headcount/dates/room needs and portfolio-admin inbox | Delivery workflow, consent policy and actual quoted packages |
| Optional loyalty, vouchers, reminders, digital check-in, arrival/departure requests | Early/late needs can be included in special-stay enquiries; optional feature boundary is documented | Separate optional scope and pricing, as the PDF requests; no invented live loyalty/voucher system |
| Upgrade/direct-booking/rebuild estimates, fees, timing, support and handover | Launch-readiness tab lists owner/provider dependencies and handover items | A commercial proposal using your actual fees, provider costs, start date, GST and support commitments |

## What was added in this recheck

- Seasonal-rate controls and a nightly price breakdown.
- Property editing, real cover-photo preview/replacement and adding a sample property.
- A fourth sample property to demonstrate 3 BHK accommodation, plus room-type filtering.
- Admin-controlled offers/coupons and matching guest-side eligibility checks.
- Native Excel export (.xlsx), reopened and checked with openpyxl.
- Interactive hold expiry/conflict, OTA sync failure/retry and duplicate-event demonstrations.
- Tailored unsent enquiries and a portfolio-admin enquiry inbox.
- Private completed-stay feedback with explicit presentation permission.
- Exact-date ID search, PDF preview, dummy-file removal and accessible upload progress.
- Retention proposal controls, configuration audit, local analytics preview and launch-readiness checklist.

## Presentation notes

Use the same browser at `http://localhost:4173/` and `http://localhost:4173/admin/index.html` so sample changes stay in sync. IDs remain in tab memory; settings, fictional bookings, unsent enquiry previews and private sample feedback stay in local browser storage. Never use real guest IDs or personal information. None of the integration simulators prove a live PMS/payment/security integration.

Example completed stay for feedback: `SOLO-DEMO-0831`, email `kabir@example.com`. Example upcoming guest booking: `SOLO-DEMO-1043`, email `aarav@example.com`.

## Guest register follow-up

Added explicit front-desk/walk-in guest entry with contact/stay/unit details, amount received, individual guest names and inline ID-card front/back selection. Website checkout now also persists the entered phone number into the same register. Every reservation row exposes guest ID status and an ID-card action. Staff can update individual guest names/ID types. New entries affect sample inventory and reports; selected ID file contents remain in tab memory only.
