ATTENDLY — STUDENT ATTENDANCE WEBSITE
Updated release

WHAT IS INCLUDED
- The original 79 roll numbers:
  * 253001 through 253068 (68 students)
  * 263301 through 263311 (11 students)
- Daily Present, Absent, and Leave marking
- Automatic individual attendance percentage for every student
- Student name editing
- Batch code and batch display-name editing
- Add a new batch and delete an empty batch
- Add and delete students
- Attendance history, CSV exports, JSON backup and restore
- Responsive desktop and mobile layout
- Website credit: Designed and Developed by RAVIRAJ MAHAJAN

HOW ATTENDANCE PERCENTAGE IS CALCULATED
For each student, Attendly checks every saved attendance session:

Attendance percentage = Present / (Present + Absent) x 100

Leave and unmarked dates are excluded. The percentage is cumulative across
all attendance sessions currently saved in the website. If no Present or
Absent mark exists yet, the website displays a dash (—).

MANAGING STUDENTS
1. Open Student directory.
2. Edit a student's name directly in the Student name field. The change is
   saved automatically when you leave the field.
3. Use the Batch dropdown on a student card to move that student to another
   batch.
4. Select Add student to add a numeric roll number, optional name, and batch.
5. Select Delete student to remove the student. The confirmation explains
   that this also removes that student's marks from saved dates.

MANAGING BATCHES
1. Open Student directory and select Edit batch names.
2. Edit both the Batch code (for example, 263) and Batch display name.
3. Select Save batch changes. Renaming a batch code updates the assigned
   students; their roll numbers and attendance history stay attached to them.
4. Use the Add batch form to create another numeric batch code and its label.
5. An empty batch can be deleted. A batch with students assigned to it cannot
   be deleted until those students are moved or removed.

UPDATING AN EXISTING GITHUB PAGES WEBSITE
1. First open your current Attendly website and go to Settings & backup.
2. Select Download JSON backup. Keep this file somewhere safe.
3. Open your GitHub repository: attendly-attendance.
4. At the repository's main/root level, choose Add file > Upload files.
5. Upload this package's index.html to the repository root. Confirm that it
   replaces the existing index.html (do not put it inside a new folder).
6. Commit the change. Keep the repository and its GitHub Pages settings.
7. Open the same GitHub Pages website and refresh it. If the old page remains,
   do a hard refresh (Ctrl+F5) or reopen the site in a private window.

DATA STORAGE AND BACKUPS
Attendance data is stored in the browser's local storage on the device where
it is entered. It is not automatically synchronized to other devices or sent
to GitHub. GitHub Pages hosts the website files, not the private attendance
records. Use Settings & backup > Download JSON backup regularly. To restore,
use Choose backup file and select the JSON file.

IMPORTANT
- Keep using the same GitHub Pages website address and browser profile to
  continue using the same local browser data.
- Clearing browser site data, changing browser profiles, or changing devices
  may make the locally stored records unavailable. Restore from a JSON backup
  when needed.
- Deleting a student removes that student's attendance statuses from all
  saved dates. Download a backup before deleting students or resetting data.

The website is a standalone HTML file and does not require code editing,
installation, a database, or an external JavaScript library.
