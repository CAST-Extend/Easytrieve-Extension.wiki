Welcome to the Easytrieve Extension wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [Use cases](#usecases)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [List of links between Mainframe, SQL object and Easytrieve custom objects](#linksext)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This is an extension for `CA Easytrieve` Language.

<a name="situation"></a>
# In what situation should you install this extension?
If your Mainframe application contains `Easytrieve Classic` or `Easytrieve Plus` report generator source code and you want to view these object types and their links with other objects, then you should install this extension.

<a name="usecases"></a>
# Use cases

This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Impact Analysis within Enlighten is supported, as far as links accuracy permits
* **Function Points (transactions)**: a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of Quality Rules exists

| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
| ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)| 

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.3 to 8.3.60**, and will be also in future versions.
It relies on Universal Analyzer and Extension SDK.

| CAST AIP Core Release | has previously worked                                 | in version of extension                   |
|:---------------------:|:-----------------------------------------------------:|:-----------------------------------------:|
| 8.4.x | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | 1.1.0-funcrel tested with 8.4.7           | 
| 8.3.x | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | 8.3.16, 1.1.0-funcrel tested with 8.3.60  | 
 

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4 | PG on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 

<a name="configuration"></a>
# Configuration instructions

Amend the `AdvancedJCL.xml` file located in CAST Installation folder with the following lines.
If using Mainframe Analyzer extension, the file `AdvancedJCL.xml` to update would be present in the `Extensions` folder at : 
C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.mainframe.1.0.24-funcrel

    <PROGRAM>
		<NAME>EZTPA00</NAME>
		<COMMENT>Utility for executing Easytrieve Programs</COMMENT>
		<DDCARD>
			<NAME>SYSIN</NAME>
			<Link>CALL</Link>
		</DDCARD>
	</PROGRAM>


Once registered, this extension is integrated to the normal process of CAST analysis.


<a name="operation"></a>
# Operation instructions
Extension will be automatically installed when `Fast Scan` detects the presence of .ESY or .EZT source files in the source code delivery.  

<a name="preparation"></a>
## Source preparation and analysis configuration instructions

The following points indicate how to extract source code, give instructions for source code delivery, all elements that are to be given to a technology Subject Matter Expert who has access and authorizations to source code repositories:
The source code for Easytrieve  need to be delivered with the following file extensions:

|Source Code Type   | Required Extension |  Mandatory/Optional | Comments                                                                     |
| ----------------- | ------------------ |  ------------------ | ------------------------------------------------------------------------     |
| Easytrieve programs  | *.ESY           | Mandatory           | 1 program per file                                                           |
| Easytrieve programs  | *.EZT           | Optional            | 1 program per file. Alternate file extension for Easytrieve Plus source code |
| Easytrieve macro     | *.MAC           | Optional            | 1 macro per file                                                             | 


Add dependency between Easytrieve AU and SQL AU.  No more required since 1.1.0-funcrel 

<a name="analysis"></a>
## Analysis processing

Deliver source code in Console with the file extensions described above.  
A discoverer will create an Analysis Unit automatically.   
If this is not the case, create a User Defined UA Job by Selecting `Easytrieve` from the technology list.  

<a name="checks"></a>

## Checks to be performed upon analysis

Once the Extension has been used in the CAST Imaging analysis/snapshot process, this sections describes the typical outputs, results that can be expected, depending on the extension type. It present, the typical outputs, objects and links in case of extension of technology coverage that can be displayed in CAST Enlighten / CAST Imaging.   


<a name="expect"></a>
# What results can you expect?

<a name="objects"></a>
## List of custom objects
The following objects will be displayed in CAST Enlighten and CAST Imaging.

|Object ID |Object Type   | Description        | Comments                                          |
| ---------|:-------------|:-------------------|:--------------------------------------------------|
|2015003   |Eztprogram    |Easytrieve Program  |
|2015007   |Easyfile      |Easytrieve File     |equivalent to Cobol File Link in the Cobol Program |
|2015008   |Easyproc      |Easytrieve Procedure|                                                   |
|2015009   |Easymacro     |Easytrieve Macro    |                                                   |
|2015010   |Easyreport    |Easytrieve Report   |                                                   |
|2015011   |EasyCalltoProgram             |Easytrieve Call to Program |                            |
|2015012   |EasySQLQuery                  |Easytrieve SQL Query       |                            |
|2015014   |Easy_MissingTable_Schema      |Missing Schema             |                            |
|2015015   |Easy_MissingTable_Table       |Missing Table              |                            |
|2015016   |Easy_MissingTable_TableColumn |Missing Table Column       |                            |
|2015017   |Easy_MissingTable_Procedure   |Missing Procedure          |                            |

<a name="links"></a>
## List of links between custom objects
| link type       | Caller type                 | Callee type         | Comment                                                         | 
| ----------------|:----------------------------|:--------------------|:----------------------------------------------------------------|
| callLink        | Easytrieve Program/Procedure| Easytrieve Procedure|  Call to Procedure                                              |
| accessReadLink  | Easytrieve Program/Procedure| Easytrieve File     |  Read Easytrieve File                                           |
| accessWriteLink | Easytrieve Program/Procedure| Easytrieve File     |  Write Easytrieve File                                          |
| includeLink     | Easytrieve Program          | Easytrieve Macro    |  Include Macro                                                  |
| callLink        | Easytrieve Program/Procedure| Easytrieve Call to Program |                                                          |



<a name="linksext"></a>
## List of links between Mainframe, SQL standard objects and Easytrieve custom objects
| link type       | Caller type                 | Callee type         | Comment                                                         | 
| ----------------|:----------------------------|:--------------------|:----------------------------------------------------------------|
| matchLink       | COBOL Unknown Program       | Easytrieve Program  | when Unknown Program matches the name of an EasyTrieve program  |
| callLink        | JCL Step                    | Easytrieve Program  | usage of EZTPA00 to launch Easytrieve Programs (customisation of AdvancedJCL.xml| 
| useLink         | Easytrieve Program/Procedure/Macro| SQL Table, SQL View, SQL Procedure  | UA profile configured with ESQLSearchable category |
| useLink         | Easytrieve Program/Procedure/Macro| SQL Table, SQL View, SQL Procedure  | UA profile configured with ESQLSearchable category |
| callLink        | Easytrieve Call to Program  | any matching program (COBOL, Assembler, Rexx,...) | Program linking protocol by Universal Linker |

<a name="graphical"></a>
# Sample graphical view in Enlighten
![Easytrieve Links](https://github.com/CAST-Extend/Easytrieve-Extension/blob/master/Links.png)
![Easytrieve to SQL Links](https://raw.githubusercontent.com/CAST-Extend/Easytrieve-Extension/master/easytrieve_to_sql.JPG)

<a name="rules"></a>
# List of quality rules

- none on Easytrieve language
- Since 1.1.0-funcrel, the **25 quality rules** computed by **SQL Analyzer** on `Easytrieve SQL Query` objects.
  See [Client side support](https://doc.castsoftware.com/technologies/sql/extensions/com.castsoftware.sqlanalyzer/3.7/#client-side-support)


<a name="knownIssues"></a>
# Known issues

- none

<a name="limitations"></a>
# Limitations and potential enhancements

- none

<a name="rn"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version created by Cast User Community.

## Version 1.0.1 Release Notes
* Refined many patterns, created new objects and made it working!

## Version 1.0.3 Release Notes
Replaced Pre processor Batch script with Python script to make it compatible with `CAST Console`.

## Version 1.0.4 Release Notes
Updated Pre processor script

## Version 1.0.5 Release Notes
Created Match link between Unknown Cobol program and Easytrieve program.

## Version 1.0.6 Release Notes
Fixed bug

## Version 1.0.7 Release Notes
Create link between JCL Step and Easytrieve program

## Version 1.0.8 Release Notes
replaced .tmp files with .zip file.

## Version 1.0.9 Release Notes
Added dependency of com.castsoftware.labs.cobol.swcopy.update

## Version 1.0.10 Release Notes
SQL Content in the Easytrieve programs is analyzed and appropriate links to DB objects are created. Add dependency from Easytrieve AU to SQL AU.

## Version 1.0.11 Release Note
Fixed issue with Easyreport regular expression

## Version 1.0.12 Release Note
Source code will now be auto discovered in the Console and AU is created.

## Version 1.0.13 Release Note
Updated DMT Discoverer.

## Version 1.0.14 Release Note
Updated discoverer extension version in nuspec.

## Version 1.0.15 Release Note
Updated Language name from "Easy" to "Easytrieve"

## Version 1.0.16 Release Note
Fixed metamodel issue

## Version 1.0.17 Release Note
Update object type descriptions.

## Version 1.0.18 Release Note
Added Linux compatibility.

## Version 1.1.0-funcrel Release Note
* Added file extension *.ezt
* Rewrite
* Added Easytrieve SQL Query, this enable the 25 quality rules computed by SQL Analyzer on `Easytrieve SQL Query` objects (on their `CAST_SQL_MetricableQuery.sqlQuery` property)  
* Added missing database feature, embedded inside the extension  
* Added call to programs feature, for program linking protocol by Universal Linker    
