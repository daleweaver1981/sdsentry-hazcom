# SDSentry HazCom plugin for Claude

Look up the Safety Data Sheet (SDS) for a workplace chemical, and see whether the sheet is hosted by the manufacturer or is a third-party copy. Get a small or mid-sized workplace ready for OSHA Hazard Communication (HazCom, 29 CFR 1910.1200).

## What it includes

- **SDSentry MCP server** (`https://sdsentry.0xpi.com/mcp-sds`) with six free, read-only tools that need no sign-in:
  - `find_safety_data_sheet` looks up the SDS for one named product. It returns a link that opens the sheet in SDSentry's viewer, says whether the PDF is manufacturer-hosted or a third-party copy, and gives the manufacturer, CAS numbers, the revision date printed on the sheet and a confidence level. If it cannot identify the product reliably, it says so and does not substitute another product's sheet.
  - `find_sds_for_inventory` runs the same lookup for a list of up to 10 products and returns one row per product. A product it could not finish within the call's time limit, or after the free per-minute lookup limit, is listed as not looked up yet, so you can send it again.
  - `search_sds` returns up to 5 matching sheets by product or manufacturer name.
  - `ghs_pictogram` explains a GHS pictogram (GHS01 to GHS09): what it means and the hazard classes it covers.
  - `hazcom_2024_deadlines` lists the compliance dates of OSHA's 2024 HazCom update, as extended by 91 FR 1695 (January 15, 2026).
  - `check_hazcom_readiness` explains the employer dates (as necessary by 20 Nov 2026 for substances and by 19 May 2028 for mixtures) and the four things a facility needs: current SDSs, GHS labels, a written program and documented training.
- **Account tools** on the same server (four more, read-only). They need a personal SDSentry access token, which the account owner creates in SDSentry (Admin, AI assistants), and an account on a free trial or a paid plan:
  - `list_my_chemicals` lists the chemicals in your own SDSentry inventory, with location, whether an SDS is on file, the revision date recorded and a link to each sheet.
  - `sheets_due_for_review` lists sheets in your inventory that need attention: changed at their SDS link, not reviewed in the last 365 days, possibly not naming the product, or missing.
  - `hazards_for_chemical` returns the Section 2 hazards printed on the SDS on file for one of your products.
  - `ppe_for_chemical` returns the Section 8 PPE and exposure-control lines printed on the SDS on file for one of your products.
- **Prompts** (MCP prompts on the same server): `find-sds` (look up one chemical's SDS, with its host and printed revision date) and `hazcom-readiness` (check what your facility needs before the 2026 and 2028 dates, with a free self-audit).
- **Skills**
  - `sds-lookup` teaches Claude to fetch the real SDS before answering hazard, PPE, storage, first-aid or spill questions, and never to substitute another product's sheet.
  - `hazcom-readiness` walks an employer through a gap check, builds a chemical inventory with SDS links, and drafts a written HazCom program and a training sign-in sheet.

## Example prompts

- "Find the SDS for Clorox disinfecting wipes and tell me what PPE my cleaners need."
- "We're a 6-person dental office. Are we ready for OSHA HazCom?"
- "Here are the 12 chemicals in our shop. Build me a chemical inventory with SDS links and a written HazCom program."

## Notes

Always confirm that a sheet matches the exact product and revision you have on site. The guidance is general and is not a legal determination.

SDSentry (https://sdsentry.0xpi.com/) is SDS and HazCom management software from 0xpi (Dale Weaver, sole proprietor). The plugin and the six public tools are free and need no account; the four account tools need an SDSentry account and access token, as described above.

## Promotion in results

Some tool results include promotion of SDSentry's own paid service. The results of `find_safety_data_sheet`, `find_sds_for_inventory` and `check_hazcom_readiness`, and a `search_sds` reply that finds no sheet, include a line that offers SDSentry's online SDS binder: save up to 5 chemicals free, or start a 7-day trial with no card; keeping it after day 8 costs $24 per location per month, only if you add PayPal. Results also carry a "Provided free by SDSentry" credit line and links to SDSentry pages (sheet viewer, SDS search, HazCom self-audit). Other results, including `search_sds`, not-found replies and suggested next steps, link to free SDSentry pages (SDS search, GHS label maker, self-audit) on the same site that sells the paid plans.

Links to SDSentry carry UTM tags (`utm_source=mcp`) so SDSentry can count visits that come from this plugin. There are no third-party affiliate links. Links to OSHA, the Federal Register, PubChem and other government or standards sources are citations and go direct.

Support: https://sdsentry.0xpi.com/ · Privacy: https://sdsentry.0xpi.com/privacy.html

## License

MIT
