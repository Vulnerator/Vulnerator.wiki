# Version 6.1.2
###### Release Date: 17 August 2016

| Change Description | Associated Issue |
| :----------------- | :--------------: |
| Enhances error reporting & application logging | GH #26 |
| Corrects error parsing "release" data from CKL files | GH #28 |
| Removes "MAC Level" field from application | GH #29 |
| Corrects SQLite Error when parsing CKL, XCCDF, WASSP files | GH #38 |
| Includes download count in "Releases" list | -- |


----------

# Version 6.1.1 Beta
###### Release Date: 03 June 2016

| Change Description | Associated Issue |
| :----------------- | :--------------: |
| Migrated to GitHub | -- |
| Created Wiki pages | -- |
| Created Readme file | -- |
| Migrated issues | -- |
| Upgrades to .NET 4.5.2 | -- |
| Incorporates creation of STIG Details report | GH: #1 / SWF: artf375577 |
| Incorporates asset identifier selection | GH: #2 / SWF: artf377321 |
| Adds CVE numbers from ACAS | GH: #3 / SWF: artf126752 |
| Adds STIG “Comments” / “Finding Details” selection option for mitigations | GH: #6 / SWF: artf377995 |
| Fixes multiple mitigation addition failure | GH: #8 / SWF: artf386780 |
| Incorporates “News” page | GH: #9 |
| Created GitHub project page for Vulnerator | GH: #11 |
| Updates “About” page with GitHub information | GH: #12 |
| CCI Data now importing from STIG correctly | GH: #13 |
| ACAS Output text files now generating properly for large raw-data imports | GH: #20 |
| Corrects “Import Mitigations” button issue | GH: #23 |


----------

# Version 6.1.0 Beta
###### Release Date: 12 May 2016

| Change Description | Associated Issue |
| :----------------- | :--------------: |
| Replaces SQL Compact Edition (CE) with SQLite | -- |
| Migrates vulnerability processing from in-memory to database | artf377210 |
| Enhances “ACAS Output” text file readability | -- |
| Moves from Document Object Model (DOM) to Simple API for XML (SAX) Excel processing | -- |
| Writes Excel Data to Shared String Table instead of in-line | -- |
| Corrects false grouping of STIG findings based on Vuln. ID | artf386371 |
| Corrects processing of *.ckl files generated using DISA STIG Viewer 2.x | -- |