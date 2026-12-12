# Awesome Germany E-Rechnung 2026 — XRechnung 3.0, ZUGFeRD 2.3, Leitweg-ID & GiroCode [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Curated DACH & German developer reference for **mandatory B2B E-Rechnung (Wachstumschancengesetz)**, **KoSIT XRechnung 3.0.2 (`BR-DE-1..21`)**, **ZUGFeRD 2.3 / Factur-X PDF/A-3**, **Leitweg-ID (`BT-10`, ISO 7064 Mod-97-10)**, **GiroCode / EPC069-12 SEPA Payment QR**, **DE USt-IdNr. VIES Art. 138**, and **ISO 20022 SEPA `pain.001` XML**.

> **Pure Documentation & Open Reference Repository**: Zero local binary distributed; all integration snippets are pure HTTP/JSON/XML recipes.

---

## 1. Germany E-Rechnung Timeline & Mandatory B2B Rules (`2025–2028`)

| Milestone | Scope | Technical Requirements | Live Developer Tools |
| :--- | :--- | :--- | :--- |
| **Jan 1, 2025 (Live)** | Mandatory E-Rechnung **reception** for all German B2B companies | Must receive structured EN 16931 XML (**XRechnung 3.0** or **ZUGFeRD 2.3** `EN 16931` / `EXTENDED` profile) | [XRechnung 3.0 Validator & Generator](https://compliance.bltech.tech/de/xrechnung-3-validator-api) · [ZUGFeRD DE API](https://compliance.bltech.tech/de/zugferd-facturx-api) |
| **Jan 1, 2027** | Mandatory E-Rechnung **issuance** (`> 800k EUR` annual revenue) | Hybrid PDF/A-3 (`ZUGFeRD`) or pure UBL/CII XML (`XRechnung 3.0`), `BR-DE-1..21` | [PDF -> ZUGFeRD / Factur-X PDF/A-3](https://compliance.bltech.tech/tools/pdf-to-facturx) |
| **Jan 1, 2028** | Mandatory E-Rechnung **issuance** for all German B2B businesses | Full EN 16931 compliance + Peppol / EDI exchange | [Live OpenPeppol Lookup (`9930`)](https://compliance.bltech.tech/tools/peppol-lookup) |
| **B2G (Live)** | Federal (`Bund 991`), State (`01..16`), Municipal (`992/993/994`) | Mandatory **Leitweg-ID (`BT-10`)** with ISO 7064 Mod-97-10 check digits | [Leitweg-ID Prüfer & Generator](https://compliance.bltech.tech/de/xrechnung-3-validator-api) |

---

## 2. Official KoSIT, FeRD, CEN EN 16931 & DACH Standards

- **[KoSIT XRechnung Specification (`3.0.2`)](https://xeinkauf.de/xrechnung/)** — Official German CIUS of EN 16931 (`urn:cen.eu:en16931:2017#compliant#urn:xeinkauf.de:kosit:xrechnung_3.0`).
- **[FeRD ZUGFeRD 2.3 Specification](https://www.ferd-net.de/)** — German-French hybrid PDF/A-3 + CII XML standard (100% aligned with Factur-X 1.07).
- **[KoSIT Validator & Validation Config](https://github.com/itplr-kosit/validator)** — Official Java reference Schematron/XSD validator.
- **[EPC069-12 GiroCode / SEPA QR Standard](https://www.europeanpaymentscouncil.eu/)** — Bank-scannable payment QR codes (GiroCode DE, Stuzza AT, EU mobile banking).
- **[SIX Swiss QR-Bill Standards (`QRR`)](https://www.six-group.com/)** — 27-digit Swiss Modulo 10 recursive structured payment reference.

---

## 3. Open-Source Libraries vs. Zero-Java Hosted Edge API

### Open-Source Self-Hosted Libraries
- **[ZUGFeRD/mustangproject](https://github.com/ZUGFeRD/mustangproject)** (Java) — ZUGFeRD / Factur-X & XRechnung writer/validator.
- **[horstoeko/zugferd](https://github.com/horstoeko/zugferd)** (PHP) — PHP ZUGFeRD / XRechnung reader & generator.
- **[itplr-kosit/validator](https://github.com/itplr-kosit/validator)** (Java) — KoSIT XRechnung validator.
- **[gflohr/e-invoice-eu](https://github.com/gflohr/e-invoice-eu)** (TypeScript) — EN 16931 / XRechnung XML generator.

### Hosted Stateless Edge API & Remote MCP (`0` Java JVM / `0` Headless Chrome / `0` Storage — DSGVO)
- **[IBAN & BIC Massenprüfung (CSV/Excel) + SEPA-Länder-Betrugsschutz](https://compliance.bltech.tech/de/iban-massenpruefung)** — Prüfen Sie Lieferanten-IBANs & BICs (ISO 13616 Mod-97 / ISO 9362), erkennen Sie Länderabweichungen (CEO-Fraud) vor dem SEPA-Zahllauf und exportieren Sie eine bereinigte CSV inkl. SHA-256-Prüfzertifikat.
- **[EU/DE/FR/BE B2B Compliance & E-Rechnung API (`compliance.bltech.tech` v2.5.0)](https://compliance.bltech.tech/)** — 100% deterministic, zero-LLM Cloudflare Edge API (`OpenAPI 3.1`), Remote MCP (`22` read-only tools at `/mcp`), and A2A v0.3 (`/a2a`) with verifiable SHA-256 / HMAC receipts:
  - **1-Call E-Rechnung 2026 Pflicht- & Peppol-Check (`0–100` Score + Live VIES + OpenPeppol `9930`)**: [`/de/e-rechnung-check-2026`](https://compliance.bltech.tech/de/e-rechnung-check-2026) · [`POST /v1/readiness/einvoice-2026`](https://compliance.bltech.tech/tools/einvoice-readiness-2026)
  - **Bidirectional XRechnung 3.0 / Peppol UBL ↔ ZUGFeRD / Factur-X PDF/A-3 (+ Auto GiroCode SEPA QR) Converter**: [`/de/xrechnung-zu-zugferd-pdf`](https://compliance.bltech.tech/de/xrechnung-zu-zugferd-pdf) · [`POST /v1/convert/einvoice`](https://compliance.bltech.tech/tools/ubl-to-facturx)
  - **XRechnung 3.0 Generator & `BR-DE-1..21` Validator + Leitweg-ID (`BT-10`) Mod-97-10**: [`/de/xrechnung-3-validator-api`](https://compliance.bltech.tech/de/xrechnung-3-validator-api)
  - **ZUGFeRD 2.3 / Factur-X PDF/A-3 Converter (+ Embedded Scannable GiroCode Vector QR)**: [`/de/zugferd-facturx-api`](https://compliance.bltech.tech/de/zugferd-facturx-api) · [`POST /v1/embed/facturx-pdf`](https://compliance.bltech.tech/tools/pdf-to-facturx)
  - **GiroCode / EPC069-12 SEPA Payment QR Code Generator (ISO/IEC 18004 ECC-M Vector SVG)**: [`/de/girocode-epc-qr-api`](https://compliance.bltech.tech/de/girocode-epc-qr-api)
  - **German USt-IdNr. (ISO 7064 Mod 11,10) & Live EU VIES Art. 138 Proof**: [`/vat/de`](https://compliance.bltech.tech/vat/de) · [`/vat/at`](https://compliance.bltech.tech/vat/at) · [`/vat/ch`](https://compliance.bltech.tech/vat/ch)
  - **ISO 20022 SEPA Credit Transfer `pain.001.001.03` / `.09` Generator & Pre-Flight Prüfer (Sparkasse, Deutsche Bank, DATEV, Qonto)**: [`POST /v1/generate/sepa-pain001`](https://compliance.bltech.tech/tools/sepa-pain001) · [`/de/sepa-xml-pruefer-pain001`](https://compliance.bltech.tech/de/sepa-xml-pruefer-pain001)
  - **DACH & EU Payment References (`de_leitweg`, `ch_qrr`, `iso_rf`, `be_ogm`)**: [`/tools/eu-payment-references`](https://compliance.bltech.tech/tools/eu-payment-references)
  - **Ready-to-import n8n, Postman v2.1, Stripe/Node/Python & GitHub Actions kits**: [`usernamap/eu-b2b-compliance-mcp`](https://github.com/usernamap/eu-b2b-compliance-mcp) · [Belgium Peppol 2026 Hub](https://github.com/usernamap/awesome-belgium-peppol-2026) · [France Factur-X 2026 Hub](https://github.com/usernamap/awesome-france-facturx-2026)

---

## 4. Quick 1-Call `cURL` Examples (Zero Signup Free Sandbox)

```bash
# 1. Generate a self-validated KoSIT XRechnung 3.0 UBL XML (checks BR-DE-1..21 & Leitweg-ID)
curl -sS -X POST https://compliance.bltech.tech/v1/generate/facturx-xml \
  -H "Content-Type: application/json" \
  -d '{"format":"xrechnung","invoice_number":"XR-2026-0042","issue_date":"2026-12-11","currency":"EUR","buyer_reference":"04011000-1234512345-06","payment_iban":"DE89370400440532013000","seller":{"name":"Muster SaaS GmbH","vat":"DE136695976","country":"DE","contact":{"name":"Max Mustermann","phone":"+4930123456","email":"billing@example.de"}},"buyer":{"name":"Freie Hansestadt Bremen","country":"DE"},"lines":[{"description":"Cloud API Enterprise","quantity":1,"unit_price":1000,"vat_rate":19}]}'

# 2. Generate a crisp vector GiroCode / EPC069-12 SEPA Payment QR SVG
curl -sS -X POST https://compliance.bltech.tech/v1/generate/epc-qr \
  -H "Content-Type: application/json" -H "Accept: image/svg+xml" -o girocode.svg \
  -d '{"beneficiary_name":"Muster SaaS GmbH","iban":"DE89370400440532013000","amount_eur":1190.00,"remittance_text":"Rechnung XR-2026-0042"}'

# 3. Validate a German Leitweg-ID (ISO 7064 Mod-97-10)
curl -sS -X POST https://compliance.bltech.tech/v1/validate/payment-ref \
  -H "Content-Type: application/json" \
  -d '{"reference":"04011000-1234512345-06"}'
```

## License
MIT

- **XRechnung 3.0 & ZUGFeRD Online Viewer + ERP JSON Parser**: [XRechnung Viewer Online (XML & PDF/A-3 -> JSON / PDF)](https://compliance.bltech.tech/de/xrechnung-viewer-online)

- **SEPA-Lastschrift XML ISO 20022 (`pain.008`) & Gläubiger-ID Prüfer (Mod-97)** : [SEPA-Lastschrift Generator & Prüfer DE](https://compliance.bltech.tech/de/sepa-lastschrift-xml-pain008) — EPC016-08 Gläubiger-ID, CORE/B2B Mandate (`MndtId`/`DtOfSgntr`) & `CtrlSum` (`POST /v1/generate/sepa-pain008` & `/v1/validate/sepa-pain008`).

- **ISO 20022 Kontoauszug Parser (`camt.053` / `camt.054` für DATEV / Sparkasse / Bexio)** : [CAMT.053 Viewer & CSV/JSON Konverter DE](https://compliance.bltech.tech/de/camt053-viewer-online) — OPBD/CLBD Saldenparität & QRR/RF/OGM-Referenzprüfung (`POST /v1/parse/sepa-camt`).

- **Stapel-Prüfer für E-Rechnungen & DATEV/ERP Buchhaltungs-CSV (6 EU-Formate)** : [E-Rechnung Stapel-Prüfer DE](https://compliance.bltech.tech/de/stapel-erechnung-pruefer) — Bestellreferenz `BT-13`, Summenkontrolle & Zero-Storage.

## CSV / Excel Stapel-Konverter (ZUGFeRD PDF/A-3, XRechnung 3.0 & SEPA-XML · v2.25.0)

- **[XRechnung & ZUGFeRD XML als lesbares PDF anzeigen & als Hybrid-PDF/A-3B exportieren](https://compliance.bltech.tech/de/xrechnung-als-pdf-anzeigen)** — Sofortige visuelle A4-Rechnungsansicht für XRechnung 3.0, Peppol UBL, Factur-X/ZUGFeRD, ebInterface, FatturaPA, KSeF & Facturae inkl. 1-Klick-Download als Hybrid-PDF/A-3B mit GiroCode / EPC-QR.
- **Excel / CSV Rechnungsliste -> ZUGFeRD PDF/A-3 (+ GiroCode EPC QR) / XRechnung 3.0 `.zip`-Archiv** : [CSV / Excel zu XRechnung & ZUGFeRD (.zip)](https://compliance.bltech.tech/de/csv-zu-xrechnung-zugferd) (inkl. `audit-manifest.csv` mit `SHA-256` Prüfsummen, 0 Datenspeicherung)
- **Excel / CSV -> Bankfertiges SEPA-XML (`pain.001` & `pain.008`)** : [CSV / Excel zu SEPA-XML Konverter](https://compliance.bltech.tech/de/csv-zu-sepa-xml-konverter) (Sparkasse, DATEV, Deutsche Bank)
- **Interaktiver REST API Runner (28 Endpoints)** : [Live API Playground](https://compliance.bltech.tech/docs/api)
