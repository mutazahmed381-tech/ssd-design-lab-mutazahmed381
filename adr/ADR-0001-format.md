# ADR-0001: Store Design Docs with Source and PNG

## Status

Accepted

## Context

Design diagrams need both human-readable previews and editable versions.

## Decision

Store editable PlantUML `.puml` sources beside exported `.png` images.

## Consequences

- PNG files make diagrams easy to review in pull requests.
- `.puml` sources keep diagrams editable and text-diff friendly.
