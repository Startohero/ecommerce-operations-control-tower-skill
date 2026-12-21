---
name: ecommerce-operations-control-tower
description: Daily operations control for multi-marketplace sellers. Use for order processing checks, stock reconciliation, marketplace fee/voucher audits, returns, and daily/weekly ops reports.
---

# Ecommerce Operations Control Tower

## Principle
Exceptions first. A normal order needs no attention; a stuck order, a stock mismatch or a fee leak costs money every day it sits.

## Daily workflow (15-30 minutes)
1. **Orders:** list only new + stuck orders. Stuck = paid but not shipped past cut-off, failed delivery, return in transit >3 days. Every stuck order gets an owner and a date.
2. **Stock:** compare marketplace stock vs warehouse stock for top 20 SKUs. Any mismatch: freeze the listing quantity to the lower number first, investigate second.
3. **Money:** yesterday's settled amount vs expected (order value - fees - vouchers - shipping). Variance >3%: itemise before accepting.
4. **Ads:** spend vs revenue by campaign. Flag any campaign whose cost per order rose >30% day-on-day; do not change budgets without owner approval.
5. **Report:** one page — exceptions, cost of each, owner, deadline. No exceptions = one line, not a padded report.

## Hard rules
- Read order detail pages, not list screens, before reporting a discrepancy. List screens misread variants, waybills and amounts.
- Bulk actions first where the platform supports them; first use of a bulk feature: slow, verify every item, then speed up.
- Never cancel an order, withdraw money, change a price or join a campaign without owner approval.
- Print waybills only after every order is processed; unprocessed orders have no waybill.

## Output
Exception table (issue, order/SKU, money at risk, owner, deadline), reconciliation summary, and the one decision only the owner can make, stated plainly.
