Welcome to the ODBCapture wiki!

This wiki is for developer information.  User information can be found at https://odbcapture.org/.

### Issues are tracked in this wiki:
* [Issues Summary](Z-Issues-Summary)
* [New Issue Template](Z-Issue-Template)

### References
* [Create New Releases](Create-Releases)
* [Main01 ER Diagram (PDF)](docs/Main01.pdf)
* [Call Tree Diagrams (PDF)](docs/Call_Tree_Diagrams.pdf)
* [JUnit_XML_Format](JUnit_XML_Format)
* [RAS_DBA_Columns.ods](docs/RAS_DBA_Columns.ods)

### Not Implemented:
* OLAP
    * Initial ODBCapture project focused on OLTP
    * OLAP will not be supported beyond the term of the current release [Oracle Database 23ai](https://docs.oracle.com/en/database/oracle/oracle-database/23/upgrd/oracle-database-changes-deprecations-desupports.html#GUID-58F452B6-587B-45E9-A1F5-E45854C1FC1C))
    * If I read this correctly, [OLAP is replaced by analytical views](https://www.linkedin.com/pulse/analytic-views-oracle-database-122-oracles-reboot-olap-mark-rittman/)
* Workspace Manager - Version Control for Data Stays in the Database, not for Source Control.
* RAC - Shouldn't impact source code.
* APEX - Maintained by APEX Export/Import.
* Enterprise Manager - No impact on source code.
