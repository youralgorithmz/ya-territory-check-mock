# Territory check — mock pages

Static mocks of the county-availability pages for Your Algorithm LLC, shared by link for
internal review only. Five treatments of the same offer.

| Page | Path | Built for |
|---|---|---|
| Plain form | `/` | The original sheet |
| Interactive | `/interactive/` | County picker, ZIP chips, live capacity verdict, cost strip |
| One question | `/one/` | A texted link. The whole page is "is your county open?" |
| Dossier | `/dossier/` | The pre-call send. Reads and prints like a survey report |
| Field edition | `/field/` | A phone in sunlight. Three taps and a number |

- Booking links are a deliberate `example.com` placeholder.
- The forms transmit and store nothing — client-side only.
- Not owner-approved marketing material. Do not send to a contractor.

Source of truth: `docs/marketing/*.html` in the private company repo.
Rebuild them all with `python scripts/build-form-site.py`.
