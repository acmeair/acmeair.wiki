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



## Instructions to run the workload for the NodeJS implementation

In order to run the jMeter workload script with the NodeJS implementation of Acme Air, there are a couple of minor changes necessary.  

*1*.) Change the CONTEXT_ROOT  user defined variable from /acmeair-webapp  to an empty value. 

```text
       <Arguments guiclass="ArgumentsPanel" testclass="Arguments" testname="User Defined Variables" enabled="true">
          <collectionProp name="Arguments.arguments">
            <elementProp name="CONTEXT_ROOT" elementType="Argument">
              <stringProp name="Argument.name">CONTEXT_ROOT</stringProp>
              <stringProp name="Argument.value">/acmeair-webapp</stringProp>
              <stringProp name="Argument.desc">prepended to all http urls</stringProp>
              <stringProp name="Argument.metadata">=</stringProp>
            </elementProp>
          </collectionProp>
        </Arguments>
```
In the above stanza *Argument.value* should be changed to: 

```text
 <stringProp name="Argument.value"></stringProp>
```



*2*.) Change the port from 9080 to 3000 

```text
        <ConfigTestElement guiclass="HttpDefaultsGui" testclass="ConfigTestElement" testname="HTTP Request Defaults" enabled="true">
          <elementProp name="HTTPsampler.Arguments" elementType="Arguments" guiclass="HTTPArgumentsPanel" testclass="Arguments" testname="User Defined Variables" enabled="true">
            <collectionProp name="Arguments.arguments"/>
          </elementProp>
          <stringProp name="HTTPSampler.domain">${WLP_HOSTS}</stringProp>
          <stringProp name="HTTPSampler.port">9080</stringProp>
          <stringProp name="HTTPSampler.connect_timeout"></stringProp>
          <stringProp name="HTTPSampler.response_timeout"></stringProp>
          <stringProp name="HTTPSampler.protocol"></stringProp>
          <stringProp name="HTTPSampler.contentEncoding"></stringProp>
          <stringProp name="HTTPSampler.path">/acmeair-webapp</stringProp>
          <stringProp name="HTTPSampler.concurrentPool">4</stringProp>
        </ConfigTestElement>
        <hashTree/>
```
The HTTPSampler.port property should be changed to be 3000 (or whichever port the target server is listening on).

```text
<stringProp name="HTTPSampler.port">3000</stringProp>
```


*3*.) When running the jmeter command add a Java systems property to the command line: 

```text
%ACMEAIR_SRCDIR%/bin/jmeter -DusePureIDs=true -n -t AcmeAir.jmx -j AcmeAir1.log -l AcmeAir1.jtl
```
