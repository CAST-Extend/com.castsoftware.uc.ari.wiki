ARI (**A**utomated **R**ecommendations for **I**mprovement) is an automated list of application quality improvement recommendations to review, prioritize or exclude. It is a simple extension to CAST AIP, built to optimize the impact on the CAST Quality Health Factor score, Technical Debt and mitigate the overall risk profile of the target software application. 
It is fully integrated with the CED/AED and generates an action plan in CAST API and is designed to ease remediation of violations in AIP analysis by proposing a set of pre-selected improvement opportunities. Additionally, it also provides an option to then automatically extract the action plan items and upload to an issue management system, such as JIRA, which can then be integrated into the application developers’ IDE.
This document provides information about installing and implementing ARI in your environment.

# Installation
ARI consists of a set of SQL functions and an MS-Excel based console to trigger these SQL functions. These SQL functions need to be installed in the central base of each application where ARI needs to be implemented. 

Follow these steps to install the SQL functions:
1. Open the database.sql file in a text editor such as, Notepad++. 
2. Update line 1 in the file from set search_path=[NAME_OF_YOUR_CENTRAL] to the actual name of the application’s central schema in CSS, as in, fsw_8_central and save the file.
3. Open pgAdmin and then open the SQL Editor in pgAdmin. 
4. Open the updated database.sql file.
5. Click on the Execute Query button to install the SQL functions in the central schema.

#Usage
ARI includes a command line interface ARI-CLI used to create and publish the action items for a given application. 

usage: ari [OPTION] -host <HOST> -central_db <CENTRAL_DB> -password
           <PASSWORD>

 -central_db <arg>   CAST Central Database to be reviewed
 -database <arg>     Database Name
 -generate           Generate Action Items
 -hf <arg>           List of one or more health factors or "all"
                     possible health factors:  changablity, efficiency,
                     transferability, security, robustness
 -host <arg>         Database Host
 -limit <arg>        Limit number of action items - default 50
 -list               List Action Items
 -password <arg>     Database User Password
 -port <arg>         Database Port
 -publish            Publish Action Items
 -user <arg>         Database User Id

