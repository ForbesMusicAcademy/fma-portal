# fma-portal

Static pages behind **portal.forbesmusic.com.au**, giving Forbes Music Academy's parent links a branded address.

- `?t=<PortalToken>`: the family's portal home (lesson times, practice games, enrolment snapshot), from the portal's LIVE deployment.
- `times/?t=<token>`: the term lesson-times check-in, shown from the Apps Script "Term times check-in" deployment.
- `enrol/?t=<OnboardingToken>`: the new-student onboarding wizard.
- `join/`: the mid-term enquiry form (no token, no times to pick; we contact the family).

No student data is stored here. Each family's token travels only in their own link.
