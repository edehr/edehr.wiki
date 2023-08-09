# V2.3 release notes

The following notes explain all the changes that are packaged in the v2.3 release. It's a long list.  

Definition of Terms Used
- LMS = Learning management system, e.g Moodle, D2L Blackboard, etc.
- EHR = Electronic Health Record system as used in healthcare clinical settings.
- LIS = Lab Information System
- EHR pages, refers to any part of the EdEHR application that displays EHR or LIS pages.
- Dashboard, refers to the rest of the EdEHR application where users interact with courses, activities, class-lists, etc
- Activity refers to two things. First is the link in the LMS that connects to the EdEHR. This I call the LMS Activity. When invoked the user is taken to the EdEHR Activity, or just Activity.  Student users immediately see EHR pages and they are added into the Activity's class list. Instructor users see the EdEHR Activity details page. From here the instructor can access the class list or the Learning Object that is linked to the Activity.  Instructors establish this linkage the first time they invoke the LMS link. They are taken to a page that lists all the Learning Objects and they select the desired content.
- Learning Object is EdEHR Content. This object provides the link to the Case Study and describes the intended learning objectives for the use of this case study.  The idea is that many Learning Objects can reused the same Case Study, each with a different set of learning object.
- Case Study is EHR content. It is the charted data for a case study.  These can be fully complete medical records with a patient's medical history and all the assessments and notes from a patient's encounter at a clinic, or they can a bare bones case study with nothing but the essentials required for teaching a healthcare concept.

## Changes in V2.3

### COURSE

Introduce a new Course db object on the server. A Course has many Activities. The system can have many Courses. As before, users select an activity in their LMS that launches the EdEHR. When the EdEHR gets this request is looks to see if anyone else has already requested this activity. If not then the EdEHR creates a db object for this Activity based on the content in the LMS request. Now, the EdEHR also looks to see if there is a Course object, based on the LMS request. If not then the EdEHR creates the new Course object and links the the new Activity to the Course.

EdEHR now has a Course list page. This displays the courses a user has authorization to see.   The user can select to see the Course details

The Course details page lists the activities the user has authorization to see.
The Course details also lets an instructor user to edit the course's custom title and description properties. Some LMS provide the course title and description as seen in the LMS but others don't. These custom fields let instructors give their students the correct information.

### ACTIVITY

The Activity record now has a custom title and description field. Again, this is because some LMS provide this information and others simple provide the name of the connector.  Now, instructors can edit the activity title and description for their students. The edit dialog lets the instructor user select to use the text from the LMS or the text from the Learning Object or custom text provided by the instructor(s).

Instructors can now see what their students see. This oft requested feature appears as a new button on the Activity detail page. Pressing the button changes the instructor's role to that of a student. They are also taken into the EHR area, just as if they pressed the activity in the LMS, as a student. The instructor, as student, can even complete the assignment in the EHR area and submit their work for "instructors to evaluate". In other words, they experience the app just like a student does.  But they also can get back to being an instructor via the top right context menu which has the "Return to my normal role" affordance. Click this and the instructor is taken back to the Activity's detail page, in the instructor role.

Database migrations.  To introduce the new Course object and the new fields the application needs to perform a database transformation. This process looks at the existing records and creates the new course objects as needed.  This happens once the first time the new code release is run on a server.

### SIDEBAR NAVIGATION

The dashboard's sidebar navigation was redesigned to show the user how to access the top level items such as Courses for students and Courses, Learning Objects, Case Studies, etc for instructors. Below the Courses the user will see the currently active Course and below that the currently active Activity.  These two items change depending on the user's selections.
Each link on this sidebar is now a proper link rather than a button. This improves accessibility.
Only show Exit to LMS if there is a return URL (D2L doesn't provide one).
Because D2L does not send the return url the EdEHR will hide the "Return to LMS" feature if there is no return url.


### APPLICATION TYPE: EHR and LIS

Introduce EHR vs LIS branding. When the case study is set to EHR the LIS pages are hidden and all the buttons etc use a colour.  When the case is is for a LIS the EHR pages are hidden and a different colour of button is displayed.
The course content creator determines which AppType goes with the Case Study. 

A future concept is to display a tab bar across the top of the EHR area that can let any user select which app type they want: LIS or EHR.  For now, this selection is done in the Case Studies properties, only.

When this code is first run on a server all existing case studies are examined to see if they contain any content on the hematology page. If they do then the case study will be marked as an LIS application. Note this is just to get started. All case studies can be switched to or from LIS via the case study properties dialog.


### CASE STUDY CATEGORIZATION

Introducing the means to create and edit a list of tags that can categorize case studies. Each learning institution can determine what system of tagging they wish to use. These tags could be used to indicate a case study is for speciality nursing (e.g., SNurse) vs emergency nursing (e.g., ENurse).  Or for med lab instruction a case can be tagged as MLT, or MLA. These are just some options. Note that the application type also categorizes between med lab and clinical learning.


### PAGINATION, SORTING, FILTERING

The number of case studies and learning objects are growing. This is good news because it means the EdEHR is being used.  But this means the page loading time is slowing considerably. One institution's case study page takes nearly 10 seconds to load.

Introducing pagination for the Learning Object and Case Study lists. These pages now respond in well under a second and provide ten items at a time. They can let you sort by name, last update or create date. They let you filter by tag (see above) or by searching for a piece of text in the name or description fields. 


### ACCESSIONING and MEDLAB

Some preliminary accessioning, chain of custody, test status tables are included. These are just to start the discussion.


### STUDENT EXPERIENCE

The student experience when they come to submit their work for evaluation has been simplified. 
Also the student can now read their instructor's evaluation comments directly in the EHR section so they can compare the evaluation with their work.

### FULL DEMONSTRATION
The "Full Demonstration" mode has been hidden from the general public because it was complicated and I needed to be giving people a tour to explain it.  In this release the full demonstration mode will be immediately available because it's been simplified!

IN the full demo, users see two courses. One EHR and the other LIS. All activities are automatically linked to content so the way the demo acts is the way most people will experience the EdEHR.


## Technical notes

- Changed the APIs in many ways. Most notably to let the student and instructor user share the same APIs for getting Courses, Activities, Learning Objects and Case Studies.
- Rename lms-activty to lms-instructor-activity to match lms-student-activity
- Convert client side to use the new single API get activity record and remove use of separate and disparate API calls to get some parts of the activity then the seed then the visit etc.
- Extend the student Dashboard to have Courses as well as the single active Activity. Build the student dashboard and the instructor dashboard to reuse as many parts as possible. This is good for the instructor too when they switch role to see what the app looks like for students because it will look familiar.
- Rework the page loading to use the new larger Activity Record and reduce unnecessary API calls. Also get the page-controller to only handle LTI auth loading, demo page loading and EHR page loading and let all other pages (e.g. LMS side pages) handle their own special needs.
- Add activity data properties to the new ActivityRecord API.  This api object provides all the information that the client needs for a list item on the Activities page.
- Remove link to current activity in application header because the user may select another course and that resets "current activity" to nothing. It seems to create complexity having a top level menu item come and go.
- Introduce date-fn to replace moment(). TODO is to complete the change and remove moment() from the includes to reduce package size.
- Fix layout of zone lms navigation so the Exit LMS button is not on top of the footer.
- When fetching the LearningObject bring along the seed name. Reduce API calls.
- Unlinked activity page - show course title.
- Use mongoose virtuals to compute course title and description
- Update server side tests with new course and course listing
- Server api base controller - improving testing and clean code
- Base controller class standardize constructor and key field
- Base controller code clean up
- More testing for base controller
- Restore many skipped server side tests
- Pagination testing
- Paginated case study results include # of draft rows and #Lobjs using SD
- Modify the Demo dialog to allow developer to change the user id.
- Update UIButton to stop click propagation so the button can be used on a html DOM element that may itself be clickable.
- Rework the page controller which manages the loading of data for all the various entry points.  This time I pushed more responsibility into the individual page loading for all pages except EHR pages. This rework fixes the problem users get when they first arrive in the EdEHR, then wait a while, then refresh.  The arrival URL had a token that would expire. This rewrite does an immediate redirect to remove the token.  This rewrite is needed to support the new Course object and the fact that a user can select a different course and then not have any active Activity.
- Layout adjustments. Restore EHR only demo seed loading. Restore unlinked
- Misc. clean up, banners, instructor class list view, 
- Code clean up.
- Fix how the "eval student" got instructor's activity data from the refresh handler
- Remove use of tag on seed to control LIS vs EHR nav. This was briefly introduced but not widely deployed.
- Fix seed properties dialog, adjust side bar nav layout
- Run npx browserslist@latest --update-db
- Seed model add appType; make dbSeeding faster
- Seed Model: removed the unused fields to indicate app type via booleans and replace with an enum.
- DbSeeding (app start up db transformations) are now faster. The code only does the EHR db updates if the ehr model changes. 
- Change appType to be all upper case
- Fix LObj link to seed. Add app type selection to seed properties dialog
- Nav panel shows menu that matches the seed's appType
- Med pages - accessioning table row configuration fixed
- LTI routes to /ehr that is now redirected based on seed's appType
- Student's ehr context banner. Demo LMS page. Demo autolinking LObjs
- Demo page colour fixes
- Reduce flicker as progress spinner comes and goes
- appType in demo lti chain
- For demo, pass appType through the demo to lit chain to get right app to open
- Update the med lab sample case studies with appType
- Fix setLoading
- Simplify the transfer of demo data from server to client and back to lti
- LMS zone sidebar navigation for instructors. Change to use router link over buttons to do it the Vue way and to allow right click open in new tab.
- UI Spinner has transition to ease visibility when returning from doing work. Note there is no transition going into modal because we need to show the modal quickly.
- Fix app tag list to not show anything if a tag is empty.
- Fix demo case studies to have appType property.
- Course list and Course's activities use table layout
- Add given name and role to page.
- Move course loading from instructor module to course store module.
- Use router-links when possible to follow Vue style.
- Paginate learning object listing page
- Zone LMS side nav only show activity if present. Change course clear act
- Tweak lms side layout for responsiveness
- Filter LObj list by appType (from seed)
- LObj and Seeds now can be filtered by appType
- Default to use appType EHR on seed and LObj listings
- Add search box to Case Studies list page
- Add search bar to learning objects
- Log visits to activity. For product improvement we need to know who uses it and how much. For help in answering instructor's questions such as "When did student X attempt the work?"
- Update package-lock file
- Rename demo LMS
- Activity dialog to edit title and description
- ZoneLmsPageBanner, allow for injection of page title for activity. May use this for learning object and case study too.
- Always hide zone button text, If users are ok with just the icons then come back and remove the unused code
- Case study and LObj page show title in header
- Adjust text on full demo
- Small fixes found while compiling documentation
- Suppress debug stmts from files controller on server
- GoToEhr for student to load correct app type
- Course page on load and if course changes then just clear activity
- When user selects a course from the course list page they may be changing the course from the previous selection.  We need to clear out the activity that was previously selected because it belongs to that previous activity. And then stop. 
- Page controller loading - if not in EHR then skip unneeded api calls
- Revisit EHR/LIS button and link colours
- Use a different colour for EHR than the edehr brand blue.
- Improve the hover colouring to be a shade of the brand colour.
- On Course page the go to ehr needed the appType
- Separate EdEHR application area from EHR area with border
- Start a prototype of tabs to switch between app types
- Add a border across the top of the ehr area using the app type colour scheme
- Student submit process; update text and send user to activity
- Ehr application border add slight rounding border to help distinguish the charting application area from the lms area
- Instructor - move role change from app to page action
- Move the switch role from the instructors drop down menu to the actual activity page. For one because this is where the action is needed and is appropriate and for second because having it available anytime lead to problems. Especially when there was no active activity.
- Demo log out - clear course localstorage
- Restore auto link Lobj for instructor
- Sync auth token as user changes course activity.  Each Activity is associated with a visit record. As the user navigates around and selects a different activity the system notes the new visit record as the current one. But the auth token also contains a reference to the current visit and this needs to be keep in sync with what is now the current one. So update the token.
- Note the token now contains a history of visit changes. See visit-controller.
- Code clean up
- v2.3.0