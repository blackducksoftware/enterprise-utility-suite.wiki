## 1.5.6

* Replaced EProperties with Apache Commons Configuration.

## 1.5.5

* UserAccessExtractor: Restored this utility (which had been dropped in v1.3.4).

## 1.5.4

* RemoveUsers: Added option to also de-activate the user accounts of users removed from all applications.

## 1.5.3

* Remediated theoretical vulnerabilities CVE-2014-0114 and CVE-2015-6420.

## 1.5.2

* Snapshot: Takes advantage of Code Center's new ability to include vulnerability remediation metadata (target remediation date, actual remediation date, remediation comment) in the application clone operation, instead of copying that data over via separate SDK calls. This change significantly reduces the typical run time of the Snapshot utility.

## 1.5.1

* Added RemoveUsers utility, for removing users from Code Center applications' teams.

## 1.5.0

* Open sourced.

## 1.4.1

* AddUser: Added circumvent.locks property. AddUser LOB and "app identifiers per username" modes can now add users to locked applications.

## 1.4.0

* Bug fixed in AddUser that could cause AddUser to attempt to add users to an application that has a version other than the version specified in the config file.
* Bug fixed to enable new.user.password to be encrypted.
* Made username and application name formats configurable. 
* AddUser: The set of applications to add users to is now configurable (defined by a regex applied to application name).
* Removed obsolete utility: app deleter.

## 1.3.5

* Removed obsolete utilities: Renamer, ProjectDeleter

## 1.3.4

* New update deprecated learned ID utility.

## 1.3.3

* Snapshot performance improvements.
* Snapshot uses SDK (not database) to copy remediation dates/status. 

## 1.3.2

* New AppAdjuster utility to change/clear custom attribute values on a Code Center application.

## 1.3.1

* Option to skip the Protex snapshot

## 1.3.0

* Port to 7.x SDKs (Protex and Code Center).
* TeamSync applies to given apps the union of teams from existing apps.

## 1.2.2

* More detailed debug-level logging available in snapshot.

## 1.2.1

* Improved logging.

## 1.2.0

* TeamSync utility: Brings new applications' teams up to date (picks up users added to other apps with same AppIdentifier).

## 1.1.19

* User Access Extractor: examines all of the live apps, and generates an addusers input file (<username>;<AppIdentifier list>) that will bring all apps up to date with the live apps in terms of user assignments.

## 1.1.18

* AddUser: New mode that accepts an input file that has on each line an username followed by a list of AppIdentifiers that user should have access to. 

## 1.1.17

* RemDataLoader: Fixed a bug that causes it to fail on some app names. 

## 1.1.16

* Added ProjectDeleter utility to delete all Protex projects except those that correspond to a given set of AppIdentifiers.

## 1.1.15

* Renamer: Added ability to collapse the double separator char down to a single separator char when there is no description.
* Renamer: Added the ability to skip snapshots.
* Renamer: Added support for app names that are AppIdentifier only, with no trailing dash.

## 1.1.14

* New renamer utility.

## 1.1.13

* Snapshot: Added ability to associate the Protex project snapshot with the Code Center app snapshot.

## 1.1.12

* Snapshot: Added ability to set app custom attributes on CC snapshot apps.

## 1.1.11

* RemDataLoader: Added support for bulk loading vulnerability status ID and comment.

## 1.1.10

* RemDataLoader: Remediation date bulk data loader: Reads remediation dates from a file and loads them into Code Center.

## 1.1.9

* Snapshot: added the ability to configure the entire app name suffix.
* Snapshot: added the ability to specify, via the suffix.to.remove property, a suffix to remove from the original app name before adding suffix.

## 1.1.8

* Added Snapshot utility, for making a backup of a Code Center app / Protex project pair.

## 1.1.7

* Handles other errors (such as server-side errors) more gracefully. If a thread throws an exception (such as when the server throws it an exception), the error gets mentioned in the report (other threads continue).

## 1.1.6

* Handles more gracefully errors removing users from apps (mentions the error in the report and continues)

## 1.1.5

* Multi-Threaded User Importer
* Configuration files now passed in as -config (location) and are required.

## 1.1.3

* Custom Attribute Population: Log (info) message now reports each attribute name/value assigned

## 1.1.2

* Custom Attribute Population fix 

## 1.1.1

* LOB user list adjuster: Report file location is now customizable. LOB name appears in report filename. User account existence now checked only once (vs. every app).

## 1.1.0

* Added LOB User list (team) adjust mode to adduser.

## 1.0.8

* Added Custom Attribute Population application.