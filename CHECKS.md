# Check records

Each row: the page we opened, when (UTC), how, and what we saw. Opened signed out with a plain HTTP client; files on vendor pages were not downloaded and their download steps were not tested.

| Page | Opened (UTC) | Result | Page title seen |
|---|---|---|---|
| https://cbic-gst.gov.in/ | 2026-11-27 12:01 | HTTP 200 | CBIC, Government of India :: Home |
| https://gstcouncil.gov.in/ | 2026-11-27 12:01 | HTTP 200 | Home page \| Goods & Services Tax Council |
| https://janaushadhi.gov.in/ | 2026-11-27 12:01 | HTTP 200 | JANAUSHADHI |
| https://busy.in/invoice-format/pharmacies | 2026-11-27 12:01 | HTTP 200 | Pharmacy Bill Format: Free Download in Word, Excel & PDF |
| https://mybillbook.in/blog/medical-invoice-template/ | 2026-11-27 12:01 | HTTP 200 | Download Free Medical Bill Format (Word, Excel, PDF) |
| https://vyaparapp.in/invoice-formats/gst | 2026-11-27 12:01 | HTTP 200 | Free GST Invoice Format Download \| Excel, Word & PDF \| Vyapar |
| https://nesayo.com/tools/expiry-date-decoder | 2026-11-27 12:01 | HTTP 200 | What Does EXP 08/2026 Mean? Free Medicine Expiry Date Decoder |
| https://nesayo.com/tools/schedule-h1-checker | 2026-11-27 12:01 | HTTP 200 | Schedule H1 Checker — Is This Medicine Schedule H, H1 or X? \| Free Tool |
| https://nesayo.com/tools/schedule-h1-register-format | 2026-11-27 12:01 | HTTP 200 | Schedule H1 Register Format — Free Excel & PDF-Ready Template (Rule 65) |
| https://nesayo.com/tools/pharmacy-stock-register-format | 2026-11-27 12:01 | HTTP 200 | Pharmacy Stock Register Format — Free Batch-Wise Excel Template (Rule 65) |
| https://github.com/NesayoHQ/pharmacy-register-templates/releases/tag/v2026.11 | 2026-11-27 12:04 | page HTTP 200; API https://api.github.com/repos/NesayoHQ/pharmacy-register-templates/releases/tags/v2026.11 HTTP 200: release public, 6 files attached | Release v2026.11 |
| https://github.com/NesayoHQ/pharmacy-expiry-return-worksheet | 2026-11-27 12:04 | page HTTP 200; API https://api.github.com/repos/NesayoHQ/pharmacy-expiry-return-worksheet/contents/ HTTP 200: repository public; files LICENSE, README.md, expiry_return_worksheet_hi_en.xlsx | pharmacy-expiry-return-worksheet |

Not tested: whether each vendor file downloads without a form, whether our tools give correct results for every input, and whether any page changes after these dates.
