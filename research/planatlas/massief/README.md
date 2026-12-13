# Concrete and cross-laminated timber

The records refer to the original sheet or CAD file. For shared PDF sheets, `locator` identifies the drawn type, the row and the direction of travel. A table with available heights or widths for one sketch counts once. Left- and right-hand versions are included separately when the manufacturer draws both. A plan and a section of the same project stair together form one record.

For the PBM catalogue, the individual image files were requested. The pictograms and introductory sheets were skipped. The index uses the factory references, removes duplicate references and keeps the SHA-256 of every indexed sheet. For EDER, the index refers both to the DWG file and to the corresponding figure in the catalogue. [PBM catalogue](https://pbm.fr/catalogues-groupe-pbm/) · [EDER Fertigtreppen](https://www.eder.co.at/systembau/fertigtreppen/)

## Two dimension comparisons

Run `node research/planatlas/massief/check.mjs` from the main folder to check the dimensions of the Studio geometry and the IFC export.

| Component | Source | Open Stair Studio |
| --- | ---: | ---: |
| STR#1201 · concrete flight width | 1,200 mm | 1,200 mm |
| STR#1201 · going / riser height | 220 / 187.5 mm | 220 / 187.5 mm |
| STR#1201 · top tread height | 3,000 mm | 3,000 mm |
| STR#1201 · total concrete element length | 3,520 mm | 3,678 mm with the standard bearing blocks |
| Matt’s Place · horizontal run lower / upper | 3,048 / 1,016 mm | 3,048 / 1,016 mm |
| Matt’s Place · CLT plate depth at 254 mm going | 279.4 mm | 279.4 mm with 25.4 mm nosing |
| Matt’s Place · nominal CLT thickness | 104.775 mm | 104.775 mm |

For STR#1201, the IFC2X3 source was also read with IfcOpenShell. The main element is called `Trap met schrobranden` and is an `IfcSlab`. The world axes give bounds of 3,520 × 1,200 × 3,000 mm. The sixteen separate anti-slip strips lie 187.5 mm apart vertically. The standard connection details in Studio produce a longer casting mould. [Drawing on sheet 2](https://prefabbetononline.nl/storage/Standaard-trap-met-schrobranden-tekening.pdf#page=2) · [Source IFC](https://prefabbetononline.nl/storage/STR-trap-met-schrobranden-16-treden-1200-breed.ifc.zip)

For Matt’s Place, the test links the dimensioned plans to the manufacturer-independent connection detail of the architect. The test measures the rectangular profiles of all sixteen `IfcPlate` objects in the reopened IFC4 file and the points of all sixteen corresponding IFCX meshes. The plate thickness and depth follow directly from the specified inch dimensions. The 6.35 mm nosing radius is stated with the source dimensions. The geometry comparison treats the nominal plate outline. [Matt’s Place, A-402](https://static1.squarespace.com/static/5e67cff795469c229ef394da/t/604562e59065016966e424f0/1615160046598/Matt%27s%2BPlace%2BSpokane%2BDrawings.pdf#page=22) · [A-605](https://static1.squarespace.com/static/5e67cff795469c229ef394da/t/604562e59065016966e424f0/1615160046598/Matt%27s%2BPlace%2BSpokane%2BDrawings.pdf#page=28)

The CLT category comprises demonstrable cross-laminated timber in the stair itself, including plates, stair stringers and hybrid timber-concrete constructions. The material substantiation is stated per record. The supplementary oblique workshop photo of the FHS module shows the connection of the displaced treads to the inner walls. It falls outside the plan count. [Japan CLT Association](https://clta.jp/document/detail/cltkaidancase/) · [FHS module, sheet 4](https://www.fhs-treppen.de/flyer/FHS_Fertig-Treppen_Brettsperrholz.pdf#page=4)

## Public construction models

The model *Colle degli Ulivi – Scala Rev01* by Evolood Timber Engineering is tagged by the author as CLT and XLAM. The GLB copy in Objaverse has the same model ID. The orthogonal projection is rebuilt from the published triangular faces of sixteen tread plates. Each plate counts as part of one stair. The normalised rings preserve the shape ratios. The source gives no verifiable construction scale. [Plan view](evolood-plan.svg) · [Model and author](https://sketchfab.com/3d-models/colle-degli-ulivi-scala-rev01-b1a28c23fe644c22ae84f53b733ad3be) · [Source file](https://huggingface.co/datasets/allenai/objaverse/resolve/main/glbs/000-033/b1a28c23fe644c22ae84f53b733ad3be.glb) · [License CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

For this route, the 142 public models of the manufacturer were searched by stair name and material tags. Five other stair models mention only wood. Dlubal documents the CLT execution and RFEM analysis of Naikoon with photos and a calculation model image. No source model was found on that project page with which an independent plan can be checked. The CAD and BIM tabs at Red Stag are marked as unavailable. Stora Enso describes available BIM objects for walls and floors. [Dlubal Naikoon](https://www.dlubal.com/en/downloads-and-information/references/customer-projects/001131) · [Red Stag](https://www.eboss.co.nz/library/red-stag-timberlab/red-stag-clt-stairs) · [Stora Enso BIM Library](https://www.storaenso.com/products/wood-products/bim-toolbox)

## Stairs in architectural archives

At La Balma, the plan by Lacol links the two flights next to the lift to the CLT stair photographed by EGURALT. At La Borda, Lacol’s construction photo of the prefabricated main stair element links the material choice to access to the first floor. Both housing cooperatives are in Barcelona and each has its own design. [La Balma, figure 8](https://eguralt.eu/wp-content/uploads/2022/03/E_1_5_1_PARCIAL_EstudioDetallado7Edificios_compressed-1_compressed-1.pdf#page=96) · [La Balma, figure 36](https://eguralt.eu/wp-content/uploads/2022/03/E_1_5_1_PARCIAL_EstudioDetallado7Edificios_compressed-1_compressed-1.pdf#page=124) · [La Borda, figure 10](https://eguralt.eu/wp-content/uploads/2022/03/E_1_5_1_PARCIAL_EstudioDetallado7Edificios_compressed-1_compressed-1.pdf#page=60) · [La Borda, construction photo Lacol](https://thisispatio.es/una-casa-grande-lacol/)

For the residential building in Cervia, the manufacturer gives a section of the CLT load-bearing plates under the timber treads. Figure 6.36 shows the original plans of the four residential floors. The stair core is one design preference. [Giada Formichetti and XLAM Dolomiti, figures 6.4b and 6.36](https://iris.uniroma1.it/retrieve/ff65323b-2ed1-4c64-a2a3-9a6ae40a790e/Tesi_dottorato_Formichetti.pdf)
