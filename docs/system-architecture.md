# System architecture

The architecture separates camera-derived signals, optical measurements, prescription analysis, recommendations, and presentation. The Mermaid source in `assets/diagrams/system-architecture.mmd` is the editable version of the flow.

## Data boundary

A future implementation should keep raw camera frames local where possible, validate user consent, and store only the minimum profile data required for a report.
