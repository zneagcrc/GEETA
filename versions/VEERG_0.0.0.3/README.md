# VEERG 0.0.0.3

**Download:** the workbooks are attached to the [GitHub release VEERG_0.0.0.3](https://github.com/zneagcrc/GEETA/releases/tag/VEERG_0.0.0.3). `VEERG_0.0.0.3.zip` there holds the workbooks, data and manifest in one file; `VEERG_0.0.0.3_tests.zip` holds the test set.

This version includes various updates in every module adn enterprise, based on differences from VEERG pre-release documents to VEERG soft aunch documents versions 1.0 and 1.1.

_Released 2026-11-04. Supersedes 0.0.0.2._

## What is in this folder

- `Modules/` - 22 per-chapter VEERG calculation workbooks, lambda-expanded
  (the VEERG equation functions are inlined, so each workbook calculates on its
  own without the Excel Labs / Advanced Formula Environment add-in).
- `Enterprises/` - 8 whole-farm enterprise workbooks, same treatment.
- `generated-sourcedata/` - 19 source-data lookup tables as JSON.
- `manifest.json` - SHA-256 of every workbook and data file in this release.
- `VEERG_0.0.0.3_tests.zip` (on the GitHub release) - the test set for comparing other VEERG-based calculators with these workbooks: test inputs and expected results (`Test/`), input labels (`InputFields/`), the VEERG equation files (`Modules/<Module>/*.xlf`) and the generated test workbooks (`TestExcel/`). Unzip it into the same folder as `VEERG_0.0.0.3.zip`.

## Not in this version

These workbooks are still being developed and were left out of this release:

- `3_6_Enteric_OtherLivestock`
- `4_7_ManureManagement_OtherLivestock`
- `Enterprise_EnvironmentalPlantings`
- `Enterprise_HorticulturePerennial`

## Changelog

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
