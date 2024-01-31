# Computing Zonal Statistics with RaVeN

If you want to just get the results of a zonal statistics query, you can run raven as follows:

```python
# Datasets definition
zs_result = ZSGen(
        raster="/data/sentinel2a_mol_band9",
        vector="/data/ALKIS_bezirk_MOL") \
# Aggregation operations
  .group("oid") \
  .summarize({"max": ZSGen.MAX, "avg": ZSGen.AVG}) \
# Systems
  .system([ZSSystem.PostGIS()]) \
# Parameter settings (optional)
  .raster_tile_size("auto") \
  .run()

```

This query will calculate the zonal statistics between the cadastre vector dataset and Sentinel 2A raster dataset by grouping on the `oid` and create the `max` and `avg` aggregates. It will run the Query on PostGIS, which shall select the raster tile size automatically.

The result is a dataframe containing the `oid` as well as the aggregates as columns.