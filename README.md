Supplementary material: residual hills of the Basement Complex, southwestern Nigeria

inventories/  base-rule hill inventories from GLO-30, FABDEM, SRTM GL1 and AW3D30 (CSV and GeoPackage, EPSG:32631).
results/      tables behind the figures and numbers in the article. Files beginning rev_ belong to the revision analyses.
code/         analysis scripts in run order, with lib.py holding shared extraction functions.

The scripts are the working cells as run, not a packaged program. They share variables between steps,
expect the input elevation models and the geological map at the paths written in them, and save
intermediate arrays to a cache folder. Paths must be edited before they are run elsewhere.
Scripts 19 to 24 and the rev2_ helper files belong to the second revision; scripts 25 to 27 to the third;
scripts 28 to 31 to the fourth (rock-raster sensitivity, elevation-grid resampling check, geological raster
checks and bootstrap convergence). The 60-point visual check is listed in results/geology_check_points.csv.
bootstrap_algorithm.txt sets out the spatial block-weighted bootstrap step by step. Figure scripts omit the
internal styling helper, so fonts and spacing differ slightly when rerun.
Elevation models are not redistributed here; they are available from their providers.

Fifth revision: results/bootstrap_stephalving_gradients.csv gives the gradients for the 12 refits in which step
halving reached its limit. results/geology_check_points.csv now records why seven points were unresolved.
The visual check and the raster filtering are not an accuracy assessment against independent reference data.
These files are not deposited in a public repository and have no DOI.

Principal inventories: inventories/hills_GLO30, hills_FABDEM, hills_SRTM, hills_AW3D30 (.csv and .gpkg each).

Scripts that reproduce each table and figure (code/):
  Table 1   01_extract_base_inventories, 05_size_laws, 10_size_bootstrap
  Table 2   05_size_laws, 06_extraction_variants
  Table 3   09_segmentation (results/rev_segmentation.csv)
  Table 4   08_shape_orientation, 21_orientation_tables, 25_effects_relief_transitions
  Table 5   20_orientation_robustness, 21_orientation_tables
  Table 6   03_intensity_models, 07_grid_collinearity_margin
  Table 7   04_pair_ratio_thomas, 12_clustering_alternatives, 13_clustering_uncertainty, 19_primary_clustering
  Figure 1  17_figure_study_area
  Figure 2  18_figure_size_laws
  Figure 3  23_figure_examples
  Figure 4  22_figure_orientation
  Figure 5  24_figure_clustering (saves figure5_clustering.png)

Table 3 counting rule: footprints sharing any cell are linked. A one-to-one match is unchanged (IoU >= 0.9) or
altered (IoU < 0.9); base hills are otherwise lost (no overlap), merged (several share one variant footprint) or
split (one overlaps two or more variant footprints). New variant footprints overlap no base hill.

Software: Python 3.13.18; numpy 2.5.3; pandas 3.0.5; scipy 1.18.1; matplotlib 3.11.2; rasterio 1.5.2;
geopandas 1.2.1; scikit-image 0.26.0; numba 0.68.1; shapely 2.2.0; PyMuPDF 2.3; opencv-python-headless 5.0.0.93;
pillow 13.0.0.post1.
