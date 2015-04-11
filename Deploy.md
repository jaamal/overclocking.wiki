# Deploy

Suppose you checkout the sources to /tmp/overclocking.

## Deploy with Eclipse

1. Run as ant build overclocking.xml
2. Set up base directory to /tmp/overclocking/sources at Main tab. (I have no idea why ${workspace_loc} doesn't works)
3. Click Run

![Deploy with eclipse](https://cloud.githubusercontent.com/assets/815993/7101461/3827f54c-e074-11e4-9cbf-25f522e26fec.jpg)

## Deploy with Ant only

1. cd /tmp/overclocking
2. ant -buildfile Deploy/overclocking.xml -Dbasedir=/tmp/overclocking/sources


 