# Sky Tech Academy — Instructor Portal

Simple passcode portal for instructors and the office. Live at https://www.skytechacademy.org/instructors/

- `index.html` — the whole portal (sign-in, documents by category, search).
- `data/lock.json` — passcode lock (PBKDF2 + AES-GCM). `data/instructors.bin`, `data/office.bin` — encrypted document lists.
- `vault/*.bin` — encrypted documents. Nothing here is readable without a passcode.
