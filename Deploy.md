# Deploy

## Background

The architecture of the project designed in terms of service oriented architecture (SOA). It contains the following components:
* *Cassandra cluster* [http://cassandra.apache.org/](Cassandra) (version > 1.2.11) to store input data (like huge DNA's), produced compressed representations (like SLP's) and any statistics.
* *Compression service* is a worker that calculates compressed representations and hosted at isolated environment (to guarantee that statistics is clear).
* *Statistics service* is a metrics aggregation service.

Suppose you checkout the sources to /tmp/overclocking.

## Deploy with Eclipse

1. Run as ant build overclocking.xml
2. Set up base directory to /tmp/overclocking/sources at Main tab. (I have no idea why ${workspace_loc} doesn't works)
3. Click Run

![Deploy with eclipse](https://cloud.githubusercontent.com/assets/815993/7101461/3827f54c-e074-11e4-9cbf-25f522e26fec.jpg)

## Deploy with Ant only

1. cd /tmp/overclocking
2. ant -buildfile Deploy/overclocking.xml -Dbasedir=/tmp/overclocking/sources

## Deploy output

You can find the output at /tmp/overclocking/sources/Deploy/assemblies/ov. It contains dozens of jars, but there are two components: 

1. CompressionsService.jar
2. StatisticsService.jar

## StartUp

1. Dowload and unzip Cassandra to /tmp/cassandra
2. cd /tmp/cassandra/bin
3. Run Cassandra node: sudo sh cassandra
4. Run compression service


 