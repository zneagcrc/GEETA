# VEERG 1.2.1.2

**Download:** the workbooks are attached to the [GitHub release VEERG_1.2.1.2](https://github.com/zneagcrc/GEETA/releases/tag/VEERG_1.2.1.2). `VEERG_1.2.1.2.zip` there holds the workbooks, data and manifest in one file; `VEERG_1.2.1.2_tests.zip` holds the test set.

Based on VEERG Version 1.2 Method Guidance and Common Requirements Framework

_Released 2026-12-16. Supersedes 1.2.1.1._

## What is in this folder

- `Modules/` - 23 per-chapter VEERG calculation workbooks, lambda-expanded
  (the VEERG equation functions are inlined, so each workbook calculates on its
  own without the Excel Labs / Advanced Formula Environment add-in).
- `Enterprises/` - 11 whole-farm enterprise workbooks, same treatment.
- `generated-sourcedata/` - 23 source-data lookup tables as JSON.
- `manifest.json` - SHA-256 of every workbook and data file in this release.
- `VEERG_1.2.1.2_tests.zip` (on the GitHub release) - the test set for comparing other VEERG-based calculators with these workbooks: test inputs and expected results (`Test/`), input labels (`InputFields/`), the VEERG equation files (`Modules/<Module>/*.xlf`) and the generated test workbooks (`TestExcel/`), plus JSON Schemas for the test inputs and results (`Schemas/`, see `Schemas/README.md`). Unzip it into the same folder as `VEERG_1.2.1.2.zip`.

## Not in this version

These workbooks are still being developed and were left out of this release:

- `3_6_Enteric_OtherLivestock`
- `4_7_ManureManagement_OtherLivestock`
- `Enterprise_PlantingAndClearing`

## Changelog

### 1.2.1.2 - 2026-12-16

Three new enterprises, one results figure per row in the enterprise results, and a reworked perennial woody crop calculation. Two LULUCF fixes change enterprise results.

- **New enterprises:** `Enterprise_CroppingSugar` (a 100 ha rain-fed cane farm near Mackay, Qld), `Enterprise_HorticultureAnnual` (150 ha of irrigated vegetables in the Lockyer Valley, Qld) and `Enterprise_HorticulturePerennial` (a 40 ha apple orchard at Batlow, NSW). Each comes populated with its test scenario. The scenarios are described in `Test/Enterprises/<enterprise>/Scenario_*.md`. The crop type list in `6_AgriculturalResidue` and the Grains enterprise gains "Perennial horticulture" and "Annual horticulture".
- **Enterprise results - selected method:** the Method 1 and Method 2 result columns on `Results - Inventory year` are replaced by one figure per row. A "Chosen estimation method" select on each row picks the method. A blank select means Method 1. The selects are inputs, in four new tables (`X_Table_ResultsInventoryYear_SelectedMethod_Scope1`, `_Scope2`, `_Scope3`, `_LULUCF`). `Results - Product EI` shows one emissions intensity per product.
  - **Result names:** `Result_Enterprise_{Scope1,Scope2,Scope3,Gross,LULUCF,Net}_Method1` and `_Method2` become `..._SelectedMethod`. `X_Cell_ResultsProductEI_*_Method1` and `_Method2` become `..._SelectedMethod`. New product EI cells `..._Net_ExcludeReveg_SelectedMethod` give net intensity without revegetation removals (not in Poultry). New results: `Result_Enterprise_Scope2_Method1_MarketBased`, `Result_Enterprise_Scope3_Method1_MarketBased` and `Result_Enterprise_HarvestedWood_Method1`. Dairy also loses its old per-product planting and clearing results.
  - **Whole-of-production-cycle inputs:** `Input - Enterprise` has a new table, `X_Table_Enterprise_WholeOfProductionCycleInputs`, with gross, net and net-excluding-revegetation columns.
  - **Dairy:** `X_Cell_Enterprise_SelectedProductionAmountMethod` picks the Method 1 or Method 2 milk production for the intensity. A blank select means Method 1.
  - **LULUCF totals:** the LULUCF total now includes the rows that only had a Method 2 figure (VEERG 16.2.1.2 and 16.2.1.4), so it equals the old Method 2 total. In most test scenarios LULUCF and net emissions are 5,936.04 t CO2-e higher than the old Method 1 figures.
- **Perennial woody crops (LULUCF 16.6, Perennial horticulture enterprise):**
  - **Plantings:** `Table_Input_PerennialCropPlantings` now holds one row per block, with `AreaPlantedAndCleared` (replaces `AreaPlanted`) and the planned `RotationEndClearingDate`. The years since planting and the age at the end of the rotation are calculated. A block is cleared in the inventory year when its rotation end date falls in that year. The separate clearing table, `Table_Input_PerennialCropClearing`, is removed.
  - **Crop selects:** the crop category and crop type cells are renamed `X_Cell_Crop_PerennialCropCategory` and `X_Cell_Crop_PerennialCropType`.
  - **Clearing emissions:** under Method 2, biomass at clearing uses the removal rate from the chosen approach (stem density, or measured biomass at maturity), and the age at clearing counts up to the crop's maturity age at most (VEERG 16.6.1.4).
  - **Rotation averages:** removals and emissions are also averaged over each block's full rotation, for Method 1 and Method 2 (`VEERG_16_6_1_1__1_..._Result_Method1_RotationAverage` / `_Method2_RotationAverage` and the 16.6.1.3 equivalents). These averages feed only the product emissions intensity. The inventory-year LULUCF results still use the inventory-year removals and emissions. Method 1 uses only the crop's maturity age, so it is coarse. In the test scenarios the averaged removals and emissions are equal and net to zero.
- **Fix - wildfire exclusion:** "Exclude wildfires from estimation" (`X_Cell_EmissionsFromClearing_ExcludeWildfires`, now on `Input - Planting and clearing`) did not remove wildfire from the biomass burning totals (VEERG 16.2.1.4). It now does, in the LULUCF module and in every enterprise. `Table_Input_AssignEmissionsFromBiomassBurning` gains a calculated column, `CO2EEmissionsBasedOnWildfireExclusion`, that gives 0 for wildfire rows when the setting excludes them. In the LULUCF test, CH4 from burning falls from 2.921 to 0.760 t and N2O from 0.054 to 0.014 t. In the enterprise scenarios, LULUCF and net emissions fall by 71.08 t CO2-e.
- **Fix - leaching from clearing (product EI):** `Emissions for product EI` looked up each clearing's leaching and runoff two rows below the `16.4.1.1 Leaching and runoff` table, so the first two clearings got 0. The planting and clearing total for product EI rises by 0.238 t CO2-e in the LULUCF test and in the Pasture Beef (Southern), Pigs, Sugar and Perennial horticulture scenarios. The net intensities rise by that amount divided by production.
- **Schemas:** `Schemas/renames.json` lists the input changes since 1.2.1.1: the two crop select renames and the plantings and clearing table changes in LULUCF, the new tables in every enterprise, and the new crop types. Result name changes are listed above, not in `renames.json`.
- **Tests:** the LULUCF test scenario is rebuilt around the new plantings table. Expected results are updated for the wildfire and leaching fixes and the selected-method results. The rotation averages are added. 33 tests pass.

**Workbook changes since 1.2.1.1:**

- changed: `enterprises/Enterprise_CroppingCotton`
- changed: `enterprises/Enterprise_CroppingGrains`
- added: `enterprises/Enterprise_CroppingSugar`
- changed: `enterprises/Enterprise_Dairy`
- changed: `enterprises/Enterprise_Feedlot`
- added: `enterprises/Enterprise_HorticultureAnnual`
- added: `enterprises/Enterprise_HorticulturePerennial`
- changed: `enterprises/Enterprise_PastureBeef`
- changed: `enterprises/Enterprise_Pigs`
- changed: `enterprises/Enterprise_Poultry`
- changed: `enterprises/Enterprise_Sheep`
- changed: `modules/10_SolidWaste`
- changed: `modules/11_Wastewater`
- changed: `modules/12_SupplementaryCO2`
- changed: `modules/13_Scope3`
- changed: `modules/14_Electricity_Scope2`
- changed: `modules/16_LULUCF`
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

### 1.2.1.1 - 2026-12-04

A fix to the published Cotton enterprise workbook. Calculated results are unchanged from 1.2.1.

- **Cotton - Results labels:** in the published `Enterprise_CroppingCotton` workbook in 1.2.0 and 1.2.1, nine row labels on `Results - Inventory year` were blank: purchased electricity and total scope 2 (location-based), the Scope 3 heading, and the Scope 3 rows for seed, uncategorised other, fuel, purchased electricity, incoming freight and waste sent to treatment. The numbers next to them were correct. Two old named ranges on that sheet were treated as input tables, so the labels were cleared when the workbook was populated with its test scenario. Both names are removed and the labels are back.
- **Schemas:** `X_Table_Result_ActivityPeriodEmissions_RowsToCols` and `X_Table_Result_CarbonRemovalsFromPlantings_RowsToCols` are no longer in the Cotton schema. They were never real inputs. `Schemas/renames.json` lists them under `tablesRemoved`.
- **Tests:** no expected results changed.

Every workbook below shows as changed only because each one carries the release number on its Home sheet. Only Cotton's content changed.

**Workbook changes since 1.2.1:**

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
- changed: `modules/16_LULUCF`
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

### 1.2.1 - 2026-12-03

Fixes to Pasture Beef Scope 3 purchased livestock and to urea CO2. Results from 1.2.0 and earlier are affected.

- **Pasture Beef - purchased livestock:** in the Pasture Beef enterprise, the Scope 3 emission factors for purchased livestock (`15 Scope 3`) and the default factors shown on `Input - Custom scope 3 factors` were fixed numbers instead of lookups. They stayed at the factors for the workbook's example purchases (prime beef and manufacturing beef from WA), whatever class and source region were entered. They are looked up again. In the test scenarios, purchased livestock emissions fall from 860.8 to 528.6 t CO2-e (Southern) and from 59.4 to 43.3 t CO2-e (Northern), and Scope 3 by about a third and a quarter. This affects 0.0.0.7 and 1.2.0. The cause was an old copy of the Scope 3 animals table in the beef enteric and manure management workbooks, which displaced the real table when the enterprise was built; it is removed.
- **Fertiliser - urea CO2:** CO2 from urea in branded inorganic fertilisers counted the product's density twice ("Total applied (kg)" already includes it). Urea CO2 falls wherever a product's density is not 1: by 1 to 5% in the test scenarios. This affects `5_Fertiliser` and the Cotton, Grains, Dairy, Pasture Beef and Sheep enterprises. Custom fertiliser products were not affected.
- **Schemas:** in Pasture Beef, `DefaultEF` in the five custom Scope 3 livestock tables is calculated, not an input, as in the other enterprises. `Schemas/renames.json` lists it.
- **Tests:** expected results are updated for `5_Fertiliser` and the Cotton, Grains, Dairy, Pasture Beef (Southern and Northern) and Sheep enterprises. Only urea CO2, Pasture Beef purchased livestock and the totals and product emissions intensities that include them changed.

**Workbook changes since 1.2.0:**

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
- changed: `modules/16_LULUCF`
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

### 1.2.0 - 2026-12-03

Full LULUCF in every enterprise, reworked product emissions intensity inputs, and a fix to the published (expanded) workbooks.

- **LULUCF in the enterprises:** every enterprise now carries the Chapter 16 LULUCF inputs in place of the old planting removals table (`Table_Input_Enterprise_PlantingRemovals`). They cover planting instances and growth pauses, clearing of plantings and other vegetation, wildfire events and planned burns, and FullCAM results (woody carbon stock change, clearing emissions allocation, SOC loss from clearing, biomass burning, harvested wood products). Three tables assign emissions or removals from plantings, from burning debris after clearing and from biomass burning to the enterprise. New settings: `X_Cell_EmissionsFromClearing_IncludeSavannaBurning`, `..._FractionSavannaBurningAssigned`, `..._ExcludeWildfires`, `..._StartDateInventoryYearPreviouslyReported` and `X_Cell_PlantingClearing_IBRA7Region`. Pasture Beef also takes SavCAM results (annual emissions, carbon stock change). Harvested wood products and the clearing product-EI allocation (VEERG Table 16.27) are not yet calculated.
- **LULUCF module:** adds the FullCAM biomass burning and planting instances tables and the four clearing settings above; the clearing emissions allocation and woody carbon stock change tables are restructured.
- **Product emissions intensity:** the enterprise allocation inputs are reworked.
  - Cotton: lint and cottonseed allocation are entered as `X_Cell_ProductEI_Allocation1_Product1` / `_Product2`; the lint and cottonseed sold percentages and the income-from-lint input are removed. The mass of other residue removed is in tonnes.
  - Grains: the grain sold / used as feed and baled hay sold / used on farm percentages are removed.
  - Feedlot, Pigs, Poultry: manure produced and the percent sold / used as fertiliser on farm are replaced by one input, `X_Cell_Enterprise_ManureSold`.
  - Pasture Beef, Sheep, Dairy: Method 2 liveweight grown, manure produced, milk produced and fat-and-protein-corrected milk inputs are removed; they are calculated.
- **Electricity:** the market renewable power percentages (RPP, JRPP) are constants, not inputs; the input cells are removed from Scope 3 and every enterprise.
- **Sheep:** the wool production table gains head shorn.
- **Fix - published workbooks:** when the VEERG functions were inlined, an empty text result in the source data was written as a blank cell. Lookups then returned 0 instead of an empty value, so branded fertilisers with no listed urea or ammonia source got a zero emission factor and purchased-fertiliser Scope 3 emissions were understated (the Pasture Beef scenario: 58.5 instead of 117.4 t CO2-e). Workbooks published in 0.0.0.7 and earlier are likely affected wherever such products are used. The repository workbooks were never affected.
- **Enterprise workbooks come populated:** each published enterprise workbook holds its test scenario (Pasture Beef: the Southern scenario), written and checked against the expected results at release.
- **Tests:** the enterprise tests are replaced by realistic whole-farm scenarios (Pasture Beef has Southern and Northern). The Sheep and Pasture Beef scenarios include lick blocks and tags; the Poultry scenario has birds in all three classes and egg production.
- **Schemas:** date inputs take ISO dates (`YYYY-MM-DD`), including `X_Cell_Enterprise_ProductionTimeframeStart` / `End`, which were Excel date serials. Yes/No select columns in matrix tables carry `x-unit: "boolean"`. `Schemas/renames.json` lists the input changes since 0.0.0.7 (no renames).
- **Versioning:** releases use three-part versions (`MAJOR.MINOR.PATCH`) from 1.2.0.

**Workbook changes since 0.0.0.7:**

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
- changed: `modules/16_LULUCF`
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

### 0.0.0.7 - 2026-11-27

- **LULUCF (new):** the Chapter 16 LULUCF module is published for the first time. It covers FullCAM results (woody carbon stock change, clearing emissions allocation, SOC loss from clearing, biomass burning, harvested wood products), SavCAM results (annual emissions, carbon stock change) and perennial woody crops (plantings, clearings, removals and clearing emissions, with a choice of Method 2 estimation approach: stem density or directly measured biomass). The harvested wood products calculations are not yet complete in this release.
- **Manure management (Dairy, Feedlot, Pigs, Poultry):** the per-system "manure removed" destination tables are replaced by one input per livestock type, `X_Cell_<Livestock>_FractionManureRemoved`.
- **Pigs manure:** stage 2 pathways that aren't physically possible are removed. Deep litter can no longer flow to an anaerobic lagoon, a covered digester lagoon or pit storage, and those systems can no longer flow to deep litter.
- **Dairy:** Method 1 time in each production system is now calculated, not entered.
- **Cotton enterprise:** economic allocation now defaults to 83% lint and 17% cottonseed (VEERG Common Requirements Framework 10.3). Previously both used 0.8. The `X_Cell_Enterprise_PercentIncomeFromCottonseed` input is removed.
- **Sheep:** source data adds the fraction of dry matter in clean wool (0.84, NIR 2024) and the fraction of protein in clean wool dry matter (1.0, CRF 10.3) for the wool/liveweight protein allocation.
- **Enterprises:** a custom pasture yield can now be entered. All enterprises are rebuilt against the updated modules.
- **Tests:** GeetaInternal test results added. The Dairy Method 1 time-in-system values are removed from the test fixtures, since they are now calculated. `Schemas/renames.json` lists the input changes since 0.0.0.6 (13 removed, 17 added, no renames).

**Workbook changes since 0.0.0.6:**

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
