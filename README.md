# test_hrms_web

IMPACGO HRMS Flutter web test build, served by GitHub Pages at https://impacgo-solutions.github.io/test_hrms_web/

- Built with Flutter 3.47.1: `flutter build web --release --base-href /test_hrms_web/ --dart-define=PORTAL_LAUNCH_URL= --dart-define=API_BASE_URL=https://hrms-test.impacgo.com`
- `PORTAL_LAUNCH_URL=` (empty) turns off the ERP portal redirect, so the app shows its own HRMS login page.
- The API is at https://hrms-test.impacgo.com (must allow CORS from https://impacgo-solutions.github.io).
