In this chapter the installation process is described together with simple test to control whether everything is running normally.

##Prerequisites
In order to work with SensorStorm you need:

- java SDK 1.7 or higher;
- to install beforehand storm 0.9.2 binaries [(Apache Storm downloads)](https://storm.apache.org/downloads.html) which are needed to deploy Storm topologies on a cluster;
- Eclipse with Java perspective and Maven integration (M2E).

#Make it ready to work
There are 3 repositories in SensorStorm library:
 - sensorstorm;
 - external-storm-config;
 - sensorstorm-examples.

1. First step is to download source code from git repo.
2. Second step is to import the project SensorStorm into Eclipse by using directive: Import: Existing Maven project. It will add all three repositories as 3 apart projects to Eclipse.
3. sensorstorm is the project dependent on external-storm-config, so to succesfully build the projects:
 - run command Run->Maven install on external-storm-configuration (the result should be: build successful);
 - run command Run->Maven install on sensorstorm project (the result should be: build successful).

It would go through the build process, run the available tests and create jar with all dependencies in target folder.
After that step SensorStorm is ready to use.
4. To check whether it works correctly is possible by starting the examples-sensor-storm Main.class
To be able to do that:
 - run command Run->Maven install sensorstorm-examples (the result should be: build successful);
 - Run Main.java class. It should start two examples one be one, so you can see in the logging console:
It should start two examples one be one, so you can see in the logging console first starting zookeeper cluster, then storm infrastructure preparation, and after the execution of tests. The details about the available simple examples are to be found at page.

##Simple examples of library use
This chapter provides also a short introduction to creating the new topologies for Twitter Storm network from scratch and their further management using SensorStorm library.

1. Moving average: Fetcher, Batcher bolt
2. Every specified time period print of how may tuples were proceed.