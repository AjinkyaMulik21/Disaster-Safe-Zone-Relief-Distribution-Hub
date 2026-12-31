# User Stories & Acceptance Criteria

## Stakeholders
- Shelter Coordinator / Relief Admin
- Field Volunteer / Check-in Operator
- Affected Family / Evacuee
- Medical & Logistics Lead

## User Stories
- **US-01:** As a Shelter Coordinator, I want to view safe shelters and active road hazards, so that evacuees can be routed around blocked zones.
- **US-02:** As a Field Volunteer, I want to register arriving families with demographic and medical counts, so that occupancy remains accurate.
- **US-03:** As a Relief Admin, I want to record ration allocations with duplicate checks, so that families do not receive repeated rations in one cycle.
- **US-04:** As a Logistics Lead, I want to transfer stock between shelters via `StockTransfer`, so that low-stock shelters stay supplied.
- **US-05:** As a Logistics Lead, I want to export shelter and distribution summaries as CSV, so that audits can be shared easily.
- **US-06:** As a Relief Admin, I want to filter families by medical/injury priority, so that urgent cases get assigned first.

## Acceptance Criteria (Given–When–Then)
- **US-01:** Given active road hazards exist, When the coordinator opens the dashboard, Then blocked roads and safe shelters are clearly marked.
- **US-02:** Given valid family details and an open shelter, When check-in is submitted, Then the record saves and `current_occupancy` increments.
- **US-03:** Given a family already received rations in the current cycle, When duplicate distribution is attempted, Then the system blocks it and shows a warning.

