# Smart CRM Automation - WooCommerce to Google Sheets CRM

**Hackathon:** Kilowatt Hackathon
**Author:** Tanaya Sangodkar
**Stack:** WooCommerce (InstaWP) + Make.com + Google Sheets + Gmail

## Problem
Small stores manually copy orders from WooCommerce to Excel.
Result: Duplicate customers, missed orders, wrong product list, no follow-up email.

Example Bug: First Order 35 had 2 products - Lips gloss ($70) + Kajal ($90) = $160
Sheet showed only 1 product but total was correct. So I used array Iterator to separate the list, and now it stores the products in 2 rows. 

## Solution
Automated pipeline: When order is placed, Make automatically saves Order, creates/updates Customer, sends thank you email. No manual entry.

## Flow
Customer -> WooCommerce Store -> Make.com Scenario -> Google Sheets CRM + Gmail

WooCommerce Watch Orders
  -> WooCommerce Get an Order
  -> Add Row - Orders Sheet
  -> Search Rows - Customers Sheet (By Email)
  -> Router
      -> Found: Update Row (Total Orders +1, Total Spent + New Total, Status = Returning Customer)
      -> Not Found (Fallback): Add Row (Total Orders = 1, Status = New customer)
  -> Gmail - Send Thank You Email

## Features
1. Auto Order Capture
2. Multi-Product Fix
3. Duplicate Logic: Search + Router + Fallback - No duplicate customer rows
4. Returning Customer Status Change
5. Auto Thank You Email

## Data Model

### Orders Sheet
Order ID | Date | Customer Name | Email | Product | Quantity | Total | Status | Payment Method

### Customers Sheet
Customer ID | First Name | Last Name | Email (Unique Key) | Phone | City | Total Orders | Total Spent | Last Order Date | Status (New / Returning)

## How To Run
1. Place order in WooCommerce Store
2. Make Scenario runs (ON / Run Once)
3. Check Orders Sheet - new row added
4. Check Customers Sheet - new or updated row
5. Check Gmail - thank you email received

## Test Cases
- Test 1: Single product order -> 1 row in Orders, 1 row in Customers, Total Orders = 1
- Test 2: Multi-product Order -> Product = "Lips gloss, Kajal", Total = 160
- Test 3: Same email 2nd order -> Still 1 row in Customers, Total Orders = 2, Status = Returning Customer
- Test 4: New email -> New row in Customers

## Files
- `make-blueprint.json` - Exported Make Scenario (Real Automation)
- `src/` - Same logic in Node.js code for reference
- `IMPLEMENTATION_PLAN.md` - Full plan

## Future Scope
- Migrate Google Sheets to HubSpot CRM
- WhatsApp notification via Twilio
- Payment tracking + Abandoned cart recovery

