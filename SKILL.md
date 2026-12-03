---
name: cyberbrick-hardware-library
description: Look up Bambu Lab CyberBrick hardware by SKU and reuse its specifications, wiring interfaces, STEP and Fusion models, kit BOMs, and official assemblies. Use for CyberBrick component selection, 3D-printed mounts or enclosures, RC builds, and local library maintenance.
---

# CyberBrick Hardware Library

Start with the [parts index](references/INDEX.md). Open the relevant SKU record for specifications, provenance, and CAD. For kit contents, official assemblies, and original documentation, use the [source guide](references/source-guide.md).

- Prefer official STEP for mechanical integration. Check units, mounting datums, fastener access, connector insertion clearance, and the moving envelope. A file bearing multiple SKUs can represent a shared envelope or an assembly. Check the part record before using it.
- Verify supply voltage, pinout, and current for the exact hardware revision. Matching connector housings do not establish electrical compatibility. PG001 is a positional servo and PG002 rotates continuously. XA004 motor ports follow the supply voltage and its servo ports supply 5 V.
- When a standalone model is missing, check official assemblies and dimension drawings before building an envelope. Record any assumptions, simplified geometry, and dimensions that need physical verification. The LA002 record links to a flat Fusion model.
- Maintain part records in `references/parts/` and update the index when adding hardware. Keep original files in `assets/sources/` and locally built models in `assets/models/`. Use relative links and label official values, CAD measurements, and physical measurements by source.
