---
title: 'GeoDensityR: Generating density rasters from polygon and census data in R'
tags:
  - R
  - spatial analysis
  - rasterization
  - census data
  - population density
  - spatial epidemiology
authors:
  - name: Sahal Paladan
    orcid: 0009-0005-0120-128X
    affiliation: 1
  - name: Mohammed Mudassar Chanda
    orcid: 0000-0002-5727-8658
    corresponding: true
    affiliation: 1
affiliations:
  - name: ICAR-National Institute of Veterinary Epidemiology and Disease Informatics (ICAR-NIVEDI), Bengaluru, Karnataka, India
    index: 1
date: 6 November 2026
bibliography: paper.bib
---

# Summary

Census, survey and surveillance counts are usually published per administrative unit, whereas environmental covariates such as climate and vegetation are distributed as regular raster grids. `GeoDensityR` is an R package that bridges the two. It joins a table of values to a polygon layer by a shared key, computes each polygon's area on a reference ellipsoid, divides the value by that area to obtain a density, and writes the density into a raster of user-specified resolution. Inputs can be in-memory objects or file paths, and the output is a `SpatRaster` from the `terra` package [@terra] that can be stacked directly with other covariates.

# Statement of need

Area-normalized densities (for example animals per km^2^) are routinely needed as predictors in species distribution models, disease risk mapping and exposure assessment. In our own work on host-vector interfaces for tick-borne diseases, livestock counts reported per state had to be converted to density surfaces and aligned with climate rasters. Doing this by hand in R involves several error-prone steps: matching keys between a data frame and a polygon layer, handling unmatched or duplicated keys, computing areas, rasterizing, and keeping units consistent. Repeating them across species, years and regions leads to ad hoc scripts that are hard to reproduce.

`GeoDensityR` wraps these steps in one documented function, `generate_density_raster()`, which checks that the join and value columns exist and warns about unmatched keys. Polygon areas are computed on the ellipsoid rather than after projection to a planar coordinate system. For regions spanning many degrees of latitude and longitude, no single projection preserves area everywhere, so planar areas distort the denominator of the density; geodesic areas avoid having to choose a projection. It targets researchers who need scriptable, reproducible workflows rather than interactive GIS tools.

# State of the field

The `terra` package [@terra] provides the building blocks (`rasterize()`, `expanse()`), and `sf` [@sf] provides vector data handling and area calculation. A user can reproduce `GeoDensityR` by combining these functions by hand; the package adds no new low-level capability and relies on `terra` for all spatial operations. Its contribution is a validated, documented and tested workflow for one common task.

Related tools address different problems. The `areal` package [@areal] implements areal-weighted interpolation between two sets of polygons, and pycnophylactic interpolation [@tobler1979] produces smooth, mass-preserving surfaces from polygon counts. Both suit cases where counts must be redistributed across overlapping or finer-scale units. `GeoDensityR` instead assumes that density is uniform within each source polygon, and each raster cell takes the density of the polygon containing its centroid. This suits a covariate layer expressing the per-area intensity of an administrative-level count, and is deliberately not a dasymetric or mass-preserving method; users who need cell values that sum to the original totals should use the approaches above. We built a separate package because this scope is narrow and does not fit the aims of the interpolation packages.

# Software design

The main function takes a polygon layer (`spatial_target`), a data frame (`attribute_table`), the names of the key columns in each (`join_spatial`, `join_attribute`), the value column (`value_col`) and an output `resolution` in the units of the layer's coordinate reference system:

```r
library("GeoDensityR")
dens <- generate_density_raster(
  spatial_target  = vector_polygon_layer,
  attribute_table = demographic_dataframe,
  join_spatial    = "District_ID",
  join_attribute  = "ID",
  value_col       = "Total_Population",
  resolution      = 0.01
)
```

Internally the function (1) accepts a `terra` `SpatVector`, an `sf` object or a file path for the polygons, and a data frame or CSV path for the table, (2) joins the table to the polygons by key, ignoring case and surrounding whitespace, (3) computes polygon areas with `terra::expanse()`, (4) divides each value by the area of its polygon, and (5) rasterizes the result with `terra::rasterize()`, which assigns each cell the value of the polygon containing its centroid. Polygons that share a key share the value in proportion to their area, and polygons without a matching row receive `NA` with a warning. The result can optionally be written to a GeoTIFF or ASCII grid. The package imports only `terra` and base R packages, is distributed on CRAN (version 0.2.2, <https://doi.org/10.32614/CRAN.package.GeoDensityR>) under the MIT license, and has unit tests (`testthat`) and a vignette.

**Limitations.** Within each polygon the density is constant, so surfaces show sharp discontinuities at boundaries and no within-unit heterogeneity (for example uninhabited land). Cell values multiplied by cell area do not in general sum to the original counts (0.03% in our test at 0.05 degrees), and polygons smaller than a cell may be missed by the centroid rule.

# Research impact statement

As a demonstration we used `GeoDensityR` with state boundaries of India (a layer updated in January 2020, with Ladakh as a separate territory) [@tiwari2020] and state-level counts of cattle, buffalo, sheep and goats from the 20th Livestock Census [@pib2025], producing density surfaces at 0.05 degree resolution (\autoref{fig:livestock}). These layers are being used as host-density covariates in a project on climatic drivers of Crimean-Congo haemorrhagic fever and Kyasanur Forest disease risk.

![Area-normalized density surfaces (animals per km^2^) for (a) cattle, (b) buffalo, (c) sheep and (d) goats, generated with `GeoDensityR` from state-level counts of the 20th Livestock Census. Jammu and Kashmir and Ladakh share one value, because the census count covers both.\label{fig:livestock}](figure1.png)

**Population preservation.** Because each cell takes the density of the polygon containing its centroid, the sum of cell density multiplied by cell area can differ from the original total where polygon edges cut through cells. We checked this for cattle counts from the 20th Livestock Census on a 0.05 degree grid. The published table lists 36 States and Union Territories; we summed the rows for Dadra and Nagar Haveli and for Daman and Diu, which form one unit in the boundary layer, giving 35 rows. The layer has 37 polygons: Puducherry has two, and the table has no row for Ladakh, which became a separate Union Territory in October 2019, so we take the Jammu and Kashmir row to include it and let the two polygons share one key. The original total is 193,500,987 animals and the raster-derived total (cell density multiplied by ellipsoidal cell area) was 193,438,993, a difference of 61,994 animals (0.032%). For buffalo, sheep and goats the differences were 0.032%, 0.062% and 0.053%. `GeoDensityR` keeps the native `terra` behaviour rather than silently adjusting values; users who need exact totals can multiply the raster by $\omega = M_V / M_R$, which restores the national total but not those of individual states.

**Resolution sensitivity.** We repeated the analysis at four resolutions (\autoref{tab:resolution}); timings are medians of 10 runs on a Windows x86-64 workstation with 32 logical cores (R 4.6.0, `terra` 1.9.50, `GeoDensityR` 0.2.2). The population error was below 0.06% at every resolution and smallest at 0.01 degrees; because the centroid rule can add or drop cells at polygon edges, the error is signed and need not decrease monotonically. Run time changed little across a hundredfold range in cell count because most of it is a fixed cost: computing the ellipsoidal areas of the 37 polygons (about 1.15 million vertices) with `terra::expanse()` took a median of 0.60 s on its own, whereas the remaining steps, mainly rasterization, took about 0.12 s at 0.10 degrees and about 0.60 s at 0.01 degrees.

| Resolution (degrees) | Cells | Time (ms) | Population error (%) |
|:--------------------:|------:|----------:|---------------------:|
| 0.01                 | 2,906,037 | 1201.7 | 0.0007 |
| 0.025                | 464,926 | 850.2 | 0.0133 |
| 0.05                 | 116,220 | 763.0 | 0.0320 |
| 0.10                 | 29,050 | 721.0 | 0.0567 |

Table: Effect of grid resolution on non-empty cell count, median processing time over 10 runs and population error (cattle, 20th Livestock Census, India). \label{tab:resolution}

**Comparison with a hand-written `terra` script.** On the same machine, polygons, table and 0.05 degree grid, we compared `GeoDensityR` with an equivalent vectorized `terra` script (about ten lines of code). The two produced identical rasters, with similar median run times over 20 runs (755 ms and 764 ms). This is expected because `GeoDensityR` calls `terra` internally, so the package offers no speed advantage; its benefit is a single call with input checks and no user-managed intermediate objects.

**Status and reproducibility.** `GeoDensityR` was released on CRAN on 17 November 2026 and is checked there on Linux and Windows. The scripts and census table that reproduce the results above are in the repository (`paper/validation`).

# AI usage disclosure

Generative AI was used in this work. Claude (Anthropic), accessed through claude.ai in November 2026 (model: Claude Sonnet 5.5), was used to (1) convert and edit the manuscript into the JOSS format, including this text and the bibliography, (2) write and revise code, namely the 0.2.2 revision of `generate_density_raster()` (duplicate-key handling, input warnings and the coordinate-system check), the unit tests, the vignette, the README, the contributing guide, and the R and Python scripts used for the validation, and (3) suggest debugging and release steps. In earlier work on the original package code and on the earlier version of this manuscript, Gemini (Google; model: Gemini 4 Hydrogen) was used to correct code and to edit language and grammar. The authors reviewed the generated material and checked it by running the automated tests, `R CMD check` on Linux and on the CRAN Windows builder, an independent re-implementation of the population check in Python, and a rerun of all reported results with the released package.

# Acknowledgements

This work was supported by the Indian Council of Medical Research (ICMR) under the project "Identifying the association between climatic variables, CCHF, KFD and their vectors for the development of risk maps under present and future climate change scenarios using GIS, remote sensing and novel modeling approaches" (grant 6/9-7(331)/2023/ECD-II). We thank the Director of ICAR-NIVEDI, Bengaluru, for institutional and infrastructural support.

# References
