# Power BI build guide: Supply Chain KPI & Inventory Analysis

The dashboard reads the raw tables in `supply_chain_data.xlsx` and recalculates the SQL logic in DAX. The numbers match `results/*.csv`, and slicers (month, product family, customer country, component category) work across every page. If you regenerate the data and click **Refresh**, the whole dashboard updates.

Files in this folder:

| File | Use |
|---|---|
| `measures.dax` | All calculated tables, columns and measures. Paste them in order. |
| `supply_chain_theme.json` | Colours that match your matplotlib charts (A blue, B orange, C green) |
| `POWERBI_GUIDE.md` | This guide |

Allow about 1.5–2 hours for the first build.

---

## Step 1: Load the data (Power Query)

1. **Home → Get data → Excel workbook** → `supply_chain_data.xlsx`
2. Tick these 8 sheets: `products`, `components`, `bom`, `customers`, `vendors`, `sales_orders`, `purchase_orders`, `po_lines`. Skip `README`.
3. Click **Transform data** and check the column types:

| Table | Columns | Type |
|---|---|---|
| all | `*_id` | Text |
| sales_orders | `order_date`, `requested_ship_date`, `actual_ship_date` | **Date** (not Date/Time) |
| po_lines | `promised_date`, `received_date` | **Date** |
| purchase_orders | `po_date` | **Date** |
| sales_orders, bom, po_lines | `quantity`, `ordered_qty`, `delivered_qty` | Whole number |
| sales_orders, components, po_lines, products | `unit_price`, `unit_cost`, `list_price` | Fixed decimal (currency) |

4. **Close & Apply**

## Step 2: Theme

**View → Themes → Browse for themes** → `supply_chain_theme.json`

## Step 3: Relationships (Model view)

Turn off auto-detected relationships, then create these (all **one-to-many, single direction**):

```
Date[Date]                  1 ──▶ *  sales_orders[order_date]
products[product_id]        1 ──▶ *  sales_orders[product_id]
customers[customer_id]      1 ──▶ *  sales_orders[customer_id]
products[product_id]        1 ──▶ *  bom[product_id]
components[component_id]    1 ──▶ *  bom[component_id]
components[component_id]    1 ──▶ *  po_lines[component_id]
purchase_orders[po_id]      1 ──▶ *  po_lines[po_id]
vendors[vendor_id]          1 ──▶ *  purchase_orders[vendor_id]
```

`bom` is the bridge between products and components, the same role it plays in the SQL join. (Create the `Date` table in Step 4 first, then add its relationship.)

## Step 4: DAX

Open `measures.dax` and paste the sections **in order**, because later columns depend on earlier ones:

1. `Date` and `_Measures` tables
2. products columns: Units Sold → Revenue → Revenue Rank → Cumulative Revenue → Cumulative % → ABC Class
3. bom column: Component Demand
4. components columns: Consumed Qty → Received Qty → Net Stock → Net Stock Value → Consumption Ratio → Movement Status → Status Order
5. All measures, created in `_Measures`

Then set the sorting (Column tools → **Sort by column**):
- `products[product_id]` sorted by `Revenue Rank`. This puts the Pareto x-axis in revenue order.
- `components[Movement Status]` sorted by `Status Order`
- `Date[Month]` sorted by `Month No`

Hide helper columns from report view: `Revenue Rank`, `Status Order`, `Cumulative Revenue`, and `_Measures[Value]`.

> **By design:** ABC class and movement status are calculated columns based on the full year, the same as the SQL. Slicers change the totals and charts but do not reclassify items.

---

## Step 5: Build the pages

Use a canvas size of 16:9. Put a slicer row across the top of each page, with KPI cards under it and the charts below them.

### Page 1: Revenue overview

| Visual | Fields | Settings |
|---|---|---|
| Slicers (×3) | `Date[Month]`, `products[product_family]`, `customers[country]` | Style: Dropdown |
| Card | `Total Revenue` | Display units: Millions → €5.62M |
| Card | `Orders` | 1,200 |
| Card | `Top 2 Revenue Share` | Subtitle: "P040 + P012" → 43.7% |
| Card | `A-Class Revenue Share` | Subtitle: "from 9 A-class products" |
| **Clustered bar chart**: Top 15 products | Y: `products[product_id]`, X: `Total Revenue` | Filters pane → product_id → **Top N = 15 by Total Revenue**. Bars → Color → fx → Field value → `ABC Color`. Data labels on. |
| Line chart: monthly revenue | X: `Date[Month]`, Y: `Total Revenue` | Markers on |
| Clustered bar chart | Y: `products[product_family]`, X: `Total Revenue` | Sorted descending |

### Page 2: Pareto & ABC

| Visual | Fields | Settings |
|---|---|---|
| **Line and clustered column chart**: Pareto | X: `products[product_id]`<br>Column y: `Total Revenue`<br>Line y: `Pareto Cumulative %`, `Line 80%`, `Line 95%` | X-axis type: **Categorical**, sorted by product_id ascending (which follows rank).<br>Columns → Color → fx → Field value → `ABC Color`.<br>Lines: `Line 80%` and `Line 95%` dashed, grey, no markers.<br>Secondary Y-axis range 0–1. |
| Table: ABC summary | `products[ABC Class]`, `Product Count`, `Product Share`, `Total Revenue`, `Revenue Share`, `Planning Treatment` | Totals on |
| Card ×3 | `Product Count`, filtered to A, B and C on the visual | Or use one **Multi-row card** with ABC Class |

### Page 3: Component inventory

| Visual | Fields | Settings |
|---|---|---|
| Slicers | `components[category]`, `components[Movement Status]` | |
| Card | `Excess Stock Value` | €1.55M total leftover |
| Card | `Slow-Moving Value` + `Slow-Moving Value Share` | €870k, 56% |
| Card | `Fast-Moving Components` | 15, subtitle "stockout risk" |
| Card | `Components To Check` | 3, red callout (Callout value → fx → rule > 0 = #E34948) |
| Clustered bar chart: Components by status | Y: `Movement Status`, X: `Component Count` | Color fx → `Status Color` |
| Clustered bar chart: Stock value left over | Y: `Movement Status`, X: `Excess Stock Value` | Color fx → `Status Color`; tooltip: `Excess Stock Share` |
| Stacked bar chart | Y: `components[category]`, X: `Excess Stock Value`, Legend: `Movement Status` | Shows which categories hold the excess. Cables and Packaging lead. |
| Scatter chart (optional) | X: `Received Qty` (Sum), Y: `Consumed Qty` (Sum), Values: `component_id`, Legend: `Movement Status` | Log scale on both axes. Points far below the diagonal are over-bought. |
| Table: Component detail | component_id, component_name, category, Received Qty, Consumed Qty, Consumption Ratio, Net Stock Value, Movement Status | Sort by Net Stock Value desc; Net Stock Value → **Data bars** |

### Page 4 (optional): Delivery performance

The README lists this as a next step, and the date columns are already in the data.

| Visual | Fields |
|---|---|
| Cards | `Customer On-Time Ship %`, `Supplier On-Time %`, `Supplier In-Full %`, `Supplier OTIF %`, `Avg Receipt Delay (days)` |
| Clustered bar chart | Y: `vendors[vendor_name]`, X: `Supplier OTIF %` |
| Line chart | X: `Date[Month]`, Y: `Customer On-Time Ship %` |
| Table | vendor_name, country, standard_lead_time_days, Supplier On-Time %, Avg Receipt Delay (days) |

---

## Step 6: Check your numbers

When nothing is filtered, the dashboard should show these values. They match the SQL output.

| Check | Expected |
|---|---|
| Total Revenue | €5,615,954 |
| ABC: products / revenue share | A 9 / 80.1% · B 16 / 15.1% · C 15 / 4.8% |
| Top product | P040, €1,315,987 (23.4%) |
| Movement status counts | Slow 17 · Normal 25 · Fast 15 · Shortage 2 · No receipts 1 |
| Excess stock value | Slow €869,789 · Normal €484,042 · Fast €193,213 |
| Customer on-time ship % | 53.7% |
| Supplier on-time / in-full / OTIF | 43.0% / 66.1% / 27.8% |

If **ABC** counts are wrong, check that `unit_price` is a decimal type and that every product row has its Revenue filled in. If **status** counts are wrong, check that the `Component Demand` column exists on `bom` before you create `Consumed Qty`.

---

## Step 7: Publish to the repo

1. Save as `powerbi/supply_chain_dashboard.pbix`
2. Export each page as PNG (**File → Export → Export to PDF**, or take screenshots) to `screenshots/powerbi_*.png`
3. In README, move "Power BI dashboard" from *Next steps* into a new section with the page screenshots.
