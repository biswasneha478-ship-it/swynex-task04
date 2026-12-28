# Swynex Technologies — Task 04: Test Accessibility and Deploy

> **Notice:** All data used in this submission is synthetic/fictional for practice only. No real credentials, API keys, or personal/customer records are included.

## Original-to-Output Workflow
- **Original input:** `data/mock-input.json` (24 synthetic records; working copy in project; `data/practice-data.csv` kept alongside).
- **Schema & rules:** `data/data-dictionary.csv` (`product_id`, `name`, `category`, `price`, `stock`).
- **Baseline UI:** `src/index.html` (skip link, keyboard-accessible search/filter/reset, focus outline, constraint warning banner).
- **Validation log:** `data/validation-template.csv` + screenshots in `evidence/` (`keyboard-focus.png`, `mobile-375.png`, `validation-log.png`).

## Local Setup & Run
1. Open `swynex-task04` in VS Code (Trusted Mode).
2. Run a local static server:
   ```powershell
   py -m http.server 8080
