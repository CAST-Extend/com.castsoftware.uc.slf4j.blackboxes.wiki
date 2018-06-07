Welcome to the com.castsoftware.uc.slf4j.blackboxes wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)

<a name="introduction"></a>
# Introduction 
This extension provides a blackbox file defining the SLF4J methods as target for CWE-117.
This extension also serve as a sample for plugin.nuspec, folder structure, blackbox.xml file, for other custom blackbox extensions.

<a name="situation"></a>
# In what situation should you install this extension?
When your JEE application uses SLF4J as logging framework, and you want to enable User input check Data flow analyzer.


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.3.3 and above, and will be also in future versions.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the custom blackbox named **SLF4J.jar** has been loaded correctly         
2018-06-07 17:28:48,647 INFO  CastIL.Application **AddBlackbox Adding blackbox**  C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.uc.slf4j.blackboxes.2.1.0\configuration\blackboxes\**SLF4J.blackbox.xml**    
2018-06-07 17:28:48,652 INFO  CastIL.Blackboxes.BlackBoxHelper **Validate Validating SLF4J.jar**    
2018-06-07 17:28:48,713 WARN  CastIL.Blackboxes.BlackboxTranslator InstallMethod A method overrides that existing method: [cast#lib]Log.write([cast#lib]!!0)    
...    

in other circumstance , the following message could also be found :
2018-06-07 15:12:52,755 DEBUG CastIL.Logger.LogWrapper DebugFormat **Adding document SLF4J.jar**    

2) Check that the search **Process flaw 16 of 20 : Log Forging** has a decent number of entrypoints (the number of calls to SLF4J target methods (info, warn, error, fatal, trace) is the number of flaw searches.
Tested= 0 entrypoints, Found= 0 flaws     would be the sign that either the application does not use SLF4J directly, or that the blackbox did not apply correctly.


<a name="expect"></a>
# What results can you expect?

Flaw search for log forging will be enabled for JEE applications using SLF4J logging API.

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- methods other than logging record should also be defined, as collection    
- logging method with Marker parameter are not defined    

## Release Notes

## Version 2.1.0 Release Notes
* Initial publication
*  Define 25 target methods for Log forging : [cast#lib]Log.write
*  No other method defined
## Version 2.1.1 Release Notes
* Some future enhancement

