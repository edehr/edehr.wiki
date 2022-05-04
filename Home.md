Welcome to the EdEHR 


# Release notes

v1.1.13
Instructor not allowed to edit content while evaluating student work


v1.1.12
* Add blood analysis form and hematology page
* Enhance lab requisition ehr form
* Automate the extraction of EHR configuration from the spreadsheet.
* On the EHR configuration spreadsheet
** Add comments field and remove datacase field
* In the automation trim data to match previous format
* Fix server scripts and package lock file
* Need to require the package-lock file is version 1
** Add a unit test to verify.
* Discover npm scripts did not glob all files as expected. Must quote file patterns.
** Then had to fix many lint errors.





v1.1.11
* Server side tooling
* Add API end points. Include query consumers/seeds and clean up old demo consumers and objects
* API token needed to access these end points.
* Add end points to get consumers and seeds for admin and backup usage
* With consumer list can answer questions like "what consumers are on this server?"
* With clean up can remove older demo consumers with all their objects.
* Update demo unit test to reflect changes to demo user list


V1.1.10
* Add ability for user (instructor) to switch role (student)
* In the evaluation section make the return to classlist affordance a button and place it in a more logical location

