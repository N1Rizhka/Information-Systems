# SAP Practice Report 2 — Numbers & Screenshots to Recover

Your three-digit number from Practice 5 materials is **212** (`DXTR1212`, `STBN-9-212`, `EPAD1212`, etc.).  
SAP account is almost certainly **learn-212** (confirm on your login).

You do **not** need to redo whole practices. Only open the **display** apps below, write the number, and take **2 screenshots per module**.

---

## Cover page (also needed)

| Field | What to write |
|---|---|
| Full name | ________________ |
| Student number | ________________ |
| SAP account | learn-____ (likely **learn-212**) |

---

## 1) SD — Sales and Distribution

**Key number needed:** Sales order number

### Exact steps (like Practice 4 Step 3 style)

**Task:** Find and display your sales order for The Bike Zone  
**App:** `List Sales Orders` (or `Manage Sales Orders`)

1. Open the Fiori app **List Sales Orders**.
2. In **Sold-To Party**, press **F4**. Search with `*212` (or your customer name **Bike Zone**) and select your customer.
3. In **Customer Reference**, enter **212**.
4. Click **Go**.
5. In the result list, open your sales document (double-click the **Sales document** number).
6. **Write down the Sales Order number:** `______________`

### Screenshots to take (2)

| # | What | How |
|---|---|---|
| SD-1 | Sales order overview | From the sales order you just opened, screenshot the header so the **sales order number** is visible. |
| SD-2 | Document flow (required example in the brief) | Open app **Material Documents Overview**. Enter Plant **MI00**, Materials **DXTR1212** and **PRTR1212**, Posting Date **01.10.2016** to **today**. Execute. Click the Deluxe Touring Bike row, then open **Document Flow**. Screenshot that document-flow screen. |

---

## 2) MM — Materials Management

**Key number needed:** Purchase order number

### Exact steps

**Task:** Find and display your Chain Lock purchase order  
**App:** `My Purchasing Document Items`

1. Open **My Purchasing Document Items**.
2. In **Search**, enter `*212`.
3. Click **Go**.
4. Scroll to your supplier (**Mid-West Supply**) / material **CHLK1212** (Chain Lock).
5. Open the purchase order.
6. **Write down the Purchase Order number:** `______________` (usually starts with `45…`)

### Screenshots to take (2)

| # | What | How |
|---|---|---|
| MM-1 | Display purchase order | Screenshot the PO display with the **PO number** visible. |
| MM-2 | Purchase order history (required example) | Still in that PO (or reopen via the same app), open the **PO History** / history view and screenshot goods receipts + invoices linked to the PO. |

---

## 3) PP — Production Planning

**Key number needed:** Production order number

### Exact steps (this is the Practice 3 Step 12 finder)

**Task:** Display production order status  
**App:** `Display Production Order`

1. Open **Display Production Order**.
2. In the **Order** field, press **F4** (search).
3. Open tab **Production Orders by Material and Routing**.
4. Enter Material **DXTR3212** (red Deluxe Touring Bike).
5. Press Enter, then double-click the result row.
6. Click **Continue** / Enter so the order opens.
7. **Write down the Production Order number:** `______________`

### Screenshots to take (2)

| # | What | How |
|---|---|---|
| PP-1 | Production order status (required example) | On the order header, screenshot status fields (REL / PCNF / DLV etc.). |
| PP-2 | Costs on the order | Menu: **More → Goto → Costs → Analysis**. Screenshot the cost analysis. |

---

## 4) FI — Financial Accounting

FI has no sales/purchase/production order. Record these instead:

| Item | Expected for ### = 212 | Your actual value |
|---|---|---|
| Bank G/L account | **102125** | `________` |
| Reconciliation G/L | **112125** | `________` |
| Rent expense G/L | **752125** | `________` |
| Vendor (Cardinal Properties) | search `*212` | `________` |
| Transfer-of-funds journal entry # | from Step 5/6 | `________` |
| Rent invoice document # | from Step 7 | `________` |

### Exact steps — recover journal entry (Practice 4 Step 6)

**App:** `Manage Journal Entries`

1. Open **Manage Journal Entries**.
2. Company Code **US00**.
3. Set **Journal Entry Date** to the date you posted the transfer (if unsure, use a wide range).
4. Click **Go**.
5. Sort by **User Name** ascending and find your entries.
6. Open your **Transfer of Funds** journal entry.
7. **Write down the Journal Entry / document number:** `______________`

### Exact steps — G/L balances screenshot (Practice 4 Step 8 — required example)

**App:** `Display G/L Account Balances`

1. Open **Display G/L Account Balances**.
2. Ledger **0L**, Company Code **US00** (Global Bike Inc.), G/L Account **752125**.
3. Fiscal year = current year used in class, Controlling Area **NA00**.
4. Execute / Go.
5. Screenshot the balances screen (**FI-1**).

### Second FI screenshot

| # | What | How |
|---|---|---|
| FI-2 | Supplier balances or financial statement | App **Display Supplier Balances**: Supplier = your Cardinal vendor (`*212`), Company Code **US00**. **Or** app **Display Financial Statement** and expand your bank/expense accounts. |

---

## 5) WM — Warehouse Management (already in your notes)

You already have these from `INFORMATION SYSTEMs.docx` — no recovery needed unless you want cleaner screenshots:

| Key number | Value you already noted |
|---|---|
| Transfer Order (WM I) | **0000004162** |
| Transfer Order EPAD1212 | **0000004163** |
| Stock Transport Order | **4500000133** |
| Material document (GI) | **4900010403** |
| Material document (GR) | **5000000251** |
| Transfer Order confirmed (WM II) | **0000004184** |
| Outbound Delivery (WM III) | **80000161** |

### Screenshots to take/reuse (2)

| # | What | Suggested |
|---|---|---|
| WM-1 | Bin status report (required example) | You already have bin screenshots (e.g. `STBN-9-212`). |
| WM-2 | Transfer order display/confirm | Re-open app **Display Transfer Order** / confirm screen for **0000004162** or **0000004184** if you want a clearer TO number shot. |

---

## 6) HCM — Human Capital Management

There is **no HCM practice file in this repository**. Requirements still list HCM.

- If your course assigned HCM: recover **Personnel number** and take 2 screens (e.g. employee master + organizational assignment).
- If HCM was not assigned: say so in the report (or ask your instructor) and skip that section.

---

## Send back to finish the PDF

Reply with:

1. Cover fields: **name**, **student number**, confirm **learn-212**
2. Filled numbers for SD / MM / PP / FI (and HCM if any)
3. The 2 screenshots per module (SD, MM, PP, FI; WM optional if current ones are fine)

Then the 8–10 page PDF report can be completed with your real document numbers and screenshots.
