# Nea'ma — Food Resource Network Database System

## Executive Summary
Roughly one-third of food produced globally is wasted while shelters struggle to secure daily meals. **Nea'ma** is a centralized Donation & Logistics Management database built in **Microsoft SQL Server (T-SQL)** that tracks perishable surplus food from commercial donor offers through rescue pickups, warehouse quality inspections, and charity deliveries—ensuring full lot-level traceability and cold-chain safety.

## Tech Stack & Architecture
* **Database:** Microsoft SQL Server (T-SQL)
* **Modeling:** Enhanced Entity-Relationship Diagram (Chen Notation) mapped to a 16-relation normalized schema.
* **Core Constructs:** 15 entities (13 strong, 2 weak: `DonationItem`, `INVENTORY_LOT`), 17 relationships, and 2 specialization hierarchies:
  * `Partner` → `{Donor, Recipient}` (**Overlapping / Total**)
  * `Employee` → `{WarehouseManager, QualityInspector}` (**Disjoint / Partial**)

## Key Features Implemented
* **Cold-Chain & Safety Triggers:** `trg_lot_cold_chain` blocks chilled/frozen items from entering warehouses without cold storage; `trg_includes_deduct` automatically deducts shipped stock; `trg_manages_works_at` enforces 1:1 warehouse management rules; `trg_donationitem_expiry` logs expiry audits.
* **Analytical Views:** `Open_Demand` and `Releasable_Stock` reconcile charity requests against quality-passed inventory via `FULL OUTER JOIN`.
* **Operational Queries (26 total):** FEFO (First Expired, First Out) dispatch using `NOT EXISTS`, 90-day inspector license expiry alerts, volunteer workload tracking (`LEFT JOIN`), multi-warehouse shipment discovery, and recursive supervision hierarchy self-joins.

## How to Run
1. Execute `sql/01_schema_ddl.sql` in SQL Server Management Studio (SSMS).
2. Run `sql/02_triggers_and_views.sql` and `sql/03_seed_data_dml.sql`.
3. Test operational scenarios using `sql/04_analytical_queries.sql`.
