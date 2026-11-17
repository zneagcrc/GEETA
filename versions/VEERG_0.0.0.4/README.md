# VEERG 0.0.0.4

**Download:** the workbooks are attached to the [GitHub release VEERG_0.0.0.4](https://github.com/zneagcrc/GEETA/releases/tag/VEERG_0.0.0.4). `VEERG_0.0.0.4.zip` there holds the workbooks, data and manifest in one file; `VEERG_0.0.0.4_tests.zip` holds the test set.

Still based on the VEERG soft launch documents (versions 1.0 and 1.1). Adds JSON Schemas for the test files and changes the test-input format; workbook calculations are unchanged except for the fixes listed in the changelog below.

_Released 2026-11-17. Supersedes 0.0.0.3._

## What is in this folder

- `Modules/` - 23 per-chapter VEERG calculation workbooks, lambda-expanded
  (the VEERG equation functions are inlined, so each workbook calculates on its
  own without the Excel Labs / Advanced Formula Environment add-in).
- `Enterprises/` - 8 whole-farm enterprise workbooks, same treatment.
- `generated-sourcedata/` - 19 source-data lookup tables as JSON.
- `manifest.json` - SHA-256 of every workbook and data file in this release.
- `VEERG_0.0.0.4_tests.zip` (on the GitHub release) - the test set for comparing other VEERG-based calculators with these workbooks: test inputs and expected results (`Test/`), input labels (`InputFields/`), the VEERG equation files (`Modules/<Module>/*.xlf`) and the generated test workbooks (`TestExcel/`), plus JSON Schemas for the test inputs and results (`Schemas/`, see `Schemas/README.md`). Unzip it into the same folder as `VEERG_0.0.0.4.zip`.

## Not in this version

These workbooks are still being developed and were left out of this release:

- `3_6_Enteric_OtherLivestock`
- `4_7_ManureManagement_OtherLivestock`
- `Enterprise_EnvironmentalPlantings`
- `Enterprise_HorticulturePerennial`

## For calculator providers

If you compare another VEERG-based calculator with these workbooks using the test set
(`VEERG_0.0.0.4_tests.zip`, for example with geeta-comparison-tool):

- **The test-input format changed** (`toolingContract` is now 2):
  - No input takes a percent string such as `"20%"`. An input in percent takes a number from 0 to 100; every other former percent input takes a fraction from 0 to 1.
  - Monthly tables are keyed `Month1` to `Month12`, counted from the reporting start date (`X_Cell_Site_StartDate`), not by calendar month name.
  - Many input and table keys were renamed to match the workbook headers.
- **`Schemas/`** (new in the tests zip) has a JSON Schema for every module and enterprise test input and for every results file: units, VEERG equation links, options, roles, table dimensions and sum groups. `Schemas/README.md` explains the keywords.
- **`Schemas/renames.json`** lists every change to the test-input format since 0.0.0.3: renamed, removed and added inputs, inputs whose unit changed, and select inputs whose options changed. The schemas carry the same old names as `x-renamed-from`.

## Changelog

### 0.0.0.4 - 2026-11-17

JSON Schemas for test inputs and results; percent inputs as numbers, reporting-month keys, test fixes.

**Workbook fixes:**

- Percent-formatted inputs are now plain numbers: a fraction from 0 to 1, or a percent from 0 to 100 where the unit says percent.
- Scope 3 lime: the total columns are in kg, and a duplicated ×1000 conversion was removed.
- Dairy and Pasture Beef enterprises: the enteric calculations refer to inputs by name instead of cell position, so they read the right cells when the enterprise uses the manure module's input sheet.
- Organic fertiliser: the manure source is chosen by animal type, and its nitrogen content is looked up from that choice.
- Drop-down lists that pointed at renamed tables were fixed: the Pigs production system, manure application production system and irrigation method, and the Pigs livestock sales class.
- Beef Feedlot enterprise: unused Pasture Beef input and calculation sheets were removed.
- New module: `16_LULUCF`.

**Workbook changes since 0.0.0.3:**

- changed: `enterprises/Enterprise_CroppingCotton`
- changed: `enterprises/Enterprise_CroppingGrains`
- changed: `enterprises/Enterprise_Dairy`
- changed: `enterprises/Enterprise_Feedlot`
- changed: `enterprises/Enterprise_PastureBeef`
- changed: `enterprises/Enterprise_Pigs`
- changed: `enterprises/Enterprise_Poultry`
- changed: `enterprises/Enterprise_Sheep`
- changed: `modules/10_SolidWaste`
- changed: `modules/11_Wastewater`
- changed: `modules/12_SupplementaryCO2`
- changed: `modules/13_Scope3`
- changed: `modules/14_Electricity_Scope2`
- added: `modules/16_LULUCF`
- changed: `modules/3_1_Enteric_Feedlot`
- changed: `modules/3_2_Enteric_BeefPasture`
- changed: `modules/3_3_Enteric_Dairy`
- changed: `modules/3_4_Enteric_Sheep`
- changed: `modules/3_5_Enteric_Pigs`
- changed: `modules/4_1_ManureManagement_Feedlot`
- changed: `modules/4_2_ManureManagement_BeefPasture`
- changed: `modules/4_3_ManureManagement_Dairy`
- changed: `modules/4_4_ManureManagement_Sheep`
- changed: `modules/4_5_ManureManagement_Pigs`
- changed: `modules/4_6_ManureManagement_Poultry`
- changed: `modules/5_Fertiliser`
- changed: `modules/6_AgriculturalResidue`
- changed: `modules/7_RiceCultivation`
- changed: `modules/8_Fuel`
- changed: `modules/9_Refrigerants`
- changed: `modules/Common`

### 0.0.0.3 - 2026-11-04

_TODO: summarise what changed._

**Workbook changes since 0.0.0.2:**

- changed: `enterprises/Enterprise_CroppingCotton`
- changed: `enterprises/Enterprise_CroppingGrains`
- changed: `enterprises/Enterprise_Dairy`
- not in this version: `enterprises/Enterprise_EnvironmentalPlantings`
- changed: `enterprises/Enterprise_Feedlot`
- not in this version: `enterprises/Enterprise_HorticulturePerennial`
- changed: `enterprises/Enterprise_PastureBeef`
- removed: `enterprises/Enterprise_PastureBeef_Clean`
- added: `enterprises/Enterprise_Pigs`
- changed: `enterprises/Enterprise_Poultry`
- added: `enterprises/Enterprise_Sheep`
- removed: `enterprises/Enterprise_Swine`
- changed: `modules/10_SolidWaste`
- changed: `modules/11_Wastewater`
- changed: `modules/12_SupplementaryCO2`
- changed: `modules/13_Scope3`
- changed: `modules/14_Electricity_Scope2`
- changed: `modules/3_1_Enteric_Feedlot`
- changed: `modules/3_2_Enteric_BeefPasture`
- changed: `modules/3_3_Enteric_Dairy`
- added: `modules/3_4_Enteric_Sheep`
- added: `modules/3_5_Enteric_Pigs`
- removed: `modules/3_5_Enteric_Swine`
- not in this version: `modules/3_6_Enteric_OtherLivestock`
- changed: `modules/4_1_ManureManagement_Feedlot`
- changed: `modules/4_2_ManureManagement_BeefPasture`
- changed: `modules/4_3_ManureManagement_Dairy`
- added: `modules/4_4_ManureManagement_Sheep`
- added: `modules/4_5_ManureManagement_Pigs`
- removed: `modules/4_5_ManureManagement_Swine`
- changed: `modules/4_6_ManureManagement_Poultry`
- not in this version: `modules/4_7_ManureManagement_OtherLivestock`
- changed: `modules/5_Fertiliser`
- changed: `modules/6_AgriculturalResidue`
- changed: `modules/7_RiceCultivation`
- changed: `modules/8_Fuel`
- changed: `modules/9_Refrigerants`
- changed: `modules/Common`

### 0.0.0.2 - 2026-09-14

_TODO: summarise what changed._

**Workbook changes since 0.0.0.1:**

- changed: `enterprises/Enterprise_CroppingCotton`
- changed: `enterprises/Enterprise_CroppingGrains`
- changed: `enterprises/Enterprise_Dairy`
- changed: `enterprises/Enterprise_EnvironmentalPlantings`
- changed: `enterprises/Enterprise_Feedlot`
- added: `enterprises/Enterprise_HorticulturePerennial`
- changed: `enterprises/Enterprise_PastureBeef`
- changed: `enterprises/Enterprise_PastureBeef_Clean`
- changed: `enterprises/Enterprise_Poultry`
- changed: `enterprises/Enterprise_Swine`
- changed: `modules/10_SolidWaste`
- changed: `modules/11_Wastewater`
- changed: `modules/12_SupplementaryCO2`
- changed: `modules/13_Scope3`
- changed: `modules/14_Electricity_Scope2`
- changed: `modules/3_1_Enteric_Feedlot`
- changed: `modules/3_2_Enteric_BeefPasture`
- changed: `modules/3_3_Enteric_Dairy`
- changed: `modules/3_5_Enteric_Swine`
- changed: `modules/3_6_Enteric_OtherLivestock`
- changed: `modules/4_1_ManureManagement_Feedlot`
- changed: `modules/4_2_ManureManagement_BeefPasture`
- changed: `modules/4_3_ManureManagement_Dairy`
- changed: `modules/4_5_ManureManagement_Swine`
- changed: `modules/4_6_ManureManagement_Poultry`
- changed: `modules/4_7_ManureManagement_OtherLivestock`
- changed: `modules/5_Fertiliser`
- changed: `modules/6_AgriculturalResidue`
- changed: `modules/7_RiceCultivation`
- changed: `modules/8_Fuel`
- changed: `modules/9_Refrigerants`
- changed: `modules/Common`

### 0.0.0.1 - 2026-09-08

Baseline snapshot: repository restructure (Git LFS for workbooks, .xlf consolidated under Modules/, module workbooks under Excel/Modules/, stable filenames without _WIP_vNN).
