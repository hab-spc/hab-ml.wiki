## Pulling

## Preparing
```
cd data
ln -s /data6/plankton_test_db_new/data DB
cp -r DB/train-val1 <DATA_DIRNAME>
python prepare_db.py --csv /data6/phytoplankton-db/csv/hab_in_situ_workshop2019.csv --data_dir <DATA_DIRNAME> --labels /data6/lekevin/hab-master/spici/hab_ml/data/DB/train-val1/labels.txt
```

https://drive.google.com/file/d/1G5LjEXJwlUZuik48IvCRU631TMkaR0xE/view

[![video](https://drive.google.com/file/d/1G5LjEXJwlUZuik48IvCRU631TMkaR0xE/view)](https://drive.google.com/file/d/1G5LjEXJwlUZuik48IvCRU631TMkaR0xE/view)
