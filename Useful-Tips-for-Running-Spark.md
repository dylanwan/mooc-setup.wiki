


(1) Metastore location
```
/spark/spark-1.6.0-bin-hadoop2.6/metastore_db
```
Run into this error:
```
Another instance of Derby may have already booted the database /spark/spark-1.6.0-bin-hadoop2.6/metastore_db
```
You can kill it using this command:
```
sudo rm -rf /spark/spark-1.6.0-bin-hadoop2.6/metastore_db/*.lck
```

(2) Run Spark script:
```
:load <path to file>
```

(3) Deal with csv files

Use the [spark-csv](http://spark-packages.org/package/databricks/spark-csv) from databricks

