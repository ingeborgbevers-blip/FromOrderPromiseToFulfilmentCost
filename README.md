# From Order Promise to Fulfilment Cost

![Delivered on time. But at what cost?](StraightLine_Delivered_On_Time.jpg)

## Overview

This project explores the connection between stock availability, customer promises, shipment performance and the cost of fulfilling an order.

Using a purpose-built fictional dataset representing an industrial components distributor, the project follows the journey of a customer order from the moment Sales confirms a promised ship date to the operational and financial outcome.

The analysis was developed around three questions:

* What could Sales reasonably see when an order was entered?
* What actually shipped by the promised date, and where could someone have intervened?
* How much contribution remained after freight, handling and service credits?

The project demonstrates a practical business intelligence workflow:

Structured Excel dataset → order-line analysis → stock and shipment reconciliation → Power BI reporting → executive case study and recommendations

The analysis is suitable for:

* SME manufacturing and distribution environments;
* stock availability, order allocation and fulfilment reporting;
* Sales, Purchasing, Goods In, Quality and Dispatch coordination;
* ERP / SAP Business One reporting demonstrations;
* Power BI portfolio work;
* and commercial performance and operational improvement discussions.

---

# The Problem

A promised ship date can appear achievable when the system shows enough stock on hand.

However, some of that stock may already be allocated to earlier orders or placed on quality hold. The promise may also depend on stock that has not yet arrived.

Even when an order ships in full and on time, the cost of fulfilling it may leave little or no contribution.

In the initial group of 32 order lines, the analysis identified:

* 23 lines covered by free stock at order entry;
* seven lines dependent on expected receipts;
* two lines already projected short;
* 25 lines shipped in full by the promised date;
* two lines only partially shipped by the promised date;
* and five lines with no dispatch by the promised date.

Both projected shortages missed their original promise. Two lines covered by free stock at entry also shipped late.

In a separate, later group of orders, sales less goods cost on dispatched units came to £1,502.03. After freight, handling and service credits, £1,054.54 remained.

One line shipped in full and on time but ended with a negative contribution.

This reflects an operational reporting challenge:

> A successful shipment does not necessarily mean the original promise was well informed, or that fulfilling it was commercially sustainable.

---

# The Approach

The project uses a structured, fictional Excel dataset designed to resemble information held across an ERP system.

## Data Structure

| Table | Grain | Main purpose |
| --- | --- | --- |
| Order_Lines | One row per order line | Order entry, promised date, quantities, prices, costs, cancellations, credits and calculated availability and performance fields |
| Shipments | One row per dispatch of an order line | Physical dispatch and posting timestamps, shipped quantity, freight and handling |
| Inventory_Events | One row per SKU event | Opening stock, allocations, receipts, holds, dispatches and other inventory movements |
| Purchase_Orders | One row per purchase order line | Expected receipts, actual receipt dates, posting times and received quantities |
| Products | One row per SKU | Product description, category, list price and standard unit cost |

The dataset also includes a Guide worksheet explaining the data relationships, calculation rules and observation cut-off.

Order Line ID is the main analytical key. SKU supports product and inventory analysis, while source identifiers connect relevant inventory events to order lines or purchase order lines.

The analysis was developed in three stages.

## Stage 1: Can We Promise the Order?

The first stage focuses on 20 orders containing 32 order lines entered between 1 and 4 December 2026.

It reconstructs the stock position using information available at the point of order entry:

* physical stock recorded on hand;
* stock on quality hold;
* allocations to earlier orders;
* free stock;
* and open purchase quantities expected by the promised ship date.

A line is classified as covered by free stock, dependent on an expected receipt or projected short.

The distinction matters because stock physically present in the warehouse is not necessarily available to a new customer order.

Actual receipt dates are not used retrospectively to determine what Sales could reasonably know at entry.

## Stage 2: What Shipped by the Promise Date?

The second stage returns to the same 32 order lines and compares the availability assessment at entry with actual dispatches.

The analysis distinguishes:

* shipment in full by the original promised date;
* partial shipment by the promised date;
* and no dispatch by the promised date.

It then traces purchase order receipts, stock holds and dispatch activity to identify where an exception became visible and which department could have acted first.

This separates risks already visible when a promise was made from exceptions that emerged later.

## Stage 3: What Did It Cost to Fulfil the Promise?

The final stage examines a separate group of order lines entered between 14 and 18 December 2026, with activity observed through 23 December.

The analysis compares sales less goods cost on dispatched units with contribution remaining after:

* freight costs;
* handling fees;
* and service credits.

It uses order-line exceptions to investigate the commercial effect of split shipments and cases in which shipping on time did not preserve a positive contribution.

The initial and later groups serve different analytical purposes and should not be combined as if they were the same set of orders.

---

# The Solution

The reporting environment uses a structured Excel dataset and Power BI to connect the information available at order entry with operational outcomes and fulfilment economics.

## Data and Calculation Layer

The workbook contains both source-style records and derived order-line fields.

Key calculation principles are:

* **Free stock at entry:** on-hand stock less stock on hold and earlier allocations, floored at zero.
* **Projected stock by the promise date:** the net stock position plus open purchase quantities expected by that date, using only information known at order entry.
* **Projected short quantity:** the amount of the order that cannot be covered by the projected stock position.
* **Shipped by promise:** quantity physically dispatched by the end of the original promised ship date.
* **Contribution after fulfilment:** sales on dispatched units less their goods cost, freight, handling and posted service credits.

Inventory events posted strictly before order entry are used for the entry-time view. Actual physical event dates and posting dates are retained separately so that operational activity is not confused with when the system reflected it.

Dispatch quantities and costs should be aggregated to Order Line ID before combining them with order-line totals. This prevents duplicated sales values or costs when an order line has more than one dispatch.

## Power BI Layer

The final report consists of an executive introduction, conclusions and recommendations, followed by three analytical pages:

1. Can we promise the order?
2. What shipped by the promise date?
3. What did it cost to fulfil the promise?

The presentation moves from the information available before a commitment is made to the operational outcome and finally the financial consequences.

---

# Dashboard Highlights

## Can We Promise the Order?

This page shows the number of order lines in each availability category at entry, together with a detailed exception table.

Seven order lines appeared covered when looking at physical stock on hand alone, but had insufficient free stock once earlier commitments and holds were considered.

The mounting bracket example, SO-2610-1, demonstrates the distinction:

* 46 units ordered;
* 76 units recorded on hand;
* 34 units already allocated;
* 42 units free;
* no purchase receipt expected by the promised date;
* four units projected short.

The next receipt was expected one day after the promised ship date.

The shortfall was therefore visible before Sales confirmed the original promise.

## What Shipped by the Promise Date?

This page compares the availability categories at order entry with actual shipment results.

| Availability at order entry | Order lines | In full by promise | Part shipped by promise | No dispatch by promise |
| --- | ---: | ---: | ---: | ---: |
| Covered by free stock | 23 | 21 | 0 | 2 |
| Dependent on expected receipts | 7 | 4 | 1 | 2 |
| Projected short | 2 | 0 | 1 | 1 |
| **Total** | **32** | **25** | **2** | **5** |

Purchase receipts and dispatch exceptions are used to trace where intervention was possible.

The distinction is deliberate: a stock availability check helps Sales make a more informed commitment, while monitoring outstanding lines helps operational teams respond when circumstances change.

## What Did It Cost to Fulfil the Promise?

This page examines contribution for the later group of orders.

| Contribution measure | GBP |
| --- | ---: |
| Sales less goods cost on dispatched units | £1,502.03 |
| Freight costs | −£308.03 |
| Handling fees | −£132.26 |
| Service credits | −£7.20 |
| **Contribution after fulfilment costs and credits** | **£1,054.54** |

Freight, handling and credits reduced the initial contribution by £447.49, or approximately 29.8%, leaving 70.2% of sales less goods cost.

The report highlights a line that shipped in two dispatches and another that shipped in full and on time despite a negative contribution after freight and handling.

These exceptions help distinguish shipment success from commercial performance.

---

# Key Findings

## 1. Stock on Hand Is Not the Same as Available Stock

The availability check identified nine order lines that were either dependent on incoming receipts or already projected short.

Both projected-short lines missed their original promised ship date.

The analysis shows why a stock-on-hand figure alone is not enough to support a customer commitment.

## 2. Expected Receipts Introduce a Dependency, Not a Guarantee

Of seven lines dependent on incoming receipts, four shipped in full by their promised date and three did not.

An expected supplier receipt can support a credible promise, but the dependency needs to remain visible after order entry.

A revised supplier date can change the viability of a promise before the customer is affected.

## 3. An Initial Stock Check Cannot Identify Every Future Exception

Five of the nine lines identified at entry missed their promise. However, two of the 23 lines originally covered by free stock also shipped late.

This demonstrates the need for both an entry-time availability check and an ongoing review of open orders.

The initial check supports the decision to promise. Dispatch monitoring supports delivery of that commitment.

## 4. Shipment Performance Does Not Explain the Full Commercial Outcome

In the later group of orders, freight, handling and service credits reduced sales less goods cost from £1,502.03 to £1,054.54.

Order line SO-2669-1 shipped all 17 units on time but generated a contribution of −£4.36 after freight and handling.

Order line SO-2663-2 shipped six of its 25 units by the promised date, with the remainder dispatched when incoming stock arrived. Its two dispatches incurred £18.15 in freight and handling.

These examples demonstrate why contribution and shipment performance should be viewed together.

## 5. The Timing and Ownership of Information Matter

A projected shortage at entry, a revised supplier date, a late receipt posting and a stock hold represent different opportunities for action.

The dataset can help identify when an exception became visible and which department was best placed to review it.

It cannot establish the complete reason for every late shipment. For example, the RF-25 exception requires further investigation despite the expected receipt arriving on time.

> The value of a warning depends on whether the right person receives it while there is still time to act.

---

# Operational Recommendations

## 1. Check Free Stock Before Confirming a Ship Date

Sales should distinguish physical stock from stock available to a new customer order.

The availability check should account for existing allocations, quality holds and expected receipts. If the promise depends on an incoming purchase order, flag that dependency at order-line level.

Where a shortage is already visible, discuss a split shipment or a more realistic date before confirming the commitment.

## 2. Keep Sales Informed When the Position Changes

Establish clear responsibility for communicating changes:

* Purchasing should flag revised supplier receipt dates as soon as they become known.
* Goods In should record physical arrivals and post receipts promptly.
* Quality should make holds visible to the teams relying on the affected stock.
* Dispatch should review lines still waiting to ship as their promised dates approach.
* Sales should use that information to agree realistic next steps with the customer.

The objective is to enable intervention before an exception becomes a missed promise.

## 3. Review Contribution Alongside Shipment Performance

Report freight, handling and service credits at order-line level.

Use split shipments and negative-contribution lines as investigation groups when reviewing shipping decisions, freight charges and commercial terms.

A decision to incur additional cost may be appropriate to protect a customer relationship. The important point is that the cost is visible and can be evaluated.

---

# Data Limitations

This case study uses a synthetic dataset for a fictional industrial components distributor. All December 2026 dates, customers, transactions, operational outcomes and financial amounts are simulated. They are not verified client results.

The analysis is subject to the following boundaries:

* The first two analytical pages cover orders entered 1–4 December; the third covers a different group entered 14–18 December.
* The observation cut-off is 24 December 2026 (exclusive), including activity through 23 December. Timestamps use UK local time.
* Shipment performance refers to physical dispatch by the original promised ship date, not delivery to the customer.
* Original promised quantities are retained in performance measurement, including subsequently cancelled quantities.
* The entry-time assessment uses information posted before entry, rather than assuming later information was already known.
* Contribution is based on dispatched units and the recorded goods cost, freight, handling and service credits. It excludes VAT and overhead, so it should not be interpreted as net profit or a complete profitability assessment.
* The analysis identifies patterns and opportunities for intervention. It does not establish every underlying cause, quantify the avoidable portion of costs or prove that a proposed intervention would have prevented the outcome.

These boundaries are important. The purpose of the case study is to demonstrate how operational data can support better questions and decisions, not to claim findings from an actual business.

---

# Demo

The supporting project materials are:

* the fictional source workbook, `StraightLine_December_2026_Order_Promises_Dataset.xlsx`;
* the final four-page Power BI case study PDF;
* and this README, which documents the approach, calculation principles, findings and recommendations.

Suggested walkthrough order:

1. Review the Guide worksheet in the source workbook.
2. Read the executive summary of the case study.
3. Review stock availability at order entry.
4. Compare the initial availability categories with shipment outcomes.
5. Trace the purchase receipt and dispatch exceptions.
6. Review the later order group's contribution after fulfilment.
7. Consider the recommendations and which teams would own the next actions.

---

# How to Run

## Requirements

* The Excel source workbook included with the project or dataset.
* Power BI Desktop for recreating or extending the analysis.
* Excel or another spreadsheet reader for inspecting the source records.
* A PDF reader for viewing the completed case study without Power BI.

## Steps

1. Download the project files from GitHub or Kaggle. For GitHub, use the repository download option or clone the repository.
2. Open `StraightLine_December_2026_Order_Promises_Dataset.xlsx` and review the Guide worksheet.
3. In Power BI Desktop, import the five data worksheets and set suitable types for identifiers, quantities, monetary values, dates and timestamps.
4. Use Order Lines as the starting grain. Connect Shipments by Order Line ID, and use SKU and source identifiers appropriately to investigate inventory and purchase order records. Avoid direct many-to-many joins that duplicate transactions.
5. Review or recreate the availability and shipment measures using the calculation rules described in the workbook.
6. Filter Orders by entry date to 1–4 December 2026 for the availability and shipment analyses.
7. For the fulfilment-cost analysis, use orders entered 14–18 December and include activity through 23 December.
8. Build the availability category comparison, dispatch exception views and contribution breakdown. Validate the results against the figures in the final PDF.

The workbook contains calculated fields to support the analysis. No external ERP connection is required. The PDF provides a standalone walkthrough even if a Power BI project file is not available.

---

# Suggested Business Use

This project demonstrates how businesses can connect reporting across sales order entry, purchasing, stock management, dispatch and finance.

It is relevant where managers need to understand:

* whether the information available to Sales is sufficient to support a realistic delivery commitment;
* which customer promises depend on expected receipts;
* how quickly operational changes become visible to the people relying on them;
* which open orders need intervention before their promised dates;
* and whether freight, handling and service credits are eroding the contribution from apparently successful shipments.

The project also illustrates the difference between reporting an outcome and understanding the decisions that shaped it.

A delivery report can show that an order shipped on time.

A connected reporting model can help explain whether the promise was realistic, whether intervention was needed and what it cost to deliver.

That is where reporting becomes decision support.

---

# Tools Used

* Microsoft Excel — structured synthetic dataset and calculated order-line fields
* Power BI Desktop — operational analysis, visualisation and report presentation
* PDF — executive case study export
* GitHub and Kaggle — intended portfolio and dataset publication platforms

---

# Project Status

Completed as a December 2026 portfolio case study.

Potential future improvements include:

* capturing supplier date revisions as a historical event log;
* introducing real customer delivery and proof-of-delivery records;
* separating standard and additional fulfilment costs;
* adding customer-specific freight charges and commercial agreements;
* developing an exception-based workflow with named action owners;
* and extending the model using actual business data where authorised.

---

**StraightLine Data & Training**  
Clarity. Insight. Confidence.

[www.straightlinedata.co.uk](https://www.straightlinedata.co.uk)
