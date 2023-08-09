Welcome to the Educational Electronic Health Record (EdEHR) 

# Release notes

## V2.2.0 March 19 2023
This update includes V2.1.6 through to v2.1.9. Most of those versions were dedicated to exploring the results available in 2.2.0

### Technical
- In the EHR data (case study and student activity data), every row of every table now contains an ID.  This was not needed during the prototype stages because this simulated EHR did not cross reference rows from table to table.  Then, last year, we started a first attempt to cross reference the CBC blood analysis results with a hematology PBF review.  The CBC results are embedded in the PBF review. That was a simple one-to-one relationship. Going forward we need to cross reference a medication order with many medication administration records (MARs).  That is what made the requirement for rowIds so immediate.  Inserting a new rowId into existing data and any data that may be imported in the future is also critical and addressed in this release.
- In the EHR data, pages may have more than one table. E.g. on the MedLab Hematology page there is the CBC and PBF tables. When the EdEHR was prototyped it was OK if these tables had elements with the same key. For example name, profession, day and time (simulation time). But this occasionally caused data from one table to show up in the other.  This V2.2.0 release fixes this by giving these fields a unique key composed of the table's key, plus '_', plus the original key. (i.e. 'table_name').  Careful database upgrades were needed as well as testing.
- Changes to EHR data is logged on the server for 14 days. 


### EHR updates
- Allergies. Changes are updated on the patient banner. KNA is shown for no known allergies. (User needs to clear the allergies field, for now.)
- Patient banner shows "Code Status" taken from the Current Visit / Admissions page form.  Use this for DNR and MOST status codes.
- Patient weight is more visible on the banner, especially on the medication order and MAR dialogs.
- Patient diagnosis can be changed on the Current Visit /Admissions page. Select the Diagnostics tab. Add a new record. The latest diagnosis will appear on the patient banner, same as does the Location.
- The chart on the Vital Signs page is now sorted.  In fact, all tables will sort by simulation time.
- Introducing a new main navigation area "Med Lab".  This now holds the Hematology page used by med lab technologists. This is essentially a Lab Information System (LIS) region that in real life systems would be a separate application.  Someday, the EdEHR can split this region off and make the application look more like an LIS.
- Fields that are mandatory now have coloured labels (red) to indicate they are required.
- EHR pages use tabs more to display their content. See, for example, Patient Profile / Surgical history. Tabs like this were used on some pages (e.g. Current Visit / Integumentary) but now tabs are used across more pages. Especially see the work in progress area below.
- Hematology (Med Lab) report now requires Segmented Neutrophil.  Calculations are fixed. All issues with the record header ought to be resolved.


### EHR Work In Progress
New lab requisitions, lab reports, medication orders, MARs are all actively being developed.  Try them out.  They will be ready for your use in content creation soon.


***

## V2.1.9 2023-03-07
See above

## V2.1.8 2023-02-14

## V2.1.7 2023-02-13

## V2.1.6 2023-02-05

## V2.1.5 2023-02-03
- Update the server to use latest most secure NodeJs. Update from v14 to v18
 
Technical
- Introduce a new env var VOLUME_STORAGE to control where the database is located.  This is needed to consider using DO volumes which will encrypt data at rest.

## V2.1.4 2023-02-02
- Issue [1038](https://github.com/edehr/edehr/issues/1038)- EHR Tables with check sets now show proper labels and not the database keys
- Deal with some tech debt around handling of checksets
- Patient DoB works great. It now properly handles changes to the patient age and users edit DoB via a dialog that lets them edit the month and day (leaving the year to the calculation).



## V2.1.3 2023-01-31
- Fix crash if condensed view encountered any EHR data that had the meta information before any page data.

Technical
- Introduce a new env var VOLUME_STORAGE to allow better control of where database is located.  Precursor to using DO volumes to place the databases into a storage that is encrypted at rest.

## V2.1.2 & V2.1.1 2023-01-28
- LMS pages left hand navigation can be collapsed
- Condensed view lets users collapse EHR tables
- Fix issue with unlinked activities that prevented instructors from working with their course listings.
- Fixed issue with clearing previous visit information when user authorizes from LTI
- Fix problem with Safari that prevented iPhone mobile support.


# V2.1.0 2023-01-23
Major updates.
- Draft reports/assessments
- Verification process for reports/assessments
- Student dashboard with listing of all their activities. Allows students to see all instructor feedback in one place and to switch to other activities from withing the application.
- Using a new look ahead module. (The previous one was no longer being maintained and it would not close on tab out to next input.)
- LMS pages have left hand navigation to make it easier to find everything. Tool menu is still in place.

Minor changes
- Improve management of simulation day/time
- Instructors: sort activities
- Improve the EHR nav panel "has data" indicators. Before these would report data when in fact the page had just an empty table.
- Reduce tech debt throughout all code areas that were touched to implement draft row feature.

## V2.0.11 & V2.0.12 2022-12-15
- EHR: Add code status and admission notes to the visit details and location record.
- EHR: Add a Discharge Plan page
- Fix the Discharge Summary to display more information
- Resolve issue when editing date of birth. (Note that the year is ignored in the DoB field. It is calculated based on "age" plus the month and day in the DoB field.
- Transfer the code status from the visit record to the patient banner.
- Fix the dialog layout.
- Add the user id to the auth token data

## v2.0.10 2022-11-20

- Navigation panel. Change font size and indentation to make it much easier to see the different levels.
- Students can now find their instructor's comments directly via the Student Tools menu. 
- For EdEHR admin problem solving, improved the LMS consumer page and added a download data button. Instructors can collect this information via the LMS menu option on the Teacher Tools menu.
- Visit sim time accepts times down to the minute. And can set a time earlier than current sim time. 
- All EHR dialogs now have a banner with key patient information.
- Patient name is now always UPPER last name.
- Covid vaccine, Psychosocial layout


## v2.0.9 2022-11-06

- Revised documentation for instructors, content creators and students.
- EHR dialog 
   - continuous validation and error checking. 
- AppDialog code is reduced, simplified and much easier to work with, and the layout is more consistent
  - Header now sticks to the top so the control buttons and error text are always easy to access.
- Vitals CVP changed from number to text to match other vital sign inputs
- Vitals chart oxygen was not displayed. Fixed
- Vitals add blood glucose
- Vitals remove 00:00 formatted time value
- Medications - show schedule options for both scheduled and prn.
- MAR page layout revised to be come compact
- MAR add PRN and place at top
- New layout for MAR Summary tab
- New layout for MAR dialog. Show medication instructions.
- Hematology; add validation to PBF and fix calculations on bad input.

## v2.0.8 2022-10-28

Instructor experience
- EHR condensed view sorts side menu
- Condensed see view shows details about the seed
- On the course list, to compensate for a problem with D2L, we'll show the Learning Object name beside the activity name
- Default to show button labels for instructors

Student experience
- Make inactive EHR tab more clickable. (e.g. see Integumentary
- DoB works on the patient banner and the demographics

Demo modes
- Introduce multiple sample cases for EHR only demo
- EHR only demo now lets user save the case study to a file that can later be imported into a case study seed
- Display sim time on EHR only banner
- Update the EHR sim time when the case study is loaded and after every user edit

Medications and MAR
- MARs use the simulated visit day and time so now Mar "today" is based on sim time.
- Overdue flag for medications past current sim time.
- MAR option for each medication separate from others. (Key ask from stakeholders.)
- Mar today page content is now more compact
- MAR uses 24hr time format instead of the former 00:00 format

EdEHR
- Place link to version release notes into footer.
- About pages reworked.  Three sections: the EdEHR project, the [edehr.org](http://edehr.org/) services, and collaborations.
	- Collaboration pages for hematology, wound assessment, Erin Johns, pharmacy technician,  chemistry and histology
	- Hematology and Wound both have screen shots to illustrate and click through into the EHR only demo to let user try the case study.

Technical
- Extend token expiry until app can better handle expiry
- Speed up page loading by using gzip in nginx
- Move some code to client side for production
- Move client side EHR def files to a location that matches server side
- Move common code, client side, to common directory 
- Move updateEhrDataMeta to common location to share with client 
- LTI verification code now uses async to respond to errors without crashing the app.
- Sim time calculation fixed

## v2.0.7 2022-10-21

Instructors
* Instructor's class list is now sorted by student name throughout the app.
* The EHR condensed view now displays content for large text fields.
* When viewing activity list you can now also see the associated learning object. This is to help D2L users who only see the LTI connection name for activities.

Demo modes
* The EHR only demo can now be run with different case studies by specify the case study key. Currently just three available: wound, pbf, and erin2Seed. More will come.  These are used in the new about collaboration pages.
* The EHR only demo can now use files that are provided with the EdEHR (e.g. no files uploaded to an instance of EdEHR)
* The EHR only demo has a download feature!  This makes it really easy to extend a demo case study and save the new work. This saved copy can be imported into a case study (seed) later.

Medications and MAR
* Single medication per MAR
* Condense format to see more per page.

EdEHR
* Split the about pages into three:  the EdEHR project, the edehr.org SaaS and collaborations.

Technical
* Compress static files coming from server to improve page loading speed significantly
* JWT tokens have expiry (before they were open ended)



## V2.0.1 to V2.0.6 2022-10-9

EHR
* Date of birth field now uses the person's age to compute the displayed year.  DoB is now on patient context banner.

Instructor
* Remove need to set custom parameter when setting up LTI connections.  Now LMS administrator can create ONE connector to the EdEHR and then allow instructors to use this connector where ever. 
* New activities are NOT linked to learning objects by the system (formerly done via the custom parameter). An instructor MUST select the learning object (or make and use a new one) when the activity is used the first time. This is essential before a student can use the activity link in the LMS.
* Default to showing button labels for instructors.
* Instructors can evaluate student's work in either the condensed or the EHR view. Now these two views use the same controls for evaluation (before these controls were different and behaved differently.)
* Instructors during evaluation of student work can now enter evaluation notes when viewing a record the dialog. The dialog now allows user to access content in the background.
* Fix duplication of default (empty) seed.
* Sort seed list.

Hematology
* Hematology pages updated based on collaboration with BCIT hematology team.

LTI
* LTI user data is automatically updated if different from before. (Other objects like activity, consumer etc were automatically updated.)
* Rework the user authorization sections to be more rigorous.  The changes include introducing expiry dates for all user access. The default is one day after which the user will need to return to the LMS to get a fresh token.
* Rework the authorization process (LTI handling)
* LTI defaults to student in the case it gets an unexpected user role from the LMS.

Demo modes
* When user is actively using the EdEHR the buttons to activate the two demo modes are not visible.  Instead the user sees two buttons. One to return to their work and the other to exit.
* If a user is working in the full demo and then uses an activity in an LMS the page load process stops the full demo and clears the data. TODO add a warning. (low priority).
* Prevent use of full demo or EHR only demo when using a LTI connection. Prevent use of EHR Only demo when using Full demo.


EdEHR
* Fix student was able to edit content after submit.
* Fix display of table embedded in another table row.
* Fix tables that did not show all column names. 
* Error handling. Introduce an Errors and Page Not Found page.
* Stylistic changes
* Fix page scrolling after closing a dialog box.
* Display the app name and version in the footer.
* Prevent student's working data from getting into any logs.

Error handling
* Added an Error page to the client side.
* Improve experience when network to the api is broken.
* If needing to display any JWT token in a debug console we use a hash so the real token is not shown and any data in that token is not accessible in the log files.
* Restore display of system message (error handling)

Technical
* Include a server side logger specifically for authorization. Always disabled. Use only in dev or test environments.
* API server side tracing
* Add Sentry to handle errors and send notifications in real time.
* Update packages to keep project up to date and secure.
* Working to resolve a page not found after student submits. The post-submit dialog shows the URL.



## v2.0 2022-08-30

Significant changes some breaking api changes

* The original EdEHR concept focused on the student experience. This release is focused on the instructor and course content creators. The V1 version of EdEHR did support these roles yet the user interface and code was very inconsistent. Mainly because the functions needed for these roles were being developed by exploring the needs of these users.  This V2 release has a more consistent approach to both the UI and the code behind.  This was a major rewrite. This included many changes and enhancements to the server API.
* Complete rework of the instructor interface and workflow. Includes improved management class lists and whether students can work on an activity.  Also a really clean new interface for instructors to review student's work outside of the EHR. This makes it much easier to see exactly what work the student has done without the need to page through the EHR.
* Improved seed (case study) management. Includes new view of the ehr content in a way that is easy to read and doesn't require extensive paging through the EHR interface.
* When viewing the list of seeds you can now filter the list based on whether the content uses a particular EHR page. For example, you can select all seeds that contain vital signs data.
* EHR changes include a new patient information banner that can be expanded to see details or collapsed to allow the user to have more screen space for working in the EHR
* New menu and navigation systems that are consistent across the various user groups. Everyone sees the application banner. Instructors and students have their own second level application menu bar and their own drop down tool menu.
* General usability improvements for both the student and instructor. 
* Reduce confusion around Activity and Learning Object
* Seed deletion and duplication fixing server side error response
* Demo logout cleans up the database and removes all artifacts.
* New branding
* API Change: LearningObjects (assignments) now can provide count of all activities using them.
* LTI error handling improved
* Admin pages are much more complete. 
* More extensive extraction of display text into components that, someday, can be translated.
* Simulation time and EHR time format changes.  The EHR data now has a 'meta' element that contains the simulation time. This is largest ("most recent")  visit day and time. The EHR table forms with record headers make sure that new records are in chronological order (e.g. you can't create a record for a time before the current simulation time)
The simulation time is recalculated after every page save.  
* EHR page definitions and utilities are now shared between server and client
* Admin seeds pages has a download all backup
* Automatic database transformations happen when the server starts.  These handle conversion of visit time values from the previous 00:00 format to the new 0000 format and the creation of initial simulation time. These transformations work on all seeds and all student activity data records.


## V1.1.19 2022-06-09
* Four significant additions: New ehr context banner, rewrite the About page, new calculating EHR types to support Hematology, and allow EHR users to submit, optional and completely anonymous feedback.
* Context banner, In preparation of providing simulation controls (care giver name, profession, encounter day and time).
* * Moved the EHR context banner to just under the second top level menu.  Now there is the application level (Home, About, etc) then, for instructors there is a second level with actions for instructors and content creators, and now for all a new level for users viewing and working with EHR pages there is now the simulation context banner.
* * Substantial simplification of the evaluating instructor and student's experience with this area.  Cut out a lot of complicated code that attempted to do way too much. For example instructors no longer have a save and next button while evaluating students. It was too complex.
* * Move the student's 'submit' button on the navigation panel a submit button on the EHR level
* About page text
* * Rewrote the About page with more details about the history of EdEHR.  Also added content for edehr.org when the host server is the edehr.org server.  This includes the edehr.org Terms and Conditions and Privacy Policy.
* * Add mailto link conversion in the text to html directive to support the mailto edehr.org

* Add new calculation types to support Hematology
* * multiply each source value by a factor "multiply(0.25)" and "multiply(1.25)" to get a +- 25% range
* * average of all source inputs
* * product of all source inputs (a * b * c * ...)
* * Hematology forms use these new types

* Reintroduced the collection of feedback from students after submission.

## v1.1.18.hf 2022-05-30
* Hematology custom page with two tables: CBC and PBF
** The key feature required is for the create a PBF dialog to appear based on a button on every CBC data row. The PBF dialog needs to embed the CBC row data. 
* Add ehr_embedded to the dataInputTypes and embedRef to the elementProperties
Redo the events that operate the report pdf-like view. Using the event bus to allow for other components to manage the event rather than limit to just the parent component.
* Add new properties to EHR Inputs tableAction and tableActionLabel to control this one-row-opens-another table's create dialog. With these new properties we can no easily create this action in other parts of the ehr simply through a configuration change.
* All tables now use the label property as a title on the main page (table display) and as a title when using the dialog form; either as input or as read only.

* Minor
** AppDialog fix scrolling by setting height of the inner ehr content.
** Add a seed for ehr only demo mode for the development mode. This is useful for trying things out in development.
** Compact form layout and update PBF report icon
* Keep hotfix from version v1.1.16.

## v1.1.17.hf 2022-05-22

* Add a new way to display a row of a ehr table as a pdf like report.
* Begin work on a Hematology custom page
* Fix typo Sanginous to Sanguineous
* Continue work on the EHR only demonstration mode adding actions to the navigation side panel (describe activity, scratch pad and as submit note for the user).
* Keep hotfix from version v1.1.16.


## v1.1.16 2022-05-17
* Critical fix required to prevent the demonstration mode logout from deleting the main consumer data. Fortunately this only affected one user with no critical data loss. The hotfix prevents the logout from calling the API. See comments in the code to address the problem long term.

## v1.1.16
* Privacy policy updated. Main change removed any mention of collecting user's email address. EdEHR no longer does this.
* Improved the EHR patient information banner.
* Stylistic changes
* Add an EHR only demo feature so everyone can see what the EHR looks like without needing to set up a learning management system or the need to run the full demo (available by request to info@edehr.org)


## v1.1.15 2022-05-02
* Patient information
   * Able to retrieve and use patient information in a number of locations, including banners and in new data fields
   * New patient data handling
   * New display form field to show patient name, DoB, location etc.
   * Revise the EHR banner with patient data
   * Support patient for types:  ehrDOB,    ehrPHN,     ehrPatientName,    ehrLocation
* two changes to privacy policy
   * change "Access logs. As most websites on the internet" to "Like most websites on the internet"
   * remove the line "At this time the Services also collect your email address as entered into your LMS.  This data is not used and a future version of the Services will stop collecting it."  The EdEHR no longer collects user email addresses.
* Some minor text edits on the home and about pages.
* The BCCampuse environment scan report from 2018 is no longer available at http://solr.bccampus.ca:8001/bcc/file/cfc0515c-296f-4711-9811-8be605e661e4/1/EdEHR_Env_Scan_June%204_2018-%20Published.pdf.  A copy is not available via https://edehr.org/assets/EdEHR_Env_Scan_June 4_2018-Published.pdf

* Improve how dialogs are moved around and how they appear and operate on tablets (touch devices)
* Tighten up the EHR layouts
* Adjust side panel EHR page navigation. This listing of pages now scrolls making it easy to get to a page.
* Adjust layouts for smaller devices (tablets)
* Add chevron arrows to the top level groups to help users notice these grouping elements. Will validate with users.
* Place cancel and, if used, save button at the top of dialogs to make it easier to close them, especially if they are very long. 


## v1.1.14 2022-04-30
* Add new datatypes VisitDay and VisitTime
** VisitDay is the current hospital visit day: 0, 1, 2, 3, 4
** VisitTime is presented as a drop down list with options from 00:00, 00:30, 01:00, .... 23:30
* Made adjustments to all existing fields previously call day
* Changed fields with date before the simulation to accept text and added helper hint to say things like "one month before visit", "2 years ago", etc.
* Added numeric validation on the Vital page
* Fix some LTI error handling.  For example, if a LMS configuration uses the wrong key or secret the user will now see an error message and not just a spinning wheel.


## v1.1.13 2022-04-27
* Prevent instructor from editing content while evaluating student work
* Fix defect in API error handling
* Create a means to edit the demo LMS activities
* fix how we obtain the app version (e.g. v.1.13)

## v1.1.12 2022-04-21
* Add blood analysis form and hematology page
* Enhance lab requisition ehr form
* Automate the extraction of EHR configuration from the spreadsheet.
* On the EHR configuration spreadsheet
   * Add comments field and remove datacase field
* In the automation trim data to match previous format
* Fix server scripts and package lock file
* Need to require the package-lock file is version 1
   * Add a unit test to verify.
* Discover npm scripts did not glob all files as expected. Must quote file patterns.
   * Then had to fix many lint errors.


## v1.1.11 2022-04-12
* Server side tooling
* Add API end points. Include query consumers/seeds and clean up old demo consumers and objects
* API token needed to access these end points.
* Add end points to get consumers and seeds for admin and backup usage
* With consumer list can answer questions like "what consumers are on this server?"
* With clean up can remove older demo consumers with all their objects.
* Update demo unit test to reflect changes to demo user list


## V1.1.10 2022-04-01
* Add ability for user (instructor) to switch role (student) (later found this to be completely unusable)
* In the evaluation section make the return to classlist affordance a button and place it in a more logical location

