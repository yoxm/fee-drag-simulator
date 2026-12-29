# Fee Drag Simulator

Open `index.html` directly in a browser, or use the [published simulator](https://yoxm.github.io/fee-drag-simulator/). For a local copy from the hosted page, choose **Save offline copy** and reopen the downloaded HTML file. GitHub Pages can serve this single file as its root `index.html`.

**Download CSV** exports year 1 through 40, or through the selected year if it exceeds 40. **Download Audit JSON** includes the input assumptions, SPIVA benchmark, selected horizon and full annual series. **Print audit sheet** uses the current displayed results. Exports are generated locally. The masthead counts HTTP(S) resource entries initiated by the document after navigation. The HTML document navigation is outside that counter. Connection, form and object loads are restricted by the embedded CSP.

The model divides the nominal gross return less annual percentage charges by 12 and applies it to the opening monthly balance. The contribution is added at month end. The plan wrap applies to each lane. The turnover slider applies a scenario-specific tax drag to the fund and advisor lanes. A flat retainer is modeled as twelve equal withdrawals, capped at the available balance, with an optional annual increase. The annual crossover uses the initial retainer divided by the AUM rate. The audit distinguishes direct modeled fees, tax drag and foregone growth relative to a zero-fee path. Values are rounded for reporting after simulation.

The opening balance and rates are the episode's illustrative assumptions. The SPIVA card uses the Year-End 2025 U.S. Scorecard, Report 1a, physical PDF page 12. See `../assets/docs/` and `../assets/data_ground_truth.json` for the supplied evidence. Educational use only.

From the episode root, run `node tools_src/test_tool.mjs`.
