# ALS Tagged Implicit Recommender (PySpark)


## 📂 Input Datasets

You can download the enriched Parquet files from [this Google Drive folder](https://drive.google.com/drive/folders/1_GXTjM3f0JHORhRgRHBt682M8ABkcUWo?usp=sharing).

After downloading, upload the following files to your HDFS under the path: `hdfs:///user/<netID>/tagged_enriched/`

- `tagged_train_enriched.parquet`
- `tagged_val_enriched.parquet`
- `tagged_test_enriched.parquet`


## 🚀 Run Instructions

Use the following `spark-submit` command to train and evaluate the ALS model:

```bash
spark-submit \
  --deploy-mode client \
  --num-executors 4 \
  --executor-memory 16G \
  --executor-cores 4 \
  --driver-memory 16G \
  --conf spark.executor.memoryOverhead=1024 \
  --conf spark.default.parallelism=100 \
  --conf spark.sql.shuffle.partitions=100 \
  --conf spark.task.maxFailures=8 \
  --conf spark.network.timeout=800s \
  --conf spark.serializer=org.apache.spark.serializer.KryoSerializer \
  --conf spark.kryo.registrationRequired=false \
  als_tagged_implicit.py \
  --train hdfs:///user/<netID>/tagged_enriched/tagged_train_enriched.parquet \
  --val hdfs:///user/<netID>/tagged_enriched/tagged_val_enriched.parquet \
  --test hdfs:///user/<netID>/tagged_enriched/tagged_test_enriched.parquet \
  --k 100 \
  --rank 20 \
  --max-iter 15 \
  --reg-param 0.05 \
  --implicit \
  --alpha 40 \
  --tag-bonus 5
