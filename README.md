# Twin Bearing Housing Assembly

3D mechanical assembly of a split twin-bearing housing block with flanged sleeves and hex fasteners in **SolidWorks 2021**.

![Twin Bearing Housing Assembly](twin-bearing.jpg)

## Assembly Components
- Lower slotted housing base block (`1` — fixed base)
- Upper bolted housing cap (`2`)
- Parallel flanged bearing sleeves (`3`)
- Hex head mounting bolts (`4`)

## Part Modelling Details
- **Housing Base & Cap:** Extruded rectangular block profiles with twin semi-cylindrical bearing seats and mounting slots
- **Flanged Sleeves:** Stepped cylindrical sleeves (`Revolve` / `Boss-Extrude`) with locating shoulders
- **Fasteners:** Hex head bolt geometry (`Extrude` + `Chamfer`)

## Assembly Details
- Multi-part assembly (14 component instances)
- `Concentric` and `Coincident` mates aligning split cap, parallel sleeves, and bolt holes
- `LocalLPattern1`, `LocalLPattern2`, and `LocalLPattern3` linear component patterns for repeated sleeves and 6 hex bolts
- Units: MMGS

## Surface & Detailing
- Stepped cylindrical flange transitions and precision mating split-line faces
- Chamfered hex bolt heads and base slot edges
