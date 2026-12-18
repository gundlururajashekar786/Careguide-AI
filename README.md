# CareGuide Voice — Narrated Hospital & Medical Shop Directory

## Can this be built?
Yes. The included `index.html` demonstrates a voice narration assistant with Start and Stop buttons using the browser's Web Speech API. It offers editable demonstration information for **five hospitals/clinics and five medical shops**. It does not use a paid AI model, microphone or a backend.

## The four files
- `index.html`: responsive working voice-narration UI, sample facility directory and appointment preview.
- `REQUIREMENTS.md`: production scope, verification, privacy and safety requirements.
- `README.md`: instructions and limits.
- `TASKS.md`: implementation plan and test checklist.

## Run
1. Extract the ZIP or download these four files into one folder.
2. Open `index.html` in a modern browser with speech support (for example, Chrome or Edge).
3. Choose Hospitals or Medical Shops, then select one of the five entries.
4. Press **Start Narration** to listen. Use **Stop Narration** to halt the speech immediately; adjust the speed if desired.
5. Use **Appointment request preview** to view a draft request. It is **not submitted** anywhere.

## Important information about data
All 10 entries are **invented placeholders**, including names, timings, fees and doctor schedules. They are not real hospitals or pharmacies, and not validated facts. Before launch, get consent and up-to-date details directly from providers. Do not advertise fake entries as live.

## How to replace sample entries
Open `index.html` with a text editor. Near the beginning of the final `<script>` are the two JavaScript arrays `hospitals` and `shops`. Each array contains five records. Replace a record only once you have verified details and obtained listing permission. For hospital records use `name`, `location`, `hours`, `fees`, `doctors`, `booking`. For shop records use `name`, `location`, `hours`, `services`, `contact`.

## Limitations
- Speech quality and language choices depend on installed browser/system voices; no microphone or voice recognition.
- The demo does not perform live AI question-answering.
- The appointment preview stores or transmits nothing and is not a booking.
- No pharmacy stock, doctor availability or consultation fees are verified.
- This is an information concept, not medical advice or an emergency service.

## Browser API reference
https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesis
https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesis/cancel
