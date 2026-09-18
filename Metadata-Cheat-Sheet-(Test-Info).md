# Metadata Key Documentation
All other metadata fields are editable but not required. If you are able to fill them in great, but if not don't stress.

## CRITICAL
These fields are required and must be filled out correctly.

| Key | Value |
|-----|-------|
| Material ID | `<materialname>-<reportID>`: Example = `Fabric-Cotton-NBSIR####` |
| Replicate | Number in test series (series = matID + Flux + orientation): Example = `1` |
| Test Date | Format as `12 MAY 1987`, `12 MAY 87`, `5/12/87`, `5/12/1987`, '12-5-1987', or ISO standard `1987-05-12` and `1987-05-12T12:46:00` |
| Heat Flux (kW/m²) | Example = `50` |
| Orientation | `Vertical` or `Horizontal` |
| Report Name| Name of the report/paper, with its code. For standard journal publications (not a TN or IR), use the bibtex report ID as the code. The code should be separated from the name of the report by a colon, and it should collapse to the bibtex key when spaces and hyphens are removed: Example = "NBSIR 88-4003: Flammability Characteristics of Electrical Cables Using the Cone Calorimeter" with a bibtex key NBSIR884003 or "NIST TN 2094: Effect of Fire-Retardant Coatings and Accelerated-Weathering on the Flammability of Wood-Based Materials in Wildland-Urban Interface (WUI) Communities" with a bibtex key NISTTN2094.|

---

## IMPORTANT
These fields should be filled out when available. Italicized parameters are included in the optional parameters of the test name. For these, the label in the value column in parenthesis shows how it will be displayed in the test name.

| Key | Value |
|-----|-------|
| Sample Mass (g) | Float |
| Residual Mass (g) | Float |
| *Thickness (mm)* | Float (#p#mm - rounded to nearest .5mm) |
| Surface Area (m²) | Float |
| Separation (mm) | Float |
| t_ignition (s) | Float |
| t_flameout (s) | Float |
| *Edge Frame* | Boolean (F/nF) or None if unknown |
| *Grid* | Boolean (G/nG) or None if unknown |
| *Ignition Source* | "Spark Igniter" (Spk), "Pilot Flame" (Pilot), "No Source" (nIgn), or None if unknown |

For the italicized parameters, these should be consistent among a test series. For instance, if 3 of the same material/flux/orientation are run in the same test, but one of them does not explicitly say it has a grid while the others do, that test should be assumed to have a grid.
---

## DO NOT TOUCH
These fields are auto-generated or system-managed. Do not modify manually.

### Status Flags
| Key | Description |
|-----|-------------|
| Original Testname | Original test identifier |
| Testname | Current test identifier |
| Original Source | Source of the data |
| Preparsed | Pre-parsing status |
| Parsed | Parsing status |
| Auto Prepared | Auto-preparation status |
| Manually Prepared | Manual preparation status |
| SmURF | Processing status flag |
| Bad Data | Invalid data flag |
| Autoprocessed | Auto-processing status |
| Manually Reviewed Series | Manual review status |
| Pass Review | Review pass status |
| Published | Publication status |

### Calculated Values & Outlier Flags

#### Ignition & Mass
| Key | Outlier Flag |
|-----|--------------|
| t_ignition Outlier | ✓ |
| m_ignition (g) | — |
| m_ignition Outlier | ✓ |
| t_flameout Outlier | ✓ |

#### Residue
| Key | Outlier Flag |
|-----|--------------|
| Residue Yield (%) | — |
| Residue Yield Outlier | ✓ |

#### Heat Release Rate (HRR)
| Key | Outlier Flag |
|-----|--------------|
| Heat Release Rate Outlier | ✓ |
| Average HRRPUA 60s (kW/m²) | — |
| Average HRRPUA 60s Outlier | ✓ |
| Average HRRPUA 180s (kW/m²) | — |
| Average HRRPUA 180s Outlier | ✓ |
| Average HRRPUA 300s (kW/m²) | — |
| Average HRRPUA 300s Outlier | ✓ |
| Steady Burning HRRPUA (kW/m²) | — |
| Steady Burning HRRPUA Outlier | ✓ |
| Peak HRRPUA (kW/m²) | — |
| Peak HRRPUA Outlier | ✓ |

#### Mass Loss Rate (MLR)
| Key | Outlier Flag |
|-----|--------------|
| Steady Burning MLRPUA (g/s-m²) | — |
| Steady Burning MLRPUA Outlier | ✓ |
| Peak MLRPUA (g/s-m²) | — |
| Peak MLRPUA Outlier | ✓ |

#### Heat & Energy
| Key | Outlier Flag |
|-----|--------------|
| Total Heat Release (MJ/m²) | — |
| Total Heat Release Outlier | ✓ |
| Average HoC (MJ/kg) | — |
| Average HoC Outlier | ✓ |
| Fire Growth Potential (m²/J) | — |
| Fire Growth Potential Outlier | ✓ |
| Ignition Energy (MJ/m²) | — |
| Ignition Energy Outlier | ✓ |

#### Smoke & Emissions
| Key | Outlier Flag |
|-----|--------------|
| Average Specific Extinction Area (m²/kg) | — |
| Average Specific Extinction Area Outlier | ✓ |
| Smoke Production Pre-ignition (m²/m²) | — |
| Smoke Production Pre-ignition Outlier | ✓ |
| Smoke Production Post-ignition (m²/m²) | — |
| Smoke Production Post-ignition Outlier | ✓ |
| Smoke Production Total (m²/m²) | — |
| Smoke Production Total Outlier | ✓ |

#### Yields
| Key | Outlier Flag |
|-----|--------------|
| Y_Soot (g/g) | — |
| Y_Soot Outlier | ✓ |
| Y_CO₂ (g/g) | — |
| Y_CO₂ Outlier | ✓ |
| Y_CO (g/g) | — |
| Y_CO Outlier | ✓ |

#### Other
| Key | Description |
|-----|-------------|
| Data Corrections | Log of any corrections applied |