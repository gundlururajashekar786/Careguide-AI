# REQUIREMENTS.md — CareGuide Voice

## Product objective
Build a founder-owned hospital and medical-shop information service with **Start Narration** and **Stop Narration** buttons. Begin with 5 verified hospitals/clinics and 5 licensed medical shops; demo data is fictional until partnerships exist.

## Current `index.html` features
- 5 fictional hospitals and 5 fictional medical shops; switching category and selecting an individual entry updates details.
- Narration reads the selected entry's hours, clinic fee, doctor schedule, booking instructions or pharmacy services.
- Start, Stop and narration-speed controls; visible transcript; accessible status messages.
- Appointment request **preview only**: date and preferred time; no patient details, storage, API calls or real booking.
- Single HTML file, responsive layout, with embedded CSS and JavaScript.

## Production requirements (not implemented)
1. Obtain permission and verified provider data: facility identity, actual address, contact, opening times, holiday hours, clinician specialities, clinician availability, consultation fees, booking policy and last-updated time.
2. Authorised admin portal: provider verification, role-based access, schedule updates, admission of corrections, audits and expiry of stale listings.
3. Real appointments: provider-managed slots, authentication as needed, consent, conflicts prevention, confirmed booking reference, rescheduling and cancellation.
4. Pharmacy: verify each pharmacy licence and pharmacist oversight; no prescription dispensing or medical recommendations without appropriate professional controls. Never guarantee medicine prices or stock.
5. Speech: browser Web Speech API as baseline; optional professionally reviewed Telugu/Hindi localisations and voice availability detection.
6. Privacy: minimise patient data, secure transport/storage, access controls, retention, consent, incident response and legal review of applicable health/privacy duties.
7. Safety: clear emergency guidance, no diagnosis/triage, no unsupervised treatment or dosing suggestions.
8. Testing: mobile layout, keyboard controls, screen readers, speech cancellation, empty/invalid appointment dates and flaky browser speech engines.
9. Commercial: collect provider subscriptions only after proving value and ensuring transparent advertising/sponsorship labels.

## Acceptance criteria for a future live MVP
- 5 hospitals and 5 pharmacies have consented to a listing and verified their details.
- Each listing shows an audit timestamp; stale content is not presented as current.
- Voice Start reads only the displayed verified listing; Stop cancels it.
- A booking is reported as confirmed only after provider acknowledgement.
- Users can access identical information visually and without speech.
