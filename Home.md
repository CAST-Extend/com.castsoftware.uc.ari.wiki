>Target audience: This document is to be used in the use of Extension made available by the Community of CAST Users "Please insert here the name of the Extension" by IT professionals experienced in operating CAST AIP platform for Application analysis.

***

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.

# 1. Description
ARI (**A**utomated **R**ecommendations for **I**mprovement) is an automated list of application quality improvement recommendations to review, prioritize or exclude. It is a simple extension to CAST AIP, built to optimize the impact on the CAST Quality Health Factor score, Technical Debt and mitigate the overall risk profile of the target software application. 
It is fully integrated with the CED/AED and generates an action plan in CAST API and is designed to ease remediation of violations in AIP analysis by proposing a set of pre-selected improvement opportunities. Additionally, it also provides an option to then automatically extract the action plan items and upload to an issue management system, such as JIRA, which can then be integrated into the application developers’ IDE.
This document provides information about installing and implementing ARI in your environment.

## 1.1 Version

The table below indicates the current version of the Extension and history of versions.  
* Version: 1.0.0 
* Date:  October 24, 2017
* Key Notes: Initial Public Release 

## 1.2 Use Cases
Automatically generate CAST action items allowing the user to review then publish to the application portals (CED and/or AED)

# 2. Compatibility
## 2.1 CAST AIP Compatibility

The following table gives the list of CAST AIP configurations where the Extension has been implemented:  
* CAST AIP Release: 7.3.6 or better 
* Has previously worked: 1.0.0 
* In Version of Extension: 1.0.0

## 2.2 Other Technology Compatibility
N/A

## 2.3 Recent Implementation
This plugin is actively being uses at 
* BNYM with CAST AIP v8.0.2 and 
* Broadridge with AIP v8.2.5 

## 3.2 Installation Instructions
ARI consists of a set of SQL functions a command line interface and Jenkins hpi to trigger these SQL functions. These SQL functions need to be installed in a special schema, cast_xapp_tools. 

Follow these steps to install the SQL functions:
1. If it does not exist create the cast_xapp_tools schema with operator rights
2. Open the database.sql file in a text editor such as, Notepad++. 
3. Update line 1 in the file from set search_path=[NAME_OF_YOUR_CENTRAL] to the actual name of the application’s central schema in CSS, as in, fsw_8_central and save the file.
4. Open pgAdmin and then open the SQL Editor in pgAdmin. 
5. Open the updated database.sql file.
6. Click on the Execute Query button to install the SQL functions in the central schema.

# 4. How to Use
ARI includes a command line interface ARI-CLI used to create and publish the action items for a given application. 

![](https://github.com/CAST-Extend/com.castsoftware.uc.ari/blob/master/img/cli.jpg)