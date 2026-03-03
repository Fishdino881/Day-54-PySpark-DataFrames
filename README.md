# Day-54-PySpark-DataFrames


###  Overview

PySpark DataFrames are **distributed, immutable tables** similar to Pandas DataFrames, but designed to work on **large-scale data** across clusters.

They provide **high performance**, **lazy execution**, and **SQL-like operations**.

---

##  Key Concepts

###  Creating a DataFrame

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("Day54").getOrCreate()

data = [("Alice", 25), ("Bob", 30)]
columns = ["Name", "Age"]

df = spark.createDataFrame(data, columns)
df.show()
```

---

###  Basic Operations

```python
df.select("Name").show()
df.filter(df.Age > 25).show()
df.groupBy("Age").count().show()
```

---

###  Schema & Info

```python
df.printSchema()
df.describe().show()
```

---

##  Why PySpark DataFrames?

* Handles **big data efficiently**
* Optimized with **Catalyst Optimizer**
* Supports **SQL queries**
* Scales better than Pandas

