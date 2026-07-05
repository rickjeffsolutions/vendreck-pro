# VendReckoning Pro
> Back-office software for independent vending route operators who are done managing 200 machines out of a spiral notebook

VendReckoning Pro is an early-stage concept for a route management and reconciliation tool aimed at independent vending operators running roughly 50 to 500 machines. The idea is to pull DEX meter reads, route manifests, and cash reconciliation into a single dashboard so operators can see what's actually happening at the machine level — not just what they hope is happening.

## Features
- Machine-by-machine sales velocity tracking across a full route
- Automatic flagging of chronic underperformers based on historical reads
- Margin reports per account, factoring in product cost and servicing overhead
- Cash reconciliation that compares DEX-reported sales against collected cash
- Route manifest management for planning and logging service visits

## Integrations
None yet. DEX read import is part of the core concept but is not wired to live hardware or third-party systems at this stage.

## Architecture
This is a prototype codebase structured as a single-application web app. There is no production database or external service layer connected at this time — the current focus is on the data model and UI flows for route and machine management.

## Status
> 🧪 Early prototype / concept. Not production-ready.

## License
MIT