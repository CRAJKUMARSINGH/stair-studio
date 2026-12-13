# Timber stairs in plan view

The [execution comparison of timber stairs](uitvoeringsvergelijking.html) places the seven timber flight shapes from Trapontwerp, the classic entry and the additional timber versions beside original manufacturer models, project photos and dimension sheets. Open the HTML in a browser to view the figures and source links. The linked .oss.json projects are editable in Studio. The dimension comparison of the floor connection includes both stringer profiles, the tread boards, the nosing piece and the risers of the open and closed De Vries spiral stair.

With `npm run verify:praktijk`, the model checks and the currency of the comparisons can be tested. After a change, `node research/planatlas/wood/vergelijk-uitvoering.mjs` recreates the HTML. [Source measurements of seven IFC files](praktijkplattegronden.json) · [Bearings and landings](bordes-praktijk.md) · [Foreparts of displaced stairs](winders-praktijk.md) · [Timber access stairs](houten-componenten-praktijk.md)

The atlas contains 1,341 traceable drawings, including 213 spiral stairs. For each record, `url` opens the original PDF sheet or the built project. For project photos and drawings from Pear Stairs, `assetUrl` opens the selected plan view directly.

| Publisher | Drawings | Origin |
|---|---:|---|
| Stairplan | 615 | Separate dimension sheets from 30 published PDF catalogues, including separately drawn directions of travel and railing versions. [Manufacturer overview](https://www.stairplan.com/stairplans.htm) |
| Pear Stairs | 726 | Selected plan views from the project galleries of 663 completed stair projects. [Manufacturer project register](https://www.pearstairs.co.uk/casestudies/) |

The 615 catalogue drawings comprise 263 stairs with two quarter landings, 110 with two displaced quarters, 72 with a quarter landing, 51 spiral stairs, 40 with compact displaced quarter, 40 with standard displaced quarter and 39 with a half-landing. A separately published left- or right-hand version can have the same outside dimensions. For the project galleries, the drawings were assessed in plan view and identical rasters and identical normalised images were deduplicated. The source note states which material the manufacturer names for the flight, treads, risers or stringers.

## Comparing the software with the drawings

`node research/planatlas/wood/verify-straight.mjs` reads two calibration sheets from the Stairplan S series and checks the projection of the real tread contours and the storey height on the following eleven drawings. The eleven designs contain 88 treads in total. The largest deviation is 0.000 mm.

`node research/planatlas/wood/verify-schedules.mjs` compares the pitch angle from the Open Stair Studio calculation core with the angle on 259 project drawings. On 257 sheets, the pitch angle from the stated riser height and going agrees within 0.04°. On 253 sheets, a whole number of equal risers fits the specified storey height within 0.06 mm per riser. The seven drawings with a deviation in at least one comparison were checked separately against the original dimension sheet. The script lists the differences and the source. For this comparison, only the dimensions of the flight were examined.

The Start example **Half turn with landing · Stairplan** uses a flight width of 858 mm, 62 mm of space between the flights and a landing depth of 864 mm. The first return tread lies 40 mm closer to the back of the landing than the riser line of the incoming flight. The two printed length dimensions of S5HL6N are 1,979 and 2,192 mm clockwise and counter-clockwise. From the lower nosing, the six return nosings lie successively at 1,155, 932, 709, 486, 263 and 40 mm. The landing is at 1,200 mm. The going of 223 mm and the nosing of 30 mm come from the straight S series. [Left, sheet 6](https://www.stairplan.com/stair-plan-pdfs/Stair-layouts-lh-half-landing-no-handrails.pdf#page=6) · [Right, sheet 6](https://www.stairplan.com/stair-plan-pdfs/Stair-layouts-rh-half-landing-no-handrails.pdf#page=6)

`node research/planatlas/wood/verify-half-landing.mjs` opens the example project and compares all eleven tread nosings with the two source sheets. The script measures from the entry and from the back edge of the landing. The largest deviation for the six upper treads is 2.13 and 2.54 mm respectively. One pixel on those sheets is 1.97 mm. Astra independently measured the nosings in the reopened IFC4 models and found a maximum difference of 1.97 mm with his reading of the line centres.

The check also includes 18 other dimension sheets from the two series. For those, only the direction of travel and the landing level change. Both printed length dimensions are correct on all twenty sheets. The permitted deviation on the grid lines is 3 mm on the two reference sheets and two original image points on the other sheets. An exceedance makes the regular test suite fail. [Measurement result per tread](halfslag-vergelijking.png) · [Source measurements of twenty dimension sheets](half-landing-stations.json)

## Rebuilding the source register

Run the following commands from the project folder. The first three commands reuse the temporary source files once they are available. Images, PDFs and OCR intermediate results are stored in the system temp folder under `oss-planatlas-wood`.

```sh
uv run --python 3.12 --with pymupdf --with pillow --with tesserocr --with beautifulsoup4 python research/planatlas/wood/stairplan.py
uv run --python 3.12 --with requests --with beautifulsoup4 --with pillow python research/planatlas/wood/pear.py
uv run --python 3.12 --with pillow --with tesserocr python research/planatlas/wood/pear-dimensions.py
uv run --python 3.12 python research/planatlas/wood/merge.py
uv run --python 3.12 --with pymupdf --with pillow --with numpy python research/planatlas/wood/measure-half-landings.py <folder-with-the-two-half-landing-pdfs>
```

`pear-review.json` keeps the visual assessment per source image. Newly found images enter the register only after this assessment.
