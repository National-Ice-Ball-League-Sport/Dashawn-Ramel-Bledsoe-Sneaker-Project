# AI Shock Hyper-Gel Sole — DB-01 development brief

**Status:** concept engineering draft; not a production specification  
**Revision:** 0.1  
**Scope:** cushioning and outsole architecture for the AI Shock Cleat / DB-01 concept

This brief turns the repository's existing Hyper-Gel concept into a testable next-step design. It does not assert that a particular gel compound, geometry, impact benefit, traction level, or protective rating has been validated. Confirm the intended sport, playing surface, size range, and existing tech-pack dimensions before releasing CAD or tooling.

## Design intent

Develop a stable, durable sole that manages impact through compliant, contained Hyper-Gel zones while preserving predictable foot placement, forefoot flex, and traction. Cushioning must not make the cleat feel unstable or obstruct the smart-fabric insole and telemetry concept. Treat “AI Shock” as a product concept name—not as evidence of AI-controlled cushioning or a medical/protective claim.

## Proposed sole stack

From foot to ground:

1. **Sockliner / smart-fabric insole interface** — removable where practical; keeps sensing layers flat and protected. Do not route gel cavities through the sensor-bearing insole without validating the sensor layout.
2. **Load-spreading top sheet** — thin, flexible layer that prevents a pod edge from creating a localized pressure ridge. Material and thickness remain to be selected by testing.
3. **Hyper-Gel pod layer** — sealed, mechanically retained elastomer pods in tuned cavities. Start with discrete heel and forefoot zones; keep the central arch / shank area supportive rather than uniformly soft.
4. **Resilient carrier / chassis** — supports the foot, contains the pods, and transfers loads to the outsole. Use continuous sidewalls or equivalent containment around pod pockets; avoid exposed pod surfaces at the ground-contact face.
5. **Outsole and cleat interface** — durable outsole with replaceable or integrated traction elements selected for the confirmed sport and surface. Cleat layout is intentionally TBD until that use case is known.

### Zone layout — first CAD pass

- **Rearfoot:** one broad, contained heel pod or two independently tuned heel pods. Check lateral landing stability and heel compression under off-axis loading.
- **Midfoot:** a firmer bridge / shank region to limit unwanted twisting while allowing the intended natural flex. Keep the design compatible with the HW-01 dial and ankle-fit concept; the dial does not substitute for sole stability.
- **Forefoot:** segmented pods beneath the metatarsal loading area, with flex channels between zones. Keep pod edges away from high-flex crease lines and avoid a hard transition under the toes.
- **Perimeter:** continuous carrier material around each pod for containment and edge support. No pod should be able to migrate, rupture through the outsole, or become exposed during foreseeable use.

These are layout hypotheses, not a finished prescription. Review them against foot-pressure maps, anatomical sizing, and sport-specific movement before fixing geometry.

## CAD and material inputs to resolve

Record these as controlled variables in the CAD model and prototype log; do not silently substitute values between samples.

| Parameter | Initial status | What to establish |
| --- | --- | --- |
| Intended sport and surface | Open | Indoor/outdoor, surface type, temperature and moisture exposure |
| Last, size range, and fit allowance | Open | Approved DB-01 last and size grading |
| Sole stack height and heel-to-toe geometry | Open | Existing tech-pack baseline, then comfort and stability review |
| Pod positions, footprint, wall thickness, and cavity depth | Open | CAD dimensions and tolerances after pressure-map review |
| Gel chemistry, hardness, rebound, and temperature range | Open | Supplier data, chemical compatibility, and measured coupon results |
| Carrier and outsole compounds | Open | Bonding, abrasion, flex, traction and environmental compatibility |
| Traction pattern and cleat geometry | Open | Sport/surface approval and slip / release testing |
| Mass and manufacturing tolerances | Open | Target by size, measured prototype mass, and process capability |
| Sensor keep-out areas | Open | Insole sensor map, wire routing, and validated pressure transfer |

For material selection, compare candidate elastomer inserts and resilient carrier compounds using supplier documentation and physical coupons. Check adhesion, swelling, cracking, compression set, hydrolysis / moisture exposure, and temperature aging as relevant to the chosen materials. “Gel” is not a material specification; obtain exact grade and batch traceability.

## Prototype sequence

1. **Baseline capture:** archive the current sole tech-pack/CAD, dimensions, materials, and intended use. Document unresolved conflicts between this brief and existing specifications.
2. **Coupon screening:** test candidate gel and carrier combinations before building a full shoe. Reject combinations that separate, crack, leak, or change materially after conditioning.
3. **A/B geometry prototypes:** produce a baseline sole and controlled variants changing one factor at a time (pod position, cavity depth, or pod segmentation). Keep outsole and upper constant where possible.
4. **Bench evaluation:** use repeatable loading and conditioning protocols. Measure force–displacement, energy loss / return, permanent set, temperature response, pod retention, bond integrity, flex behavior, torsion, and outsole wear.
5. **Fit and traction review:** only after bench gates pass, assess fit, pressure distribution, flex, stability, and traction on the explicitly approved surface using a supervised protocol. Stop on pain, instability, or component failure.
6. **Design freeze:** release a revision-controlled drawing, bill of materials, tolerances, inspection points, supplier traceability, and validation report. Any compound or geometry change returns to the relevant test stage.

## Verification matrix

| Area | Evidence to collect | Gate |
| --- | --- | --- |
| Cushioning | Repeated force–displacement curves and energy dissipation versus a documented baseline | Acceptance limits set before testing; no unsupported “shock reduction” claim |
| Stability | Off-axis heel loading, lateral deformation, torsion, and observed foot movement | No unacceptable rollover or loss of predictable support in the intended use case |
| Durability | Cyclic compression, flex, abrasion, environmental conditioning, and post-test inspection | No pod exposure, leakage, debonding, or structural failure; limits defined in the test plan |
| Traction | Slip / release behavior on the named surface under dry and relevant wet conditions | Sport-specific review; do not generalize a result to other surfaces |
| Comfort / pressure | Blinded or otherwise controlled fit feedback plus pressure mapping where available | No persistent hotspots attributable to pod edges; document sample and protocol |
| Sensor integration | Compare insole readings with and without the sole stack under known loads | Calibration and repeatability limits defined; no claim that sole telemetry is validated until passed |
| Manufacturing | Dimensional inspection, mass, bond checks, batch and material records | Tolerances and sampling plan approved before production-intent builds |

Set numerical limits with the footwear engineer, test lab, and sport-specific requirements before collecting pass/fail results. A single wear trial is not sufficient evidence of safety or performance. Prototype testing should be supervised; this concept is not certified protective equipment or a medical product.

## Telemetry and data discipline

The sole is a passive mechanical concept in this revision. It should not be described as adapting its cushioning based on AI. If the smart insole or HW-01 records impact-related signals, report the sensor, location, units, sampling method, calibration, uncertainty, and limitations. Do not equate an IMU estimate with a validated force measurement. Collect athlete data only with informed consent, minimize retention, and do not use prototype readings for eligibility, diagnosis, or injury prediction.

## Next decision

Before detailed CAD, confirm **sport, playing surface, target sizes, and the authoritative DB-01 sole dimensions/material stack**. Then choose a baseline and two controlled pod-geometry variants for the first bench prototype. Keep all unverified dimensions and claims marked TBD until measured.
