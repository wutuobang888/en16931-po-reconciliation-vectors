# EN 16931 Mixed E-Invoice & Purchase Order Reconciliation Test Vectors

A clean, **100% synthetic (MIT-licensed)** test dataset for verifying European e-invoice batch parsers and Purchase Order (PO) reconciliation workflows across **UBL 2.1 (Peppol BIS 3.0)**, **UN/CEFACT CII (XRechnung / ZUGFeRD / Factur-X)**, **hybrid PDF/A-3 attachments**, and **plain PDF rejections**.

> All supplier names, invoice numbers, and amounts in this repository are fictitious and safe to commit, share, or use in automated CI tests.

## Why This Dataset Exists

Most open e-invoice test packs verify XML syntax or Schematron compliance for a *single* invoice. Real accounts-payable and procurement teams hit harder failure modes when reconciling a *folder* of mixed invoices against a Purchase Order register (`Orders.csv`):

1. **Cross-format partial over-billing (`+€15.00`)**: `Nordlicht-1060.xml` (UBL, `€60.00`) and `Nordlicht-1055.pdf` (hybrid PDF containing embedded CII `factur-x.xml`, `€55.00`) each appear valid under `PO-1042` (`€100.00` remaining balance), yet together over-bill the order by **`€15.00`**.
2. **Exact duplicate exclusion**: `Nordlicht-copy.xml` is byte-identical to `Nordlicht-1060.xml` and must be flagged without double-counting toward the PO total.
3. **Conflicting invoice revisions**: `Kern-330.xml` (`€40.00`) and `Kern-330-revision.xml` (`€48.00`) share supplier + invoice ID `KR-330` with different totals.
4. **BT-10 vs. BT-13 confusion**: `Alba-7003.xml` carries a buyer routing reference (`BT-10 = DE-807`) but omits the purchase order number (`BT-13`). A reconciler must flag missing `BT-13` rather than treating `BT-10` as a PO number.
5. **Credit note direction & missing BT-132**: `Delft-C09.xml` (UBL `CreditNote`, TypeCode `381`, `€9.50`) has header `BT-13 = PO-226` without line reference `BT-132`.
6. **Non-structured PDF visibility**: `Paper-invoice.pdf` has no embedded XML and must stay traceable in the source log rather than disappearing silently.

## Files Included

| File | Format | Supplier | PO (`BT-13`) | Net (EUR) | Expected Outcome |
| :--- | :--- | :--- | :--- | ---: | :--- |
| `invoices/Nordlicht-1060.xml` | UBL 2.1 Invoice | Nordlicht GmbH | `PO-1042` | `60.00` | `OVER (+15.00)` with `Nordlicht-1055.pdf` |
| `invoices/Nordlicht-1055.pdf` | Hybrid PDF (`factur-x.xml` CII) | Nordlicht GmbH | `PO-1042` | `55.00` | `OVER (+15.00)` with `Nordlicht-1060.xml` |
| `invoices/Nordlicht-copy.xml` | UBL 2.1 Invoice (exact copy) | Nordlicht GmbH | `PO-1042` | `60.00` | `DUPLICATE_BYTES` (excluded from sum) |
| `invoices/Morel-2048.xml` | UN/CEFACT CII | Atelier Morel | `PO-0871` | `84.00` | `MATCH` |
| `invoices/Alba-7003.xml` | UBL 2.1 Invoice | Alba Design | *(missing)* | `32.50` | `NO_PO` (`BT-10` present, `BT-13` missing) |
| `invoices/Kern-330.xml` | UBL 2.1 Invoice | Kern KG | `PO-903` | `40.00` | `CONFLICT` with `Kern-330-revision.xml` |
| `invoices/Kern-330-revision.xml` | UBL 2.1 Invoice | Kern KG | `PO-903` | `48.00` | `CONFLICT` with `Kern-330.xml` |
| `invoices/Delft-C09.xml` | UBL 2.1 CreditNote (`381`) | Delft BV | `PO-226` | `-9.50` | Credit note, header-only (`BT-132` absent) |
| `invoices/Paper-invoice.pdf` | Plain PDF (no XML) | — | — | — | `REJECTED` (listed on Sources sheet) |
| `Invoices.zip` | Flat ZIP archive | All 9 files above | — | — | Batch input archive |
| `Orders.csv` | Semicolon UTF-8 CSV | 3 open PO rows | `PO-1042`, `PO-0871`, `PO-226` | — | PO register input |
| `expected-reconciliation.json` | JSON assertions | — | — | — | Machine-checkable ground truth |

## Try Reproducing in 60 Seconds (Offline in Your Browser)

These test vectors are maintained by **[InvoiceRivet](https://invoicerivet.com/)** — a 100% browser-local European e-invoice batch converter and PO reconciliation tool (0 bytes uploaded; verifiable in Airplane Mode).

1. Open [https://invoicerivet.com/tool](https://invoicerivet.com/tool) and wait for **Ready offline**.
2. Disconnect Wi-Fi / turn on Airplane Mode.
3. Drop `Invoices.zip` and `Orders.csv` (or click **Load sample batch**) to inspect the `+€15.00` over-billing delta across `Nordlicht-1060.xml` + `Nordlicht-1055.pdf`, duplicate handling, conflict isolation, and 5-sheet `.xlsx` export.

Related technical guides:
- [Match e-invoices to a PO CSV register](https://invoicerivet.com/match-invoices-to-purchase-orders)
- [BT-10 vs. BT-13 vs. BT-132 field reference](https://invoicerivet.com/guides/bt-10-bt-13-bt-132)
- [XRechnung to Excel](https://invoicerivet.com/xrechnung-to-excel) · [ZUGFeRD 2.6 to Excel](https://invoicerivet.com/zugferd-to-excel) · [Factur-X to Excel](https://invoicerivet.com/factur-x-to-excel) · [Peppol UBL to Excel](https://invoicerivet.com/peppol-ubl-to-excel)
