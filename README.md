# test_hrms_web

IMPACGO HRMS Flutter web test build, served on GitHub Pages at https://hrms-test.impacgo.com.

- Built with Flutter 3.47.1: `flutter build web --release --base-href / --dart-define=PORTAL_LAUNCH_URL= --dart-define=API_BASE_URL=https://hrms.impacgo.com`
- `PORTAL_LAUNCH_URL=` (empty) turns off the ERP portal redirect, so the app shows its own HRMS username/password login page.
