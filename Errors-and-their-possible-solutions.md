# Errors and their possible solutions
Here we list some errors you may encounter in using OLS and their possible solutions.

## Neo4J import larger than buffer size error
### Error description
This error happens during import of the CSV files into Neo4J. Here are some of the important snippets from and example error:
```
Error in input data
11:29:58 Caused by:ERROR in input
11:29:58   data source: BufferedCharSeeker[source:/hps/nobackup/parkinso/spot/ols4/prod/slurm_pipeline/./output_csv/dron_classes.csv, position:7784628224, line:723073
.
.
.
  original error: Tried to read a field larger than buffer size 134217728. A common cause of this is that a field has an unterminated quote and so will try to seek until the next quote, which ever line it may be on. This should not happen if multi-line fields are disabled, given that the fields contains no new-line characters. ...
```
### Fix
Increase the `--read-buffer-size` in `./dataload/load_into_neo4j.sh` for data loads, or in `./dev-testing/load_test_into_neo4j.sh` for test cases.


## Neo4J Heap Space Error

### Error description

This error occurs during the import of CSV files into Neo4J. Error looks like below:

```
08:21:25 Exception in thread "main" java.lang.OutOfMemoryError: Java heap space
08:21:25 	at org.neo4j.csv.reader.SectionedCharBuffer.<init>(SectionedCharBuffer.java:69)
08:21:25 	at org.neo4j.csv.reader.AutoReadingSource.<init>(AutoReadingSource.java:37)
08:21:25 	at org.neo4j.csv.reader.CharSeekers.charSeeker(CharSeekers.java:53)
08:21:25 	at org.neo4j.internal.batchimport.input.csv.EagerParserChunker.<init>(EagerParserChunker.java:52)
08:21:25 	at org.neo4j.internal.batchimport.input.csv.CsvInputIterator.<init>(CsvInputIterator.java:74)
08:21:25 	at org.neo4j.internal.batchimport.input.csv.CsvInputIterator.<init>(CsvInputIterator.java:88)
08:21:25 	at org.neo4j.internal.batchimport.input.csv.CsvGroupInputIterator.next(CsvGroupInputIterator.java:89)
08:21:25 	at org.neo4j.internal.batchimport.ExhaustingEntityImporterRunnable.run(ExhaustingEntityImporterRunnable.java:53)
08:21:25 	at java.base/java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:515)
08:21:25 	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
08:21:25 	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1128)
08:21:25 	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:628)
08:21:25 	at java.base/java.lang.Thread.run(Thread.java:829)
08:21:25 	at org.neo4j.internal.helpers.NamedThreadFactory$2.run(NamedThreadFactory.java:110)
```

#### Fix

You would need to go to the Neo4J instance and update the headspace in the config file. It's usually placed under the `conf` folder inside the neo4J instance folder. The values that need to be updated are the following:

```
# Java Heap Size: by default the Java heap size is dynamically calculated based
# on available system resources. Uncomment these lines to set specific initial
# and maximum heap size.
dbms.memory.heap.initial_size=8g
dbms.memory.heap.max_size=8g
```
You can set the heap space as per your system resources. In the example above the heap space is set to `8 GB`.