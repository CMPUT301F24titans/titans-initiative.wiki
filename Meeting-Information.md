## Tuesday, Oct 1:
> Meeting Topics
* First meeting in-person.
* Project Part 1 completed previous week.

## Tuesday, Oct. 8:
> Meeting Topics
* Created UI Design Files using Figma.
* Organized additional in-person meeting for Oct. 10 to complete Project Part 2 requirements.

## Thursday, Oct. 10:
> Meeting Summary
* In-person meeting to discuss the overall plan for **UI Design** (i.e. How many screens for each user, what each screen consists of), **CRC Cards** (created all necessary cards, developed a list of collaborators for each card), and assigned priorities as a team for all **User Stories**.
> Meeting Topics
* UI Design (~30% Complete)
* CRC Cards (~25% Complete)
* User Stories (~90% Complete - populate in Github)
> Action Items:
* UI Design for Organizer (Jiahao)
* CRC Cards (Sho, Abisola)
* UI Design for Admin (Jiaqi)
* UI Design for Entrant (Jakob)
* User Stories (Jakob)

## Friday, Oct. 18:

> Meeting Summary
* Jakob and Sho met in-person to discuss development for the Entrant user. Created an Android Studio project and uploaded it to Github. Below is the plan for development (subject to change).

> Development Plan for Entrant User (in order of priority and only for Project Part 3):
* Fragment design (xml)
* Link fragments
* Add fragment functionality (develop fragments)
* Black box test cases
* White box test cases
* Review requirements

## Tuesday, Oct. 22:

> Meeting Summary
* WHAT HAS BEEN DONE:
* Planning complete.
* New assignments complete (Entrant: Sho and Jakob, Organizer: Jiahao and Abisola, Admin: Jiaqi and Ahsan).
* Little/no work has been completed for app so far.
* ROADBLOCKS:
* Jakob and Sho: Last week was time restrictive due to midterms, however, no roadblocks moving forward.
* Jiahao and Abisola: Time restrictive this week due to midterm, plan to start development Thursday.
* Jiaqi and Ahsan: (Not at meeting)
* NEXT STEPS:
* Jakob and Sho: To complete xml development for each screen in UI design for Entrant by Saturday. Determine which Issues, related to the Entrant user, to resolve in order.
* Jiahao and Abisola: To setup meeting to delegate tasks for Organizer portion of app.
* Jiaqi and Ahsan: (Not at meeting)

## Saturday, Oct. 26:

> Meeting Summary
* Sho and Jakob met in-person to work on developing fragments for entrant user, all necessary fragments have been created and developed (may need changes in the future depending on future roadblocks).

> Fragments Created:
* Create Profile
* Edit Profile
* My Events
* My Applications
* Event Details
* Application Accepted
* Application Rejected
* Submit Application Form

## Tuesday, Oct. 29:
> What has been done:
* Sho & Jakob - finished development of fragments for Entrant UI, created Firebase for project.
* Jiahao & Abisola - almost finished development for Organizer UI
* Jiaqi & Ahsan - created outline of fragments for Admin UI.
> Roadblocks:
* Jiaqi - 3 midterms over next week so time constraint for meetings.
> Next Steps:
* Sho & Jakob refining Entrant UI design of fragments, plan to complete requirements US 01.01.01, US 01.01.02, US 01.02.01, and US 01.02.02 for next week.
* Jiaqi & Ahsan to implement fragments for Admin fragments, plan to complete requirements US 03.04.01, US 03.05.01, US 03.06.01 for next week.
* Jiahao & Abisola to finalize fragments for Organizer fragments, plan to complete US 02.01.01, US 02.02.01, US 02.01.02, US 02.05.02 for next week.

## Friday, Nov. 1:
> Meeting Summary:
* Sho & Jakob met in-person to update UI design for Project Part 3.
> What has been done:
* Added a common homepage for all users of app.
* Changed Admin user UI to match rest of app.
* Changed homepage for Entrants and Organizers.

## Saturday, Nov. 2:
> Meeting Summary:
* Sho & Jakob met in-person to work on development of Entrant user.
> What has been done:
* All fragments finalized in Android Studio
* Navigation between fragments has been developed and should be finalized by next meeting (Nov. 3)
* Created classes for User, Waitlist, Event, EventArrayAdapter, and ProfileView.

## Sunday, Nov. 3:
> Meeting Summary:
* Sho, Jiahao, and Jakob discussed and implemented firebase for project, refer below for more information.
> Firebase Details:
* Merged in main branch on github.
* There will be 2 main collections: **Events** & **Users** 
* **Events** will comprise of event_name, organizer, created_date, event_date, event_description, event_picture, QR code, waitlist[], final_waitlist[], enrolled[]
* **Users** will comprise of name, email, phone_number, events[], applications[]
* Note: The data in these collections is subject to change.

## Tuesday, Nov. 5:
> What has been done:
* Sho & Jakob - updated UI design, implemented Firebase database and Firebase anonymous Authentication (US 01.07.01), navigation across all Entrant fragments.
* Abisola & Jiahao - updated UI design, implemented functionality for Created Events and My Events.
* Jiaqi & Ahsan - In-progress with US 03.04.01, US 03.05.01, US 03.06.01.
.> Roadblocks:
* Jiaqi & Ahsan awaiting on facility being created for US 03.07.01.
> Next Steps:
* Sho & Jakob - profile editing option (US 01.02.01, US 01.02.02, US 01.03.01, US 01.03.02, US 01.03.03, US 01.04.03, and US 02.01.03.
* Abisola & Jiahao - implement functionality for Create an Event, Delete Event, and Edit Event.
* Jiaqi & Ahsan - finish implementation on US 03.04.01, US 03.04.01, US 03.06.01, and US 03.07.01.
* Everyone to finish UML diagram and test cases (white box & black box).

## Tuesday, Nov. 19:
> Next steps: 
* Sho - plan to finish requirements (US 01.01.02, US 01.01.01) by EOD Thursday (to collaborate with Jakob).
* Jakob - plan to finished requirements (US 03.01.01, US 03.02.01) by EOD Thursday (to collaborate with Sho). Will also plan to finish remaining unfinished admin requirements (US 03.01.02, US 03.03.01, US 03.03.02, US 03.07.01, US 03.06.01) by EOD Sunday.
> Completed Previous Work Week:
* Jakob - US 01.07.01, US 01.04.03, US 01.02.02, US 01.02.01, US 02.01.03, US 01.03.03, US 03.05.01, US 03.04.01
> Roadblocks:
* Jakob - no roadblocks on my end.

## Thursday, Nov. 21:
> Meeting Summary:
* Sho, Jakob, and Jiahao met to discuss next steps for app development.
> Next Steps:
* Jiahao - develop QR code (US 02.01.01) & ability to save QR code by Sunday.
* Sho - develop ability for users to upload pictures, will implement all related user stories on Sunday as team.
* Jakob - US 02.03.01 and notification related user stories. Plan to complete 02.03.01 by Sunday.

## Sunday, Nov. 24:
> Meeting Summary:
* Sho, Jakob, Jiahao, and Abisola met in-person to get updates on what has been done as well as next steps.
> What has been done:
* Jakob - US 02.03.01, US 02.01.01 (ONLY did storing and creation of event in firebase/app, Jiahao did ALL work on QR code)
* Sho - 
* Jiahao - 
* Abisola -
> Next Steps:
* Jakob - To complete user stories US 01.01.02, US 03.07.01, US 03.03.02 by Tuesday, Nov. 26
* Jiahao - To complete user stories US 02.05.02 by Tuesday, Nov. 26
* Sho - To complete image related user stories (US 01.03.01, US 01.03.02, US 02.04.02, US 02.04.01) by Tuesday, Nov 26
* Abisola - Research on notifications in android studio so that we may finish notification-related user stories after Tuesday, Nov. 26

## Tuesday, Nov. 26:
> What has been done:
* Jakob - US 03.07.01, US 03.03.02, US 02.01.01 (Event Creation)
* Jiahao - US 01.01.01, US 01.06.01, US 02.02.01, US 02.01.01 (QR Code), US 01.06.02,
* Sho - 
* Abisola - 
> Next Steps:
* Jakob - To complete US 01.05.03, US 01.04.01, US 01.04.02, US 01.05.02, US 02.05.01, US 02.07.01, US 02.07.03, US 02.07.02 by Saturday, Nov. 30
* Sho - To complete US 01.03.01, US 01.03.02, US 02.04.02, US 02.04.01, US 03.03.01, US 03.06.01, US 01.01.02 by Saturday, Nov. 30
* Jiahao - To complete US 02.06.01, US 02.06.04, US 02.05.03, US 02.06.03, US 02.06.02, US 02.05.02 by Saturday, Nov. 30
* Abisola - To complete white box and black box test cases by Saturday, Nov. 30
> Roadblocks:
* Jakob - No roadblocks on my end
* Sho - Firebase Storage setup
* Jiahao - No roadblocks

## Saturday, Nov. 30:
> What has been done:
* Jakob - US 01.05.02, US 01.05.03, US 02.05.01, US 01.04.01, US 01.04.02, US 02.05.02 (with Jiahao), US 01.01.02, 02.07.01
* Jiahao - US 02.05.02 (with Jakob)
* Sho - US 01.03.01, US 02.04.01, US 03.06.01
> Next Steps:
* Jakob - US 02.07.03, US 02.07.02, US 01.05.01, US 02.02.02, US 02.02.03
* Jiahao - US 02.06.01, US 02.06.04, US 02.06.03, US 02.05.03, US 02.06.02
* Sho - US 01.03.02, US 02.04.02, US 03.03.01
> Roadblocks:
* Everyone - time but we will try our best!