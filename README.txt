TRIPSPLIT — FINAL PROJECT

This is the complete existing TripSplit website with the updated Add expense controls integrated. No previous version or separate installation is needed.

RUN: Extract the ZIP, then open TripSplit-Final/index.html in a regular browser (Chrome, Edge, Firefox or Safari). Enable JavaScript. Do not open it inside a ZIP viewer or restricted file preview. No server, internet, or external libraries are required.

QUICK START: Click Load sample trip to explore a demonstration, or add your own participants. Reset trip clears the current trip after confirmation. Use + Add expense in the header or Expenses section to jump to the Record expense form. Enter a unique expense ID, amount, description, date, category, payer and select only the beneficiaries. Press the large green + Add expense button to save. Zero is valid. The payer need not be a beneficiary. Duplicate expense IDs, negative amounts and empty beneficiary lists are rejected.

Manage participants and expenses using Edit/Delete controls. Referenced participants cannot be deleted until their expense references are removed. Review automatic expense shares, net balances, settlement suggestions and expense charts. Mark payments paid or pending; this does not transfer money. Changes to trip data clear paid marks after confirmation. Export the settlement using CSV or PDF summary, then Print / Save PDF. If CSV download is blocked, use the copyable report. If browser storage is blocked, export before closing; data may be lost on refresh. Browser storage is local to a browser and file origin; existing data from older files may not automatically migrate.

TESTING: node test_logic.cjs runs 19 logic checks, including 500 generated scenarios. Python test_app.py requires Playwright and Chromium. TRIPSPLIT_EMBEDDED=1 runs the embedded-browser checks used here. 51 checks passed, including both new expense shortcuts, submission, settlement, mobile layouts, actual CSV download and PDF rendering. Direct Firefox and Safari testing, real storage persistence across reloads and the native print dialog were not verified. See test-results.txt and browser-test-results.txt.
