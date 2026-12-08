# RG-003 Field Evidence Register

## Purpose

This register records primary field evidence and supporting geospatial intelligence attached to the GeoCOMPASS RG-003 Field Log. It connects physical-world observations and remote-sensing records to the digital validation loop while preserving provenance and the distinction between observation, evidence, human validation, and authority.

## Evidence captured 2026-10-06

| Artifact | Type | Role in validation |
|---|---|---|
| [20261006_053648.jpg](../blob/main/20261006_053648.jpg) | Field photograph | Visual site/signage evidence |
| [20261006_053705.jpg](../blob/main/20261006_053705.jpg) | Field photograph | Visual site/signage evidence |

These artifacts are contemporaneous field photographs uploaded directly to the RG-003 repository. They are evidence artifacts, not by themselves the complete validation of the site.

## Geospatial intelligence added 2026-12-08

| Artifact | Type | Role in research and validation |
|---|---|---|
| [MONKEY-FALLS-SENTINEL-OBSERVATION-2026-12-08.md](GOVERNANCE/CAMPRServ/MONKEY-FALLS-SENTINEL-OBSERVATION-2026-12-08.md) | Remote-sensing observation record | Preserves the 19 Nov 2026 Sentinel-2 optical and 5 Dec 2026 Sentinel-1 radar findings, source provenance, limitations, and follow-up tasks |
| [Monkey Falls 8 Dec 2026.pdf](GOVERNANCE/CAMPRServ/Monkey%20Falls%208%20Dec%202026.pdf) | Original source report | Preserves the four-page Aureum Earth Observation report used to prepare the Sentinel observation record |

The 8 December record is based on the original four-page Aureum Earth Observation report preserved above. It describes a predominantly forested landscape in the cloud-free portions of the optical scene, a modest clearing with light-toned structures and an access track, and a possible linear watercourse feature that remains unconfirmed. Approximately 60% of the optical scene was cloud- and shadow-obscured. The radar image covers the area but, at approximately 20 m resolution, does not resolve individual buildings, clearings, or tracks.

This is a dated satellite-derived intelligence record, not ground-truth evidence. It does not establish that the visible clearing is LEAF Camp-0, identify ownership or operator, establish property boundaries, or confirm the possible watercourse. The original Aureum PDF is preserved as a source artifact; the observation record is the structured interpretation and limitation register.

## Research framework added 2026-12-08

| Artifact | Type | Role in research and validation |
|---|---|---|
| [MONKEY FALLS GEOSPATIAL INTELLIGENCE AND HYDROLOGICAL RESEARCH FRAMEWORK](GOVERNANCE/CAMPRServ/MONKEY-FALLS-GEOSPATIAL-INTELLIGENCE-AND-HYDROLOGICAL-RESEARCH-FRAMEWORK-2026-12-08.md) | Research framework | Defines integrated remote-sensing, watershed hydrology, groundwater, forest ecology, biodiversity, and field-verification workstreams |

The framework is a forward-looking research design, not a primary evidence record or completed hydrogeological assessment. It explicitly records the field team's confirmation that Monkey Falls is supplied by a groundwater spring, while treating the number, distribution, depth, yield, chemistry, recharge area, and hydraulic connectivity of other groundwater features as open research questions.

## Validation loop

**Biosphere → Expedition → Observation → Evidence → Repository → Human/GIS Validation → Knowledge → Public Interface**

RG-003 therefore tests three distinct dimensions:

- **CAPABILITY:** Can the field-log system capture, preserve, export, and present expeditionary records?
- **EVIDENCE:** Does the record contain primary artifacts supporting the observation?
- **AUTHORITY:** Can the responsible human/GIS lead validate the relationship between the evidence and the claimed site?

**CAPABILITY ≠ AUTHORITY ≠ EVIDENCE**

## Current status

The repository contains contemporaneous field photographs, an earlier Monkey Falls / LEAF Camp-0 GIS reconciliation record, a dated Sentinel observation record, and the original Aureum source PDF. A separate research framework now organizes the next phase of geospatial, hydrological, ecological, and field-verification work. The framework does not upgrade remote-sensing interpretations into ground truth. Additional photographs, GPS observations, imagery analyses, measurements, and field records may be added as available. Oversized video should remain external to the Git repository and be referenced as supporting media when an appropriate media-storage path is established.

## Testing implication

The field-log prototype is being tested not only as a software artifact, but as a field-to-digital evidence system. Subsequent iterations should test whether additional field and remote-sensing evidence can be incorporated without corrupting provenance, record identity, or human validation boundaries.
