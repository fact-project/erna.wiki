# Erna console:

## Get list of XMLs and JARs
```list(XML.select(XML.name, Jar.version).join(Jar).dicts())```

## Run gather fits (example):
``` erna_gather_fits std_analysis 0.17.2 <output_file_path.hdf5> --start=2015-11-06 --end=2016-7-16 --source="Mrk 421" -c ~/erna.yaml ```

## Run erna on a bunch of data files (no automatic processing, example):
```process_fact_data --queue short --engine PBS --num_jobs 200 --vmem 10000 --source "Mrk 421" 20151210 20160101 <raw_data_folder> fact-tools-0.13.3.jar std_analysis_erna.xml <output_path.hdf> --password <fact_db_passwd> --conditions ""```