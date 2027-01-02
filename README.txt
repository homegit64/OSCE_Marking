OSCE MARKING - offline tablet app (UKH School of Medicine)
==========================================================

WHAT IT IS
A web app that installs on iPad / iPhone / Android tablets like a normal app and then works with NO internet.
Marks, signatures and students are stored on the tablet itself. Nothing is sent to any server.
It reads and writes the same files as the desktop OSCE Made Easy V18 (.db, station bundle .json, marked-data .json).

ONE-TIME SETUP (needs internet once)
1. Put this whole folder on any web server that uses HTTPS (browsers only allow offline apps over HTTPS):
     - easiest: GitHub Pages (free), Netlify "drop a folder", or the UKH web server (just copy the files).
     - the server only delivers the app files; it never sees exam data.
2. On each tablet open the web address:
     - iPad/iPhone: Safari > Share > "Add to Home Screen".   IMPORTANT: then open the app from the Home Screen icon.
     - Android: Chrome > menu > "Install app" / "Add to Home screen".
3. Open the app once from its icon while online (it downloads itself). After that, switch on airplane mode to test.

NORMAL EXAM WORKFLOW
Desktop (before exam):
  a) Click "Export for Tablet" (bottom row of the desktop toolbar). Pick the sides, choose a folder.
     It writes tablet_stations_*.json and tablet_students_*.csv (and optionally a full .db).
  b) Copy these files to the tablet (AirDrop, email, USB, cloud drive).
Tablet:
  c) Data tab > Import stations + Import students (CSV)   -or-   Data tab > "Open .db file"  (simplest: loads students + stations + rubrics together)
  d) Marking tab: choose Side, Round, Station, Examiner (E1/E2) > tap a student > score items > Save & next.
After the exam:
  e) Tablet: Data > "Export marks (.json)"  (share to AirDrop / email / Files / USB).
  f) Desktop: the existing "Import marked data" button.  Item scores, ratings, comments and signatures arrive.
  Several tablets? Import each tablet's file into the desktop (or into each other) - newest entry wins.
  Then run the Psychometrics analysis on the desktop as usual.

EXAMINER LOCK (new in 1.2)
Before marking, type your name and choose E1 or E2 (top of the Marking tab). Marking stays locked until both are set.
It is asked again each time the app is opened, so a shared tablet never carries the previous examiner.
Chose the wrong slot?  Tap the other one: confirm the change, then choose which already-marked students to move to the right examiner.
The move is recorded, so when the corrected marks are imported on the desktop (or another tablet) the wrong-slot copy is removed there too.
Ratings now use the desktop scale: Unsatisfactory / Borderline / Satisfactory / Good / Excellent.

TEXT SIZE
Marking screen: A- / A+ buttons in the blue bar. Data tab > Settings > Rubric text size. The choice is remembered.

SAFETY
- Every change is saved on the device immediately.  Still press "Export marks" after each station block: that is your backup.
- The header shows "N not exported" - export when it turns orange.
- Do not clear Safari/Chrome website data and do not use "Erase all data" unless you have exported.
- iPad: install to Home Screen (protects the data from automatic clean-up) and use a device passcode.

FILES IN THIS FOLDER
index.html  (the whole app, includes its own database engine)   sw.js (offline cache)   manifest.webmanifest   icons/
To update the app later: replace these files on the server; tablets pick up the new version the next time they are opened online.

==============================================================
ASSIGNMENT (v1.3.0): only your stations, only your students
==============================================================
Data tab ▸ 🎯 Import assignment.  The desktop app creates one file per station (or per examiner)
with ONLY those stations and ONLY the students of those stations - nothing else can be marked by mistake.
* The examiner slot (E1/E2) chosen by the coordinator is pre-selected; changing it still asks for confirmation.
* One assignment at a time: an assignment for the same exam and day is ADDED; a different exam/day
  REPLACES the tablet (you are warned if you have unexported marks).
* Export marks: the file name contains exam, day, station and slot, and the file carries the exam and day,
  so the desktop files it in the right day automatically.
