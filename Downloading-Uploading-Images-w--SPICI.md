# Prepare_db
Process for downloading images given a specific time query and preprocesses it into a dataframe format for 'SPCHABDataset' initialization

## How to use it
```
python prepare_db.py \
--search-param-file experiments/time_period.txt \
--image-output-path /data6/phytoplankton-db/proro/proro_test/ \
--meta-output-path /data6/phytoplankton-db/csv/proro_test.csv
```

