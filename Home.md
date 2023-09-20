Welcome to the com.castsoftware.labs.cobol.callusingdata wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU Lesser General Public License v2.1.

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Imaging](#graphical)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RN)

<a name="introduction"></a>
# Introduction 
This extension helps better track the flow of data in a Cobol program by creating a link between the Cobol Data items involved in a MOVE statement.
It will create an Aw (Access-write) link between the source and the target Cobol Data items.   

<a name="situation"></a>
# In what situation should you install this extension?
When you need to track the flow of data resulting from MOVE statements inside a COBOL program.

<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with AIP versions 8.3.52 and above. 
It requires com.castsoftware.mainframe extension version 1.1.3-funcrel or later.

It relies on Extension SDK.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS 3 | CSS 4| PostgreSQL 10+ on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST Analysis.  

Configuration requirements: 
- One of the "Save data..." option has to be selected in the Mainframe Analysis Configuration as highlighted in yellow on the drop-down list below
- Note that "Save data found in copybooks" is not needed.

![Required analysis option "Data to generate"](https://github.com/joseartero/com.castsoftware.labs.cobol.callusingdata/blob/c09f81158b9a2f5cb6511419c502beb093f3671b/MainframeAnalysisOptions.png)

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions

Perform a normal Mainframe Analyzers analysis.   

<a name="Analysis"></a>
## Analysis processing

At End of the analysis, the Extension Point "End Application" is launched.   

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:   
Application Extension log : check for any syntax error (Python Traceback) and report on number of links created.

![Sample log with correct execution and links found](https://github.com/joseartero/com.castsoftware.labs.cobol.callusingdata/blob/53bbdb5ae340f7e86c1ddc8dc1d5f61f3d8e5240/LogFileSample.png)

<a name="expect"></a>
# What results can you expect?
New links will be created.

<a name="links"></a>
## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| Aw              | COBOL Data      | COBOL Data      |  Access-write) link between the source and the target Cobol Data items |

<a name="graphical"></a>
## Sample graphical view in Imaging

![Sample graphical view showing the referencing and referenced data](https://github.com/joseartero/com.castsoftware.labs.cobol.callusingdata/blob/53bbdb5ae340f7e86c1ddc8dc1d5f61f3d8e5240/LinksCreatedView.png)


<a name="rules"></a>
## List of quality rules
none


<a name="KnownIssues"></a>
# Known issues
none     

<a name="Limitations"></a>
# Limitations and potential enhancements
none


<a name="RN"></a>
# Release Notes

## Version 1.0.2 Release Notes
* First published version   
