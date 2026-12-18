# TASKS.md — CareGuide Voice Build Roadmap

## Done in the prototype
- [x] Single-file website with mobile-friendly design.
- [x] Directory of 5 fictional hospitals and 5 fictional medical shops.
- [x] Select a listing to show its description.
- [x] Start/Stop narration and speed adjustment.
- [x] Text transcript and status messages.
- [x] Appointment request preview, explicitly without submission.

## Next: Replace placeholders with real partner data
- [ ] Choose a locality and find 5 willing hospitals/clinics and 5 licensed pharmacies.
- [ ] Obtain documented permission to list each provider.
- [ ] Verify and record opening hours, doctor schedules, fees, contacts, services and update date.
- [ ] Add admin workflow to amend information promptly and flag closed/changed locations.

## Next: Production engineering
- [ ] Decide secure backend, database, authentication and audited admin roles.
- [ ] Build provider availability and booking API with actual confirmation before telling users they are booked.
- [ ] Add consent and appropriate security controls for appointment data.
- [ ] Add reminders only after opt-in and a reliable confirmation flow.
- [ ] Build approved multilingual scripts and test actual voice availability.
- [ ] Test accessibility, mobile browsers, cancellation and date validation.
- [ ] Obtain legal and clinical reviews before issuing health-related advice or processing prescriptions.

## Next: Monetisation and company growth
- [ ] Interview providers about subscription willingness to pay.
- [ ] Test a fair monthly listing/booking-management charge, with sponsorship disclosures.
- [ ] Track support costs, subscription retention, booking success and provider feedback.
- [ ] Hire support, verification and engineering employees when demand and funding justify it.

## Critical release gate
- [ ] Remove every invented demo entry from the public production directory.
- [ ] Do not claim bookings, stock or fees are confirmed without a source-of-truth provider integration.
