Welcome to the com.castsoftware.uc.ResultValidation wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. <br/>Please consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license.

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [AIP Console compatibility](#Console)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)  
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
- [How to use BAT script](#Bat) 
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RN)

## **Introduction**

The `FERV: Resultvalidation` extension generates an Excel report, accessible in Execution reports (in CAST MS or Console).    
This report contains key information used to validate the analysis.    
The details of the validation check results and actions are shown and explained below.    
Once the validation results have been reviewed the "Delivery advice (by Consultant) can be selected "Ready for Delivery" or "Rework Required".


<a name="situation"></a>
##  In what situation should you install this extension?
This extension should be used for an application which will be Onboarded/re-scanned through AIP Console.    

<a name="Console"></a>
## AIP Console compatibility
This extension has been tested with AIP Console 1.14.x and above, and AIP 8.3.6 and above.    


<a name="SupportedDBMS"></a>
## Supported DBMS servers
This extension is compatible with the following DBMS servers (hosting the triplet):

| CAST AIP release       | CSS 2.0 or 3.0 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |   

 
<a name="Configuration"></a>
## Configuration instructions
Extension should be downloaded and installed as per standard documentation mentioned here :
https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP

<a name="Operation"></a>
## Operation instructions
FP supported license key have to be used.   

Configuration is possible thanks to `config.properties` file is also available in the same folder which contains the threshold value for calculating the AEFP/AETP ratio. Please do not delete this it will impact or raise an error during snapshot.

<a name="Analysis"></a>
### Analysis processing
The extension will work in after_snapshot extension point.

<a name="Checks"></a>
###  Checks to be performed upon analysis
The output will be shown in AIP Console -> Details Page under reports section or "Execute" tab of CMS in "Reports and Logs" section with a link to open the report directly along with the path information.

<a name="expect"></a>
## What results can you expect?

This extension contains a set of queries which will be run against the 3 schemas of an application and the output will be delivered in the form of Excel Workbook.<br/>
**Focus of this extension is:**
The output Excel consists of Summary report for below indicators and the detail reports for few checks: 
* Dead Code delta for latest 2 snapshots (in %) : Provides the delta (in percentage) of dead code between two latest snapshots. The check will be passed if delta is less than 5% else failed.
* TQI Variation (in %): Provides the variation (in percentage) of TQI (Total Quality Index) between two latest snapshots. The check will be passed if delta is in between +-5% else failed.
* Transferability (in %): Provides the variation (in percentage) of Transferability Health Factor between two latest snapshots. The check will be passed if delta is in between +-5% else failed.
* Efficiency (in %): Provides the variation (in percentage) of Efficiency Health Factor between two latest snapshots. The check will be passed if delta is in between +-5% else failed.
* Security (in %): Provides the variation (in percentage) of Security Health Factor between two latest snapshots. The check will be passed if delta is in between +-5% else failed.
* Changeability (in %): Provides the variation (in percentage) of Changeability Health Factor between two latest snapshots. The check will be passed if delta is in between +-5% else failed.
* Robustness (in %): Provides the variation (in percentage) of Robustness Health Factor between two latest snapshots. The check will be passed if delta is in between +-5% else failed.
* Critical Violation Variation (in %): Provides the variation (in percentage) of Critical Violations between two latest snapshots. The check will be passed if delta is in between +-5% else failed.
* Code Lines Variation (in %): Provides the variation (in percentage) of Code Lines between two latest snapshots. The check will be passed if delta is in between +-5% else failed.
* Validation of Technology Wise LOC: Provides the variation in LOC - Technology wise between 2 snapshots. This check will be passed if variation is in between 0-30% or less than -20% else failed.
* Validation of database server name change: Provides the indicator if there is a change in the database server name between two versions of analysis. This check will be passed if these is no change in database server name else failed.
* Validation of Added or Removed Technology: Provides the information if any technology is newly added or removed in latest version. This check will be passed if no new technology is either added or old technology is removed else failed.
* Excluded objects evolution: Provides the variation (in percentage) for Excluded objects between 2 latest snapshots. This check will be passed if the variation is less than 5% else failed.
* Validation of added & deleted objects: Provides information about the variation (in percentage) for added or deleted objects between two latest snapshots. This check will be passed if the variation is less than or equal to 15% else failed.
* Validation of diagnostic stability: Provides information about the variation in violations between two latest snapshots. This check will be passed if there is a variation of +-20% else failed.
* Excluded object in common objects: This check provides the information about the excluded objects which were common (added/deleted) earlier but in the latest snapshot are coming excluded. This check will be passed if there is no such excluded objects else failed.
* TWRI Check: Provides the variation (in percentage) in TWRI between snapshots. This check will be passed if transactions in Current version are equal or more than Previous version else failed.
* Added and Lost Metrics check: Provides the variation (in percentage) in number of Added/Lost metrics (violations) between two snapshots. This check will be passed if there are no added/lost metrics between two latest snapshots else failed. 
* Validation of analysis vs dashboard: Provides information about the variation of objects whether are in synch between analysis and snapshot. This check will be passed is if the variation is in between 0 to 5% i.e. less that 5% objects are not in synch between analysis and snapshot else failed.
* AEFP/AETP ratio: Provides the AEFP vs AETP Ratio. This ratio determines application’s functionality vs the technical aspects. This check will be passed if AEFP is greater than 70% else failed.
* Large SCC Group check: Provides the list of objects that form the Large SCC group. This check will be passed if there is no such group else failed.
* Artifact Coverage: Provides the percentage coverage of artifacts which are part of transactions. This check will be passed if more than 30% of artifacts are part of transaction else failed.
* Empty Txn Ratio: Provides the ratio of Empty vs non – empty transactions. This check will be passed if less than 10% transaction are empty else failed.
* TFP to DFP Ratio: Provides the ratio between Transaction Function Points vs Data Function Points. This check will be passed if TFP to DFP ration is in between 2% to 4% else failed.
* AEFP Transaction moved to AETP: Provides the data about the objects which were involved in functionality (Function Points) earlier but are now moved to technical points. This check will be passed if no such objects are found else failed.
 

<a name="Bat"></a>
## How to use the BAT script
If we forgot to use the extension during analysis/snapshot time, in that situation we can use the BAT script to get the same output.
Points to check before using BAT script.
1. BAT script will be available in the same extension which has been downloaded from the CASTEXTEND/Extension Downloader with the name of "com.castsoftware.uc.ResultValidation".
2. In this folder "onboarding.bat" file is available. 
3. Right click and open in Notepad++.
4. Provide the required details and then execute it.
5. In the same folder config.properties file is also available which contains the threshold value for calculating the AEFP/AETP ratio. Please do not delete this it will impact or raise an error during snapshot.

<a name="KnownIssues"></a>
## Known issues
- None

<a name="Limitations"></a>
## Limitations and potential enhancements
- None

<a name="RN"></a>
##  Release Notes
#### Version 1.0.0
- Initial publication
#### Version 1.0.1
- Updated validation checks
#### Version 1.0.2
- Modified Empty Trnx validation checks
