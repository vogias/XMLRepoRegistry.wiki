Welcome to the XMLRepoRegistry wiki!
***
## What is it?

XMLRepoRegistry is a repository catalog. It organizes oai-pmh based metadata repositories.
***
## Requirements
The latest jdk should be installed from [here](http://www.oracle.com/technetwork/java/javase/downloads/index.html).

You can download XMLRepoRegistry from [here](https://pithos.okeanos.grnet.gr/public/T9TDnd9uu5FfwDrgoDpZH4)

***
##Features
Using XMLRepoRegistry one can **add,list** and **delete** repositories entries.
A new repository entry is saved as an XML file to a specific folder.
It is possible to **add** a new repository either manually or automatically.In the second case one has to input just the oai-pmh target URL and the respective metadata prefix.

The program for the **list** and delete functionalities offers two options:

1. Using command line args.
2. Using the command line prompt.

For the **listing** functionality one can get either all repository entries info or a the oai-pmh target URL and the respective metadata prefix.

For the **delete** functionality one can delete all repository entries or a specific one.

If no input is provided then the program uses the command prompt functionality:

> Choose one of the following actions:

> 1. Add repository | 2. List repositories | 3. Delete repository 

The command line args can be used for the list and delete functionality like the following:

Delete a specific repository:
> java -jar XMLRegistry.jar -d repository_name

Delete all repository entries:
> java -jar XMLRegistry.jar -d -a

List all repository entries:
> java -jar XMLRegistry.jar -l -a

List specific information for a specific repository entry:
> java -jar XMLRegistry.jar -l repository_name

## Configuration
In the configure.properties file one should fill the `registry.folder.path` this will be the path where the XML representation of each repository will be stored.

## Log file structure
The structure of the log file created is the following:

DATE REPOSITORY_NAME STATUS(NEW|DELETED) OAI-PMH_URL OAI-PMH_PREFIX OAI-PMH-VERSION DELETED_RECORDS_POLICY GRANULARITY RESPONSIBLE-PERSONMAIL

## Internal XML Schema

<repository>
    <delPolicy></delPolicy>
    <granularity></granularity>
    <name></name>
    <oaiVersion></oaiVersion>
    <prefix></prefix>
    <responsible></responsible>
    <url></url>
</repository>