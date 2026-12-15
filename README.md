# Australian SMB AI Automation Benchmark and Playbook (2026)

> **National Research Hub & Journalist Press Kit (December 2026):** Explore all **12 live Australian AI benchmarks**, **611 readable Australian organisation audits** (from 824 checked URLs), **24 ATO GST/ABN invoice fixtures**, and **official ABS 8165.0 demography across 2,814,778 active Australian businesses** in one reproducible portal at **[theaiconsultancy.com.au/research/](https://theaiconsultancy.com.au/research/)**. Permanent CERN Zenodo Concept DOI (always latest): [10.5281/zenodo.25075440](https://doi.org/10.5281/zenodo.25075440) (latest v2.3.0: [zenodo.org/records/25176250](https://zenodo.org/records/25176250)).

Open **CC-BY-4.0** machine-readable CSV/JSON reference tables (Datasets 01 to 18), codebook, and operational playbook for Australian small and medium businesses (5 to 199 staff) and sector leaders evaluating AI workflow automation, readiness, Privacy Act 1988 / APP 1.7 to 1.9 compliance, and vendor selection as of December 2026.

Zero personal data, zero client-identifiable records, and zero invented survey statistics. Every figure is either cited directly from an official Australian public source (ABS, Federal Register of Legislation, OAIC, Department of Industry, Science and Resources, ATO) or explicitly labelled as a `modelled_planning_assumption`.

- **Crown-Jewel National Research Hub (12 Live Benchmarks, 611 AU Orgs, Press Kit):** [theaiconsultancy.com.au/research/](https://theaiconsultancy.com.au/research/)
- **Interactive Australian Calculators & Overview:** [theaiconsultancy.com.au](https://theaiconsultancy.com.au/) ([AI ROI Calculator](https://theaiconsultancy.com.au/#calculator))
- **Official MCP Registry Server (Zero-Dependency MIT):** [`au-compliance-mcp`](https://www.npmjs.com/package/au-compliance-mcp) (`io.github.jeremy665/au-compliance-mcp` on [registry.modelcontextprotocol.io](https://registry.modelcontextprotocol.io/v0/servers?search=au-compliance-mcp) | [GitHub](https://github.com/jeremy665/au-compliance-mcp) | [DOI 10.5281/zenodo.25175629](https://doi.org/10.5281/zenodo.25175629))
- **11 Companion Open-Source MIT CLI & MCP Packages (npm):** [`au-ai-roi-estimator`](https://www.npmjs.com/package/au-ai-roi-estimator), [`au-gst-invoice-validator`](https://www.npmjs.com/package/au-gst-invoice-validator), [`au-app-adm-checker`](https://www.npmjs.com/package/au-app-adm-checker), [`au-ai-agency-tco`](https://www.npmjs.com/package/au-ai-agency-tco), [`au-health-ndis-ai-privacy`](https://www.npmjs.com/package/au-health-ndis-ai-privacy), [`au-legal-accounting-ai-audit`](https://www.npmjs.com/package/au-legal-accounting-ai-audit), [`au-construction-ai-estimator`](https://www.npmjs.com/package/au-construction-ai-estimator), [`au-compliance-mcp`](https://www.npmjs.com/package/au-compliance-mcp), [`au-supply-chain-ai-validator`](https://www.npmjs.com/package/au-supply-chain-ai-validator), [`au-wholesale-order-validator`](https://www.npmjs.com/package/au-wholesale-order-validator), and [`au-state-ai-benchmark`](https://www.npmjs.com/package/au-state-ai-benchmark).

---

## Contents and Codebook

### 1. `datasets/01-au-smb-candidate-workflows-by-sector.csv`
12 representative SMB workflows across Australian sectors (Wholesale & Distribution, Finance/AP, Construction & Trades, E-Commerce & Retail, Accounting & Bookkeeping, Commercial Legal, Allied Health & NDIS, HR, B2B Software, Property & Strata).

- **Columns:** `workflow_id`, `au_sector`, `workflow_name`, `typical_input_format`, `typical_au_stack`, `recommended_architecture`, `modelled_weekly_hours_low`, `modelled_weekly_hours_high`, `modelled_exception_rate_pct_low`, `modelled_exception_rate_pct_high`, `human_approval_gate`, `figure_basis`, `reference_guide`.
- **Important label:** All weekly hour bands and exception rate ranges carry `figure_basis = modelled_planning_assumption`. Replace with a real 5-day time log before funding a build.

### 2. `datasets/02-au-smb-readiness-checklist-and-scoring.csv`
6 operational and governance readiness dimensions scored `0` (Gap), `1` (Partial), or `2` (Ready) for a 12-point total (aligned with `scoreAutomationReadiness()` in [`au-ai-roi-estimator`](https://www.npmjs.com/package/au-ai-roi-estimator) and [AI Strategy & Readiness](https://theaiconsultancy.com.au/ai-strategy-and-readiness/)).

- **Columns:** `dimension_id`, `dimension_name`, `max_points`, `score_0_gap`, `score_1_partial`, `score_2_ready`, `required_evidence`, `failure_mode_if_skipped`, `remediation_action_weeks_1_to_2`, `cli_flag_in_npm_package`, `reference_guide`.

### 3. `datasets/03-au-privacy-act-1988-app-and-pola-2024-control-map.csv`
10 statutory and policy governance controls current as of December 2026, covering:
- **Privacy and Other Legislation Amendment Act 2024 (Cth)** (Act No. 128, 2024, `C2024A00128`):
  - **Schedule 1, Part 15 (APP 1.7, 1.8, 1.9 and s 13K(1)(b)(iia))**, commencing **10 December 2026**, establishing mandatory privacy policy disclosures for automated or substantially assisted decisions using personal information that could reasonably be expected to significantly affect an individual's rights or interests.
  - **Schedule 1, Part 5 (APP 11.3)**, commenced **11 December 2024**, clarifying that reasonable security steps include technical and organisational measures.
- **Privacy Act 1988 (Cth)** APP 1, APP 3, APP 5, APP 6, APP 8, APP 11, and OAIC guidance on commercially available AI products (21 October 2024).
- **National AI Centre (DISR)** *Guidance for AI Adoption* (October 2025, six voluntary essential practices AI6) and the Australian Government *National AI Plan* (2 December 2025, relying on existing laws and voluntary guidance rather than economy-wide mandatory guardrails).
- **Columns:** `control_id`, `legal_or_policy_source`, `provision_or_practice`, `commencement_or_status`, `applies_to_au_smb`, `plain_english_obligation`, `engineering_and_operational_control`, `official_source_url`, `reference_guide`.

### 4. `datasets/04-au-business-size-context-abs-2026.csv`
Official Australian business population counts by employment size band at **30 June 2026** from the Australian Bureau of Statistics (ABS):
- **Source:** ABS *Counts of Australian Businesses, including Entries and Exits, July 2022 - June 2026* (released 18 August 2026), [abs.gov.au](https://www.abs.gov.au/statistics/economy/business-indicators/counts-australian-businesses-including-entries-and-exits/jul2022-jun2026).
- **Key verified counts:** 2,814,778 actively trading businesses total (996,203 employing; 1,818,575 non-employing; 689,600 with 1 to 4 employees; 232,912 with 5 to 19 employees; 68,325 with 20 to 199 employees; 5,366 with 200+ employees).
- **Columns:** `employment_size_band`, `abs_businesses_30_jun_2026`, `share_of_all_businesses_pct`, `share_of_employing_businesses_pct`, `yoy_change_2025_26_pct`, `yoy_net_change_count`, `abs_size_classification`, `abs_source_release`, `abs_source_url`, `modelled_automation_buy_vs_build_note`, `planning_note_basis`.
- **Important label:** Numeric business counts and year-on-year changes are verified official ABS figures; the right-hand `modelled_automation_buy_vs_build_note` column is explicitly flagged as `modelled_planning_assumption`.

### 5. `datasets/05-au-ai-agency-evaluation-rubric.csv`
Vendor-neutral 8-criterion procurement rubric (weighted to 100%) for Australian SMBs assessing AI automation agencies and engineering consultancies before signing a statement of work.

- **Columns:** `criterion_id`, `criterion_name`, `weight_pct`, `score_0_red_flag`, `score_1_partial`, `score_2_verified`, `contract_clause_to_verify`, `due_diligence_question`, `reference_guide`.

### 6. `PLAYBOOK.md`
Plain-English Australian SMB AI Automation Playbook (2026) tying together the ABS business-size data, build-vs-buy rules, deterministic-first architecture matrix, 6-point readiness check, December 2026 APP 1.7 to 1.9 compliance rules, and 6-week pilot sequence.

---

## Related Resources and Archives

- **Interactive Australian AI Consultancy Tools:**
  - **[Australian National AI Research Hub & Journalist Press Kit (12 Benchmarks, 611 AU Orgs, ABS 8165.0)](https://theaiconsultancy.com.au/research/)**
  - [Australian AI Consultancy Overview & ROI Calculator](https://theaiconsultancy.com.au/)
  - [AI Automation Agency vs Engineering Guide](https://theaiconsultancy.com.au/ai-automation-agency-australia/)
  - [AI Consulting for Small Business Australia](https://theaiconsultancy.com.au/ai-consulting-small-business-australia/)
  - [AI Governance Australia (Privacy Act 1988 & APP Controls)](https://theaiconsultancy.com.au/ai-governance-australia/)
  - [Choosing an AI Consulting Firm in Australia](https://theaiconsultancy.com.au/ai-consulting-firm/)
  - [AI Consulting Cost & Scope Planner](https://theaiconsultancy.com.au/ai-consulting-cost-australia/)
  - [Xero & ERP AI Integration Readiness Guide](https://theaiconsultancy.com.au/xero-erp-ai-integration-australia/)
  - [AI Strategy & 6-Point Readiness Checklist](https://theaiconsultancy.com.au/ai-strategy-and-readiness/)
- **Companion Open-Source MIT CLI & MCP Packages (11 Live Packages on npm):**
  1. [`au-ai-roi-estimator`](https://www.npmjs.com/package/au-ai-roi-estimator) ([GitHub](https://github.com/jeremy665/au-ai-roi-estimator)) - 46-week AUD ROI & 6-point readiness scorer
  2. [`au-gst-invoice-validator`](https://www.npmjs.com/package/au-gst-invoice-validator) ([GitHub](https://github.com/jeremy665/au-gst-invoice-validator)) - ATO Mod-89 ABN & Xero/MYOB/Cin7 GST gate
  3. [`au-app-adm-checker`](https://www.npmjs.com/package/au-app-adm-checker) ([GitHub](https://github.com/jeremy665/au-app-adm-checker)) - Privacy Act APP 1.7-1.9 ADM disclosure screener
  4. [`au-ai-agency-tco`](https://www.npmjs.com/package/au-ai-agency-tco) ([GitHub](https://github.com/jeremy665/au-ai-agency-tco)) - 3-year agency TCO & exit lock-in modeller
  5. [`au-health-ndis-ai-privacy`](https://www.npmjs.com/package/au-health-ndis-ai-privacy) ([GitHub](https://github.com/jeremy665/au-health-ndis-ai-privacy)) - NDIS & Healthcare Privacy Act APP 3/8/1.7 & TGA SaMD boundary screener
  6. [`au-legal-accounting-ai-audit`](https://www.npmjs.com/package/au-legal-accounting-ai-audit) ([GitHub](https://github.com/jeremy665/au-legal-accounting-ai-audit)) - AU Legal, Accounting & AFSL APES 110, TPB & Legal Privilege AI audit CLI
  7. [`au-construction-ai-estimator`](https://www.npmjs.com/package/au-construction-ai-estimator) ([GitHub](https://github.com/jeremy665/au-construction-ai-estimator)) - AU Construction, Civil & Trades quoting, 2% supplier drift & ABN/licence gate CLI
  8. [`au-compliance-mcp`](https://www.npmjs.com/package/au-compliance-mcp) ([GitHub](https://github.com/jeremy665/au-compliance-mcp) | [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=au-compliance-mcp) | [RTD](https://au-compliance-mcp.readthedocs.io/en/latest/) | [DOI 10.5281/zenodo.25175629](https://doi.org/10.5281/zenodo.25175629)) - Official zero-dependency Australian Compliance & ATO GST MCP server
  9. [`au-supply-chain-ai-validator`](https://www.npmjs.com/package/au-supply-chain-ai-validator) ([GitHub](https://github.com/jeremy665/au-supply-chain-ai-validator) | [RTD](https://au-supply-chain-ai-validator.readthedocs.io/en/latest/) | [DOI 10.5281/zenodo.25175687](https://doi.org/10.5281/zenodo.25175687)) - AU Freight, 3PL & Mining/METS HVNL CoR, FIFO offline & rate variance CLI
  10. [`au-wholesale-order-validator`](https://www.npmjs.com/package/au-wholesale-order-validator) ([GitHub](https://github.com/jeremy665/au-wholesale-order-validator) | [RTD](https://au-wholesale-order-validator.readthedocs.io/en/latest/) | [DOI 10.5281/zenodo.25177093](https://doi.org/10.5281/zenodo.25177093)) - AU B2B Wholesale, Foodservice & E-Com order re-keying ROI, mixed-GST & catch-weight PO exception gate CLI
  11. [`au-state-ai-benchmark`](https://www.npmjs.com/package/au-state-ai-benchmark) ([GitHub](https://github.com/jeremy665/au-state-ai-benchmark) | [RTD](https://au-state-ai-benchmark.readthedocs.io/en/latest/) | [DOI 10.5281/zenodo.25177108](https://doi.org/10.5281/zenodo.25177108)) - Official ABS 8165.0 8-state AI adoption, 7-study 376-org governance synthesis & 1-click citations CLI
- **Permanent Dataset Archive (CC-BY-4.0):** Concept DOI [10.5281/zenodo.25075440](https://doi.org/10.5281/zenodo.25075440) (latest v2.3.0: [zenodo.org/records/25176250](https://zenodo.org/records/25176250)) | [Read the Docs](https://au-smb-ai-automation-benchmark-2026.readthedocs.io/en/latest/) | [GitLab Mirror](https://gitlab.com/jeremy411/au-smb-ai-automation-benchmark-2026)
- **Prior Companion Mid-Market Dataset (CC-BY-4.0):** [DOI 10.5281/zenodo.24810246](https://doi.org/10.5281/zenodo.24810246)

## Official Australian Sources Cited

- Australian Bureau of Statistics (ABS), *Counts of Australian Businesses, including Entries and Exits, July 2022 - June 2026* (released 18 August 2026): https://www.abs.gov.au/statistics/economy/business-indicators/counts-australian-businesses-including-entries-and-exits/jul2022-jun2026
- *Privacy and Other Legislation Amendment Act 2024* (Cth), Act No. 128 of 2024 (Schedule 1, Part 5 APP 11.3; Schedule 1, Part 15 APP 1.7 to 1.9 commencing 10 December 2026): https://www.legislation.gov.au/C2024A00128/asmade/text
- *Privacy Act 1988* (Cth): https://www.legislation.gov.au/C2004A03712/latest/text
- National AI Centre (DISR), *Guidance for AI Adoption* (October 2025): https://www.industry.gov.au/publications/guidance-for-ai-adoption
- Australian Government, *National AI Plan* (2 December 2025): https://www.industry.gov.au/publications/national-ai-plan
- Australian Taxation Office (ATO), *Super guarantee* (12% rate for 2025-26 and 2026-27): https://www.ato.gov.au/tax-rates-and-codes/key-superannuation-rates-and-thresholds/super-guarantee

## License

Creative Commons Attribution 4.0 International (**CC-BY-4.0**). Operational reference datasets and playbook only; not formal legal, accounting, or financial advice.

## v1.1.0 Empirical Benchmarks (13 December 2026)

Three additional CC-BY-4.0 open benchmark files published on 13 December 2026:

- `datasets/06-au-app-1-7-adm-44-policy-study-2026-12-13.csv`: Observational scan of 44 publicly readable Australian privacy policies three days after Privacy Act APP 1.7 to 1.9 commencement (61% overall; Finance 100% vs Retail 38%). Companion interactive checker: https://theaiconsultancy.com.au/app-1-7-adm-compliance-checker-australia/
- `datasets/07-au-xero-myob-cin7-24-case-gst-benchmark-2026-12-13.json`: Reproducible 24-fixture synthetic Australian Xero, MYOB, and Cin7 invoice & PO test suite (8% naive Total / 11 vs 42% standard OCR vs 100% deterministic AU gate). Companion browser validator: https://theaiconsultancy.com.au/xero-myob-cin7-ai-invoice-gst-benchmark-australia/
- `datasets/08-au-accounting-erp-39-site-guardrail-scan-2026-12-13.csv`: Observational scan of 39 readable Australian accounting, ERP/Cin7 partner, and AP automation public homepages (74% promote AI/automation vs 18% citing approval or variance gates).

## v1.2.0 Empirical Benchmark & Companion MIT Validator (14 December 2026)

- `datasets/09-au-ai-agency-52-site-tco-transparency-study-2026-12-14.json`: Observational static-HTML scan of 52 readable Australian AI automation agencies, engineering studios, and cloud consultancies (62 URLs checked): 87% pitch AI/automation, 56% of SMB agencies name Zapier/Make/n8n/GoHighLevel, yet only 4% (2/52) explicitly commit to client source-code/IP ownership and only 12% (6/52) cite the Australian Privacy Act or zero-data-retention terms on their public homepage. Companion interactive 3-year TCO calculator: https://theaiconsultancy.com.au/ai-automation-agency-tco-lockin-benchmark-australia/
- Companion MIT npm CLI/library for Dataset 07: [`au-gst-invoice-validator`](https://www.npmjs.com/package/au-gst-invoice-validator) ([GitHub](https://github.com/jeremy665/au-gst-invoice-validator) | [Docs](https://jeremy665.github.io/au-gst-invoice-validator/)).

## v1.3.0 Australian NDIS & Healthcare AI Privacy Benchmark (14 December 2026)

- `datasets/10-au-health-ndis-privacy-ai-study-2026-12-14.json`: Body-only static-HTML scan of 58 unique, readable public Australian healthcare, allied health, NDIS provider, hospital/diagnostics, telehealth, health fund, and practice software privacy policies (75 checked, 4 days after APP 1.7 to 1.9 commenced): 98% (57/58) cite the Privacy Act/APPs and 72% (42/58) mention AI or ADM (50% ADM), yet 0% (0/58) cite APP 1.7 or APP 1.8 by clause number, only 12% (7/58, all software vendors) state an explicit zero-model-training commitment, and only 22% (4/18) of NDIS & allied health providers include an ADM clause despite 61% mentioning AI tools. Companion interactive risk checker & policy builder: https://theaiconsultancy.com.au/ndis-healthcare-ai-privacy-benchmark-australia/

## v1.4.0 Australian Law & Accounting Firm AI Confidentiality, APES 110 & Privilege Benchmark (14 December 2026)

- `datasets/11-au-legal-accounting-ai-confidentiality-study-2026-12-14.json`: Body-only static-HTML scan of 58 unique, readable public Australian national law firm, mid-tier/NewLaw firm, accounting/tax/advisory firm, and legal/accounting practice software privacy policies (75 checked, 4 days after APP 1.7 to 1.9 commenced): 83% (48/58) cite the Privacy Act/APPs, 84% (49/58) cite APP 8 overseas disclosure (57% naming countries), and 66% (38/58) mention AI or ADM (47% ADM), yet 0% (0/58) cite APP 1.7 or APP 1.8 by clause number, only 22% (13/58) cite legal professional privilege, APES 110, or TPB confidentiality duties publicly, only 9% (5/58: HWL Ebsworth, LegalVision, BlueRock, Standard Ledger, Ignition) state an explicit zero-AI-training commitment, and only 5% (3/58: HWL Ebsworth, LegalVision, Class) commit to Australian onshore hosting. Companion interactive confidentiality checker & engagement letter clause builder: https://theaiconsultancy.com.au/legal-accounting-ai-confidentiality-benchmark-australia/

## v1.5.0 Australian Construction, Civil & Trades AI Tender, Quoting & Job-Management Benchmark (14 December 2026)

- `datasets/12-au-construction-trades-ai-quoting-study-2026-12-14.json`: Body-only static-HTML scan of 59 unique, readable public Australian trade job-management & estimating platforms, construction tech & compliance vendors, Tier-1/mid-tier AU commercial & civil contractors, and trade supply/plant-hire distributors (73 checked on 14 December 2026): 36% (21/59) overall and 71% (20/28) of trade/construction software platforms pitch AI or workflow automation, 25% (15/59) overall (69% of trade software) cite Xero/MYOB/ERP sync, and 32% (19/59) overall (68% of software) cite margin/variation control, yet only 10% (6/59; 21% of software: AroFlo, Ascora, NextMinute, Felix, Payapps, Varicon) state a human sign-off or approval gate publicly and only 7% (4/59; 14% of software: FieldInsight, Donesafe, Rapid Global, Varicon) publish AU data hosting, ISO 27001, or encryption posture on their homepage. Companion interactive quoting & margin-leakage benchmark: https://theaiconsultancy.com.au/construction-trades-ai-quoting-benchmark-australia/

## v1.6.0 Australian Supply Chain, Freight & Mining AI ERP, Docket & CoR Benchmark (14 December 2026)

- `datasets/13-au-supply-chain-mining-ai-erp-study-2026-12-14.json`: Body-only static-HTML scan of 54 unique, readable public Australian freight/3PL/transport operators (17 readable), mining & METS contractors (19 readable), and ERP/WMS/mine-tech software vendors (18 readable; 73 checked on 14 December 2026, 19 excluded): 26% (14/54) overall and 72% (13/18) of ERP/WMS/mine-tech software platforms market AI or automation vs only 3% (1/36: Toll Group) of readable freight and mining operators (0/19 mining/METS), 15% (8/54; 44% of software vs 0/36 operators) cite EDI/API/ERP integration, 15% (8/54) cite Chain of Responsibility, traceability, or safety exception controls (only 1/17 freight: Linfox; 2/19 mining: Rio Tinto, SRK Consulting), 31% (17/54) highlight remote/regional operations, tracking, or POD, and only 6% (3/54: CartonCloud, WiseTech Global, CargoWise) publish cybersecurity or ISO 27001 / SOC 2 posture on their homepage. Companion interactive ERP, FIFO & CoR guardrail benchmark: https://theaiconsultancy.com.au/supply-chain-mining-ai-erp-benchmark-australia/

## v1.7.0 Australian Wholesale, Foodservice & E-Commerce AI Order Entry & Re-Keying Benchmark (14 December 2026)

- `datasets/14-au-wholesale-ecommerce-ai-order-study-2026-12-14.json`: Body-only static-HTML scan of 51 unique, readable public Australian B2B trade & industrial wholesalers (25 readable), foodservice & hospitality distributors (12 readable), and retail, e-commerce & B2B order-tech platforms (14 readable; 75 checked on 14 December 2026, 24 excluded for HTTP 403/WAF blocks, fetch failures, or thin JS shells): 12% (6/51) overall mention AI or automated ordering (0% across all 25 readable B2B trade wholesalers vs 25% of foodservice and 21% of retail/order-tech), 6% (3/51: FoodByUs, Aligent, Shippit) cite B2B EDI/ERP integration, 20% (10/51) cite live pricing, stock, or trade credit, 4% (2/51: Reward Hospitality, Campbells Wholesale) cite GST/ABN/tax-invoice or approval workflows, 31% (16/51) highlight Australian warehouse or branch fulfilment, and only 4% (2/51: Aligent PCI DSS v4.0 / AI LLM security, Shippit SOC 2) publish cybersecurity or Privacy Act posture on their homepage. Companion interactive order-entry & re-keying benchmark calculator: https://theaiconsultancy.com.au/wholesale-ecommerce-ai-order-benchmark-australia/

## v2.0.0 Flagship Australian State-by-State AI Adoption, Business Demography (ABS 8165.0) & 7-Study (376-Org) Governance Benchmark (14 December 2026)

- `datasets/15-au-state-ai-adoption-abs-8165-study-2026-12-14.json`: National synthesis combining live-parsed official ABS 8165.0 *Counts of Australian Businesses, including Entries and Exits (July 2022 - June 2026, released 18 August 2026)* across all 8 Australian states and territories (2,814,778 actively trading businesses total, +3.1% YoY, +85,130 net, 61.9% 4-year survival: NSW 942,658 [33.5%, +2.8%, 62.0%], VIC 773,986 [27.5%, +2.6%, 60.1%], QLD 543,277 [19.3%, +3.7%, 62.3%], WA 278,520 [9.9%, +4.6% fastest growth, 63.6%], SA 174,310 [6.2%, +3.3%, 64.6%], TAS 45,094 [1.6%, +1.9%, 65.0% highest survival], ACT 37,785 [1.3%, +2.1%, 59.7%], NT 17,440 [0.6%, +3.8%, 61.8%], plus 1,708 Other Territories/Unknown), all 8 state/territory public-sector AI governance frameworks, and the 7-study December 2026 empirical synthesis of 376 unique, readable Australian organisations (503 URLs checked: 160 readable privacy policies showing 52% ADM mentions vs 1% [1/160] explicit APP 1.7-1.9 citations; 164 readable operating-industry homepages showing 25% AI/auto vs 5% [9/164] AU privacy/cybersecurity posture). Companion flagship interactive state-by-state readiness & citation benchmark tool: https://theaiconsultancy.com.au/australia-state-ai-adoption-benchmark-2026/

## v2.1.0 Australian Real Estate, Strata & Property Management AI Governance & Trust-Accounting Benchmark (14 December 2026)

- `datasets/16-au-property-realestate-ai-privacy-study-2026-12-14.json`: Reproducible body-only two-surface static-HTML scan (homepage + linked HTML privacy policy) of 66 unique, readable Australian property organisations out of 88 checked on 14 December 2026 (22 excluded for WAF/bot blocks or thin/missing HTML policies): Residential Agencies & Networks (23 readable / 30 checked), Strata & Commercial Property Managers (21 / 30), and PropTech, Trust Accounting & Tenant-Screening Platforms (22 / 28). Across all 66 readable sites, 48% (32/66) reference AI or automation and 88% (58/66) cite the Privacy Act 1988 or APP 8, yet only 36% (24/66) mention automated decision-making, only 1 of 66 (Toop+Toop, `toop.com.au`) explicitly cites Privacy Act APP 1.7-1.9, 42% (28/66) cite trust-accounting or tenancy compliance, only 15% (10/66: 9% residential, 5% strata/commercial, 32% PropTech) state zero-AI-training or tenant-data guards, and only 12% (8/66: 9% residential, 5% strata/commercial, 23% PropTech) publish a human approval gate. Top audited transparency leaders: Rex Software (6/6), Woodards (6/6), Snug (5/6), Tapi (5/6), Netstrata (5/6), Kolmeo (5/6), and Fletchers Real Estate (5/6). Companion interactive property AI governance & trust-accounting readiness checker: https://theaiconsultancy.com.au/real-estate-strata-ai-privacy-benchmark-australia/

## v2.2.0 Australian Retail, Hospitality & Franchise AI Rostering, Award Payroll & Privacy Benchmark (14 December 2026)

- `datasets/17-au-retail-hospitality-payroll-ai-study-2026-12-14.json`: Reproducible body-only two-surface static-HTML scan (homepage + linked HTML privacy policy) of 69 unique, readable Australian retail, hospitality, QSR, and workforce/POS organisations out of 90 checked on 14 December 2026 (21 excluded for WAF/bot blocks, thin JS shells, duplicate shared group policies, or missing HTML privacy policies): AU Hospitality, QSR, Hotel & Venue Groups (25 readable / 31 checked), AU Retail & Franchise Groups (23 / 31), and AU Rostering, Award Payroll & POS Platforms (21 / 28). Across all 69 readable sites, 57% (39/69) reference AI or automated rostering/decisioning and 86% (59/69) cite the Privacy Act 1988 or APP 8, yet only 19% (13/69: 0% hospitality venues, 4% retail/franchises, 57% workforce/POS) reference Modern Award or Fair Work compliance, 43% (30/69) mention automated decision-making broadly while only 1 of 69 (Employment Hero, `employmenthero.com`) explicitly cites Privacy Act APP 1.7-1.9, only 12% (8/69: 4% hospitality, 4% retail, 29% workforce/POS) state biometric, zero-AI-training, or ISO/SOC data guards, and only 13% (9/69: 12% hospitality, 9% retail, 19% workforce/POS) publish a human approval or oversight gate. Top audited transparency leaders: Employment Hero (6/6, sole explicit APP 1.7-1.9 hit), Yellow Canary (5/6), Crust Gourmet Pizza (4/6), Temple & Webster (4/6), and Dayforce AU (4/6). Companion interactive retail, hospitality & award-payroll AI readiness checker: https://theaiconsultancy.com.au/retail-hospitality-payroll-ai-benchmark-australia/

## v2.3.0 Australian Universities, TAFE & RTO AI Governance, ASQA/TEQSA & Student Privacy Benchmark (14 December 2026)

- `datasets/18-au-education-rto-ai-governance-study-2026-12-14.json`: Reproducible body-only two-surface static-HTML scan (homepage + linked HTML privacy policy) of 61 unique, readable Australian education organisations out of 93 checked on 14 December 2026 (32 excluded for WAF/bot blocks, missing/404 privacy policies, thin JS shells, or fetch errors): AU Universities (18 readable / 36 checked), AU TAFE Institutes & Major RTOs (21 / 29), and AU EdTech, RTO SMS & LMS Platforms (22 / 28). Across all 61 readable sites, 80% (49/61) cite the Privacy Act 1988, state privacy laws, or APP 8, 38% (23/61) cite AI or generative AI governance, 30% (18/61) cite TEQSA, ASQA, USI, AVETMISS, or CRICOS compliance, and 23% (14/61) mention automated decision-making, yet 0% of readable Australian universities (0/18) and 0% of TAFEs & RTOs (0/21) publish a student data sovereignty or zero-AI-training guard compared with 55% (12/22) of EdTech/LMS platforms, and only 10% (6/61) publish a human assessment or automated-decision oversight gate. Top audited transparency leaders: Bendigo Kangan Institute (5/6), SkilTrak (5/6), VETtrak / ReadyTech (4/6), 3P Learning (4/6), and Kaplan Professional (4/6). Companion interactive education, TAFE & RTO AI governance readiness checker: https://theaiconsultancy.com.au/education-tafe-rto-ai-governance-benchmark-australia/

### Additional December 2026 MIT CLI Packages (#12 to #14)

- **[`au-property-ai-benchmark`](https://www.npmjs.com/package/au-property-ai-benchmark)** (MIT, Zenodo DOI `10.5281/zenodo.25178519`, [Read the Docs](https://au-property-ai-benchmark.readthedocs.io/en/latest/)) - Real Estate, Strata & PropTech AI governance CLI ([interactive benchmark](https://theaiconsultancy.com.au/real-estate-strata-ai-privacy-benchmark-australia/))
- **[`au-retail-payroll-ai-benchmark`](https://www.npmjs.com/package/au-retail-payroll-ai-benchmark)** (MIT, Zenodo DOI `10.5281/zenodo.25178566`, [Read the Docs](https://au-retail-payroll-ai-benchmark.readthedocs.io/en/latest/)) - Retail, Hospitality & Award Payroll AI governance CLI ([interactive benchmark](https://theaiconsultancy.com.au/retail-hospitality-payroll-ai-benchmark-australia/))
- **[`au-education-rto-ai-benchmark`](https://www.npmjs.com/package/au-education-rto-ai-benchmark)** (MIT, Zenodo DOI `10.5281/zenodo.25178573`, [Read the Docs](https://au-education-rto-ai-benchmark.readthedocs.io/en/latest/)) - Universities, TAFE & RTO AI governance CLI ([interactive benchmark](https://theaiconsultancy.com.au/education-tafe-rto-ai-governance-benchmark-australia/))

## v2.4.1 Day-5 Post-10-December APP 1.7-1.9 Privacy Policy Re-Scan (15 December 2026)

- `datasets/19-au-app-1-7-adm-day5-tracker-2026-12-15.json`: Day-5 static-HTML parity re-scan of the identical 70 major Australian privacy policy URLs (44 readable baseline from 13 Dec 2026; zero CAPTCHA bypass, verbatim snippet verified): across the 43 matched baseline policies still publicly readable via static HTTP GET on 15 December 2026 (SEEK returned HTTP 403), **0 of 17** organisations without an observed ADM clause on 13 Dec added ADM wording by Day 5, and **0 of 42** added an explicit APP 1.7-1.9 citation (still 1/43 = 2%, Finder Australia). Across all **47 readable public policies** on 15 Dec (adding 4 newly readable policies: Transurban dated 4 Dec 2026 clause 8.3, REST Super explicit ADM definition, Bendigo Bank, and Alinta Energy), **28 of 47 (60%)** include observed ADM wording, **19 of 47 (40%)** have no observed ADM clause in their main public HTML policy, and only **1 of 47 (2%)** explicitly cites APP 1.7-1.9. Strictly observational: absence of public wording does not allege statutory non-compliance. Live interactive tracker & clause builder: https://theaiconsultancy.com.au/app-1-7-adm-compliance-checker-australia/
