# The Gas Man

A single-file iPhone web app for logging daily SoCalGas timesheets and keeping a running gross-pay total for each biweekly pay period.

- Pay math follows the 2025 SCG–UWUA/ICWUC Agreement (§4.1–4.3, Appendix A Grade 5).
- Timesheet screenshots are read on the phone with Tesseract.js. Images are never uploaded anywhere.
- Hours, deductions and settings are stored only in the phone's local storage. This repo holds no personal data.

## Install
1. Settings → Pages → Deploy from branch → `main` / root.
2. Open the Pages URL in Safari → Share → Add to Home Screen.
3. In the app: Settings → enter deductions from a recent stub → Export a backup now and then.
