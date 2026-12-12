# Security Policy — Shiffa

Shiffa handles clinic and patient data. Treat security as a product feature.

## Rules
- Never commit passwords, test account credentials, private keys, or patient data to this repository, Notion, or chat.
- Use Firebase Authentication for staff login. Do not build custom password checking in the browser.
- Enforce roles (doctor, receptionist, nurse, admin) in Firestore Security Rules, not only by hiding UI elements. A receptionist must not be able to read medical history or doctor notes.
- Each doctor may access only their own patients and visits, except explicitly shared read-only history.
- Change every default/test password before any customer demo, and use fake patients only in demos.
- Keep backups/exports and an access log for patient records.

## Before selling to a clinic
- [ ] Repository private or sensitive material removed
- [ ] Test passwords removed from docs and changed
- [ ] Firebase Auth enabled with role claims
- [ ] Firestore rules reviewed and tested per role
- [ ] Backup and restore tested
- [ ] Demo clinic uses fake data only

## Reporting
Report security issues privately to the project owner. Do not open a public issue with patient data or credentials.
