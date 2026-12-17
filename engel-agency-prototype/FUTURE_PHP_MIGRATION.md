# Future PHP / MySQL Migration Plan

The prototype's frontend must be **reused** in production with minimal modification.

## What Reuses As-Is

- `assets/css/*.css` — all stylesheets remain unchanged
- `assets/js/language.js` — translation dictionary and `Language` API
- `assets/js/navigation.js`, `interactions.js` — global UI behaviour
- `assets/js/forms.js` — validation and serialization helpers (swap only the submission endpoint)

## What Becomes PHP Partials

| Prototype | PHP Partial |
|---|---|
| Header block (repeated on every page) | `views/partials/header.php` |
| Footer block | `views/partials/footer.php` |
| Mobile menu | `views/partials/mobile-menu.php` |
| Hero section markup | `views/partials/hero.php` (parameterised) |
| Service cards | `views/partials/service-card.php` (loop) |
| Enquiry form | `views/partials/enquiry-form.php` (parameterised by service) |
| Property wizard | `views/property/wizard.php` (multi-step preserved) |

## What Becomes PHP Controllers

| Form | Endpoint | Controller |
|---|---|---|
| Airport enquiry | `POST /api/enquiries/airport` | `EnquiryController@airport` |
| Medical enquiry | `POST /api/enquiries/medical` | `EnquiryController@medical` |
| Property wizard | `POST /api/enquiries/property` | `EnquiryController@property` |
| Travel enquiry | `POST /api/enquiries/travel` | `EnquiryController@travel` |
| Car rental | `POST /api/enquiries/car` | `EnquiryController@car` |
| Parcel delivery | `POST /api/enquiries/parcel` | `EnquiryController@parcel` |
| Contact | `POST /api/contact` | `ContactController@store` |

## Replacing localStorage

In `demo-storage.js`, the `addEnquiry` method currently does:

```js
const list = this.getEnquiries();
list.unshift(enquiry);
this.saveEnquiries(list);