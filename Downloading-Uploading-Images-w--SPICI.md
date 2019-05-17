# Prepare_db
Process for downloading images given a specific time query and preprocesses it into a dataframe format for 'SPCHABDataset' initialization

## How to use it
```
python prepare_db.py \
--search_param_file=/data6/lekevin/hab-master/hab-spc/experiments/field/time_period.txt \
--image_output_path=/data6/lekevin/hab-master/hab-spc/experiments/field/images/ \
--meta_output_path=/data6/lekevin/hab-master/hab-spc/experiments/field/hab_field.csv
```

