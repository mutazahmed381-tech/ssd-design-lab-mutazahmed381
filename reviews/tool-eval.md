# Tool Evaluation

| Criterion | Tool A: diagrams.net | Tool B: PlantUML Web |
|---|---|---|
| Learning curve | Very easy with drag-and-drop editing. | Needs UML syntax basics but is fast for text-based users. |
| Version control friendliness | `.drawio` is stored as XML and can be diffed; PNG is easy to review. | `.puml` is plain text and diff-friendly; PNG supports visual review. |
| Validation support | Manual visual checks only. | Live syntax validation and basic editor diagnostics. |
| Collaboration | Works with Google Drive and OneDrive. | Text source is easy to review in pull requests. |
| Export formats | PNG, SVG, PDF, and editable source. | PNG plus regeneration of PNG/SVG from source. |
| Cost | Free. | Free. |

**Conclusion:** PlantUML is preferred for this repository because its text source is lightweight and ideal for version control and pull-request review.
