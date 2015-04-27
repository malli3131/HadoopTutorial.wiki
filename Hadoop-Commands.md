# Hadoop Script
hadoop is a single shell script to access Apache Hadoop core componenets like hdfs, mapreduce.
hadoop script is the base to perform all hdfs commands (user + admin) and mapreduce commands (user + admin) and general commands.

The list of commands are broadly classified into three categories

1. General commands
2. Hdfs commands
3. Mapreduce commands

## General Commands
* version - To get the version
* CLASSNAME - Java Class to run any program
* classpath - This prints all classpath your hadoop in run time.
* daemonlog - This is used to the five daemons logging information i.e NameNode, DataNode etc

***

## Hdfs commands
1. User commands
   * fs - It is generic file system client (To do all the file operations i.e POSIX interface)
   * fsck - It is file system checking utility.
   * archive - To create hadoop archieve files (file.har) .har is an extension
   * distcp/distcp2 - It is a utility to load the data in parallel
2. Admin Commands
   * fetchdt - To check clients authenticity by providing deletgation tokens
   * balancer - To run balancer on hadoop cluster.
   * datanode - To run Datanode on any slave machine
   * dfsadmin - This is HDFS administration
   * namenode - To run Namenode on Master machine
   * secondarynamenode - To run Secondary Namenode
   * namenode -format     format the DFS filesystem
   * oiv      apply the offline fsimage viewer to an fsimage
   * oev      apply the offline edits viewer to an fsimage

***

## Mapreduce commands

1. User Commands
   * jar - To the MapReduce programs (jobs)
   * pipes - It is a utility to run map reduce by using c++ programs.  
   * job - It is used to list/submit/kill the jobs 
   * queue - It provides information about the queues.
	
2. Admin Commands 
   * mradmin - This is MapReduce administration
   * jobtracker - To run Jobtracker on Master machine
   * tasktracker - To run Tasktracker on any slave machine