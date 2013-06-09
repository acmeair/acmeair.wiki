These instructions will assist with setting up the workload for the Acme Air sample application using jMeter. 
## Download Apache JMeter 

* Download Link:  [http://jmeter.apache.org](http://jmeter.apache.org)
* Click on "Download Releases" and download the binary release.
* Uncompress the file to a directory of your choice. 
* For the rest of these instructions we will assume this to be the JMETER_DIR 
```text
tar -xzf apache-jmeter-2.9.tgz
```
 

##  Package the Acme Air Driver Code
If you have not already done so, get the Acme Air codebase by following the [[WebSphere Liberty To WebSphere eXtreme Scale Instructions|WebSphere Liberty To WebSphere eXtreme Scale Setup]].
Go in to the acmeair-driver directory and use maven to compile and package the jar file. 

```text
cd %ACMEAIR_SRCDIR%/acmeair-driver 
mvn package
```

copy the jar to  jmeter's ext directory
```text
cp %ACMEAIR_SRCDIR%/acmeair-driver/target/acmeair-driver-1.0-SNAPSHOT.jar   %JMETER_DIR%/lib/ext/
```

Also needed is the json-simple library to jmeter's ext directory.  
* Download Link: http://code.google.com/p/json-simple/
* Download the json-simple-1.1.1.jar and copy the jar to %JMETER_DIR%/lib/ext/


## Run the Workload  

```text
cd %ACMEAIR_SRCDIR%/acmeair-driver/src/main/scripts
```
Edit the host.cvs file to be the appropriate name or address for the WebSphere Liberty server.
The workload can be driven using either the command line or jMeter's graphical interface.  

To run the workload using the command line, some additional steps are needed to configure what will be collected in the output. Edit the jmeter.properties file setting the summariser properties to get basic output reporting.

```text
log_level.jmeter.reporters.Summariser=INFO
summariser.name=summary
summariser.interval=30
summariser.log=true
```
The following command will start jMeter, the summariser output will go to the log file and more detailed result data is collected in the jtl file. 

```text
%ACMEAIR_SRCDIR%/bin/jmeter -n -t AcmeAir.jmx -j AcmeAir1.log -l AcmeAir1.jtl
```