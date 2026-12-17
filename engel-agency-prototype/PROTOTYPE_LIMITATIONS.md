# Prototype Limitations

This prototype is a **frontend demonstration only**. The following behaviours are simulated:

## Data & Persistence

- **All forms** save to `localStorage` (`engel_demo_enquiries`). Nothing is transmitted to ENGEL AGENCY.
- **Reference numbers** are generated client-side (`ENG-XXX-######`) — they are not validated by any backend.
- **Admin demo** has no real authentication. `localStorage` flag only.
- **Reset Demo Data** deletes all local enquiries and reseeds sample entries.

## Content

- **Contact details** (phone, email, address) are placeholders. Do not treat them as real.
- **Pricing** is not shown anywhere — no prices have been supplied.
- **Property listings** are not real. All property imagery is representative.
- **The Kenya Experience** programme details are based on the supplied catalogue; staffing, menus and itineraries are proposed, not confirmed.
- **Car rental fleet** is not represented — enquiries only.
- **Parcel delivery** has no live tracking.

## Images

- All photographs are loaded from Unsplash as placeholders. Replace with licensed company assets before final approval.
- The ENGEL AGENCY logo is a placeholder SVG mark. Replace with the official logo file.

## Not Implemented

- Real email sending
- Real SMS/WhatsApp integration
- Payment processing
- User accounts
- Real-time availability
- Multi-user admin with roles

See `FUTURE_PHP_MIGRATION.md` for how these will be addressed in production.