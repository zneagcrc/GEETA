# VEERG 0.0.0.6

**Download:** the workbooks are attached to the [GitHub release VEERG_0.0.0.6](https://github.com/zneagcrc/GEETA/releases/tag/VEERG_0.0.0.6). `VEERG_0.0.0.6.zip` there holds the workbooks, data and manifest in one file; `VEERG_0.0.0.6_tests.zip` holds the test set.

Dairy milk production entered as annual litres; Dairy sump and dispersal solids separation; Pigs manure management stage 2 pathways reworked; Fertiliser added to the Sheep enterprise; town gas removed from fuel.

_Released 2026-11-23. Supersedes 0.0.0.5._

## What is in this folder

- `Modules/` - 22 per-chapter VEERG calculation workbooks, lambda-expanded
  (the VEERG equation functions are inlined, so each workbook calculates on its
  own without the Excel Labs / Advanced Formula Environment add-in).
- `Enterprises/` - 8 whole-farm enterprise workbooks, same treatment.
- `generated-sourcedata/` - 23 source-data lookup tables as JSON.
- `manifest.json` - SHA-256 of every workbook and data file in this release.
- `VEERG_0.0.0.6_tests.zip` (on the GitHub release) - the test set for comparing other VEERG-based calculators with these workbooks: test inputs and expected results (`Test/`), input labels (`InputFields/`), the VEERG equation files (`Modules/<Module>/*.xlf`) and the generated test workbooks (`TestExcel/`), plus JSON Schemas for the test inputs and results (`Schemas/`, see `Schemas/README.md`). Unzip it into the same folder as `VEERG_0.0.0.6.zip`.

## Not in this version

These workbooks are still being developed and were left out of this release:

- `16_LULUCF`
- `3_6_Enteric_OtherLivestock`
- `4_7_ManureManagement_OtherLivestock`
- `Enterprise_EnvironmentalPlantings`
- `Enterprise_HorticulturePerennial`

## Changelog

### 0.0.0.6 - 2026-11-23

- **Dairy:** milk production is entered as annual litres (`X_Cell_Dairy_MilkProductionAnnual`) and lactation days (`X_Cell_Dairy_MilkLactationDays`); the daily amount is now calculated. The sump and dispersal system in the milking shed and on the feed pad can now have solids separated (`..._SumpAndDispersal_SolidsSeparated`, with an amount separated under Method 2).
- **Pigs manure:** each stage 2 system and its destinations gain a solid storage row. The stage 2 pathways from drylot and from solid storage are now calculated rather than entered, and the drylot and deep litter solids separation inputs are removed.
- **Fuel:** town gas is removed from Fuel and Scope 3. Natural gas (via pipeline) remains for stationary use, with the metropolitan location input (`X_Cell_Fuel_IsMetroLocation`); the contractors' location input is removed.
- **Sheep enterprise:** now includes the Fertiliser module.
- **Fertiliser:** the example inorganic fertiliser applications changed (products, amounts purchased, rates).
- **Tests:** test runs now clear every workbook input before writing a scenario, so values a test does not supply can no longer leak in from the workbook; test inputs were completed where they relied on workbook values. Scope 3's default scenario now includes custom (Method 2) emission factors. Fuel has new natural gas scenarios (metro and non-metro); duplicate Pigs manure scenarios were removed. `Schemas/renames.json` lists the input changes since 0.0.0.5.

**Workbook changes since 0.0.0.5:**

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

### 0.0.0.5 - 2026-11-19

- **Scope 3:** a new `Input - Custom scope 3 factors` sheet lets users enter their own (Method 2) emission factors for purchased livestock, feed, fertiliser, agrichemicals, packaging and other goods. It is in the Scope 3 workbook and every enterprise. Other livestock purchases now take a purchase class. Calcium nitrate (0.749) and the truck and rail freight factors are updated.
- **Dairy manure:** solids separation applies only to the anaerobic lagoon, at a fixed 0.20 under Method 1.
- **Feedlot:** long-fed dry matter digestibility default is 0.81.
- **Electricity:** the two market renewable-percentage inputs are removed.
- **Fixes:** Sheep with no lambs, a Fertiliser divide-by-zero, and several CO2e result names. The navigation menu now stays fixed in column A.
- **Tests:** new NIR-alignment scenarios for enteric, manure, fertiliser and Scope 3; `Schemas/renames.json` lists test-format changes since 0.0.0.4.

**Workbook changes since 0.0.0.4:**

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
- not in this version: `modules/16_LULUCF`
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

### 0.0.0.4 - 2026-11-17

JSON Schemas for test inputs and results; percent inputs as numbers, reporting-month keys, test fixes.

**Workbook fixes:**

- Percent-formatted inputs are now plain numbers: a fraction from 0 to 1, or a percent from 0 to 100 where the unit says percent.
- Scope 3 lime: the total columns are in kg, and a duplicated Ãƒâ€”1000 conversion was removed.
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
