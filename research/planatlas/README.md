# Atlas of stair plans

Open [the searchable atlas](index.html) in Edge, Chrome or Firefox. Choose a material or stair shape and open the original sheet at the publisher. The building outlines and projections from public 3D models can also be viewed offline. The atlas file contains the measurement data, source references and, for every reference, its location on the sheet.

## Coverage on 30 November 2026

<!-- count-start -->

| Variant | Drawings | Dimension-sheet variants | Model projections | Building outlines | Measured contours | Total | Up to 500 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Timber | 1633 | 56 | 1 | 0 | 0 | 1690 | 0 |
| Glass | 46 | 0 | 1 | 0 | 0 | 47 | 453 |
| Steel | 271 | 298 | 0 | 0 | 0 | 569 | 0 |
| CLT | 17 | 0 | 1 | 0 | 0 | 18 | 482 |
| Spiral stair | 255 | 288 | 1 | 0 | 0 | 544 | 0 |
| Loft stair | 23 | 66 | 0 | 0 | 0 | 89 | 411 |
| Stairwell | 11 | 0 | 0 | 2354 | 0 | 2365 | 0 |
| Concrete | 553 | 0 | 0 | 0 | 1021 | 1574 | 0 |

A total of 6,050 separate source records.

<!-- count-end -->

A timber spiral stair falls into two categories. A measured object with only an outline gives information about the available space. For the tread division, a drawing with recognisable tread edges or a 3D model with separate treads is needed. A project can contain separately published left- and right-hand versions. For dimension-sheet variants, every version was offered separately by the publisher and the drawing principle often remains the same within the series. For conversions and patents, the drawing may be a design. The modality and material statement are recorded for every source.

## Timber spiral stairs and stairs with landings

For the Netherlands, the DXF archives of De Vries have been opened. They contain 90 geometrically different timber stair plans, from straight stairs to two-quarter stairs. For two lower-quarter dimensions, the open and closed versions share the 2D line drawing. Two supplementary working sheets for a residential project measure a stair opening of 2,600 × 1,200 mm and a nosing of 45 mm. [Downloads De Vries Trappen](https://www.devriestrappen.nl/downloads/) · [Two project drawings by Roosdom Tijhuis](https://roosdomtijhuis.nl/files/download/6841) · [Earlier contour test of the two-quarter stair](../../docs/verdrijving-tweekwart.md)

The timber study comprises 615 separate Stairplan sheets and 726 drawings from 663 projects by Pear Stairs. Two dimension sheets were used to derive the going and end allowance of a series of spiral stairs. The following 11 sheets, totalling 88 treads, agreed within 0.001 mm on stair line and storey height. On 257 of 259 Pear drawings, the calculation core reproduces the published pitch angle within 0.04°. On 253 of 259, the published riser height fits a whole number of equal risers over the storey height, within 0.06 mm per riser. The seven sheets with a deviation in at least one comparison are listed in the measurement output. [Stairplan](https://www.stairplan.com/stairplans.htm) · [Pear Stairs](https://www.pearstairs.co.uk/casestudies/) · [Timber research](wood/README.md)

The project example for S5HL6N uses a landing 864 mm deep and an offset of 40 mm for the return flight. At a width of 1,778 mm and a landing level of 1,200 mm, both printed length dimensions agree clockwise and counter-clockwise. The six upper tread nosings lie within 2.13 mm of the measured grid lines relative to the entry. From the back of the landing, the largest deviation is 2.54 mm. The same settings also reproduce the two printed length dimensions on 18 other sheets from the manufacturer. In addition, 263 catalogue sheets contain three flights with two separate quarter landings. The current timber design families lack this complete layout. [Left-hand source sheet](https://www.stairplan.com/stair-plan-pdfs/Stair-layouts-lh-half-landing-no-handrails.pdf#page=6) · [Right-hand source sheet](https://www.stairplan.com/stair-plan-pdfs/Stair-layouts-rh-half-landing-no-handrails.pdf#page=6)

See [the positions of the eleven measured tread nosings](wood/halfslag-vergelijking.png). On the left, the measured and modelled stations overlap. On the right, the deviation per tread is shown.

## Glass, steel and loft stairs

The eight numbered glass treads from the IPN drawing CAN-03 have been checked in the Studio mesh for width and centre distance. The width is 1,100 mm, going 300 mm and riser height 175 mm. At IAM Glasstep, two glass widths of 1,050 and 1,150 mm, a glass depth of 260 mm and three glass layers were checked. For the Staircon export by Rob Demaray, the horizontal top faces of all fifteen treads were measured from the source file. The fifteen nosings follow the same pitch and height in Studio. The fifteen full source plates measure 266.99 × 1,022.64 mm at a going of 254 mm. With these independent settings, the nosings stay on pitch and the glass plates overlap by 12.99 mm in plan. The test reads the plate geometry back from IFC4 and IFCX. The eight-point top face of the end plate was also measured from the GLB. At level 3,073.40 mm it is 79.52 mm deep and extends 38.10 mm over the floor edge. The exchange test opens IFC4 and IFCX, records every corner relative to the first tread nosing and also compares the area of the top face. The local edge calculation uses the upper glass band of the modelled seat. The source does not fix the design load, glass build-up or edge strength. Without a specified glass plate depth, the automatic joint of 5 mm applies. [IPN design CAN-03](https://tesis.ipn.mx/jspui/bitstream/123456789/16758/1/Hotel%20Boutique%20Sekrety%20Gry.pdf#search=CAN-03) · [IAM Design](https://iamdesign.com/wp-content/uploads/iam_design_staircases.pdf#page=23) · [Glass Staircon source model](https://sketchfab.com/3d-models/glass-tread-example-model-d0e2f691f2934a88acd851272632d29d)

For steel spiral stairs, the tread angles clockwise and counter-clockwise were measured in the 3D walking line. The 33 Enzie standard diagrams stay within 0.857° of the rounded source angle. On 25 of the 110 supplementary Hybrid diagrams, the printed angle deviates from the manufacturer’s own tread division. Angle diagrams are kept in a separate measurement set. Lapeyre publishes steel alternating-tread stairs with a straight walking line. Their stair pitch lies below the setting range of the ordinary steel flight. The spiral-stair count also includes this explicitly recognisable type. [Measurement data Enzie](metal/enzie-rotations.json) · [Lapeyre Stair](https://www.lapeyrestair.com/products/alternating-tread-stairs/)

For an opening of 1,400 × 700 mm, the casing on the Gorter sheet measures 1,390 × 685 mm. The adjustment space of the Studio loft stair is now adjustable per end and per long side. With 5 and 7.5 mm, the casing exactly matches the source dimension. In existing projects, the default is 8 and 10 mm per side. Under 66 deduplicated FAKRO article plans, 63 openings fit within the current component. Three short openings belong to scissor stairs. The range and motion path of a three-part folding ladder differ from those of a scissor stair. Scrigno and Comec also publish plan views with the rungs and the casing. [Gorter casing drawing Large Plus](https://www.gortergroup.com/images/documentation/roof_stairs/drawings/scissor_stairs/large-plus-700x1400mm.pdf) · [FAKRO example](https://archispace.com/pl/search/variant/6716270f059e0de08b90c2b1) · [Scrigno](https://www.scrigno.com/wp-content/uploads/2024/12/CATALOGO-RETRATTILI-FR_ES.pdf#page=11) · [Comec](https://www.comec-industrie.fr/wp-content/uploads/sites/2/2024/07/04/comec-industrie-catalogue-2024-bd.pdf#page=123)

The steel collection contains 43 workshop drawings from Japanese steel construction and 193 drawn Fontanot versions. For Fontanot, these are twelve fully steel versions and 181 stairs with a steel main structure and birch plywood treads. For the glass stairs, eleven manufacturer-approved Akura arrangements drawn from above are included among others. The fastening details and crossed arrangements were skipped in that count. [Ikegami Tekko](https://ikete.com/sekouzu/) · [Fontanot](https://arke.dk/catalogue-staircase-magia-fontanot.pdf#page=70) · [Mobirolo Akura Glass](https://www.mobirolo.com/2013/%28280716114816%29AKURA_GLASS_28072016.pdf#page=1)

## CLT and precast concrete

At Matt’s Place, the CLT tread measures 279.4 mm in the walking direction at a going of 254 mm and a nosing of 25.4 mm. The separate CLT setting carries through to the geometry, the working sheet, CSV, IFC4 and IFCX. In both BIM formats, the sixteen separate plate bodies were read back. The factory IFC of concrete stair STR#1201 gives a width of 1,200 mm, going of 220 mm, riser height of 187.5 mm and height of 3,000 mm. These dimensions agree in Studio. The source length including the ends is 3,520 mm, compared with 3,678 mm using Studio’s standard end shoulders and bearing blocks. These checks concern geometry. [Source IFC precast concrete](https://prefabbetononline.nl/storage/STR-trap-met-schrobranden-16-treden-1200-breed.ifc.zip) · [CLT and concrete drawings used](massief/README.md)

## Sections and fit in existing buildings

From Swiss Dwellings v3, the outline of the stair space and the associated stair planes on the same sheet and storey are linked. One source plan was selected per building. For 2,354 buildings, the source position and a deliberate shift of 350 mm in X and −225 mm in Y were recalculated. The independent GEOS comparison gave 4,407 unambiguous cases. The Studio fit test reached the same outcome for all 4,407. In 301 comparisons, the boundary lies within the chosen 0.25 mm uncertainty band. The tests use a 10 mm high calculation section for a 2D source. Exceeding a space delimited in the dataset is not in itself a construction rejection. [Archilyse AG, Swiss Dwellings v3, CC BY 4.0](https://zenodo.org/records/7788422) · [Results](footprint-results.json)

From the Berlin street survey, 1,021 separate measured concrete stairs with at least two registered treads were selected. When two adjacent triangles ran through their common edge in opposite directions, their intersections could fall on opposite sides of the rounding boundary. Previously, 264 Berlin sections therefore did not close and the Swiss test produced an unknown result in 197 trial positions. The intersection calculation now uses the same low start point for both triangles; the model tolerance is unchanged. All Berlin sections close and the largest outline deviation is 0.040 mm. The maximum area deviation is 0.00168 m². [Geoportal Berlin, Straßenbefahrung 2014](https://daten.berlin.de/datensaetze/strassenbefahrung-2014-wfs-a6b235f6) · [Attribute specification p. 15–16](https://fbinter.stadt-berlin.de/fb_daten/beschreibung/datenformatbeschreibung/Datenformatbeschreibung_Stra%C3%9Fenbefahrung_2014.pdf)

## Where source material is still missing

For Lapeyre, 288 separate steel alternating-tread articles with printed dimensions are kept in the source register. Time-outs occurred while fetching further dimension sheets. The register contains only the dimension sheets whose content could be read. The source link can therefore also be temporarily unreachable when opened.

For glass, CLT and loft stairs, the collection remains below 500 per variant. For glass and CLT, material declarations were cross-checked with the sheet or model of the same stair. A building with cross-laminated timber floors can, for example, have a concrete stair core. For loft stairs, several manufacturer sheets show only a side view, a hatch rectangle or a swing diagram. The plans in the atlas also show a visible stair component. Available plan views, separate dimension-sheet variants and projections calculated from 3D sources are listed separately in the coverage table.

## Reproduce

Run the following commands from the main folder. The geometric checks use the stored source measurements and work offline. The ordinary test command `npm run verify` also runs the atlas tests during a release build. The comparison of the timber return flight checks both length dimensions and every tread nosing in both directions of travel.

```sh
npm run verify:planatlas
node research/planatlas/wood/verify-half-landing.mjs
uv run --python 3.12 python research/planatlas/build.py
uv run --python 3.12 --with playwright python research/planatlas/check-atlas.py
```

The supplementary sensitivity test recalculates 500 CLT, 500 glass and 504 loft configurations. The CLT tests vary shape, direction of travel, nosing position, nosing and width. For glass, the actual nosing distance, glass package thickness and width are measured among others. For loft stairs, the 63 usable FAKRO openings are tested in four working positions at two selected heights. These are local software tests. The table above counts only the external source examples.

The raw factory PDFs and project photos remain with the publishers. For online sources, the download policy can change. The municipal Sydney drawing was investigated via the public document index; on direct download the municipality returned HTTP 403. The scripts in the source folders describe the selection. The collectors for Swiss Dwellings and Berlin use the original `geometries.csv` and the full EPSG:25833 GeoJSON of the WFS as input respectively. The source coordinates were moved per object to a local origin and converted to millimetres. The Swiss derived data fall under CC BY 4.0.
