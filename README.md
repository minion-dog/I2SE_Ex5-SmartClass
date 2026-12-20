# SmartClass: course project (Intro2SE Ex5)

Maor Kron & Noam Yaakov Ohayon · Ariel University · Intro to Software Engineering

## What this project is

SmartClass started as our Ex2 (web-based teaching tool):
https://github.com/minion-dog/I2CS_Ex2-smart-class-demo
Live: https://minion-dog.github.io/I2CS_Ex2-smart-class-demo/

In Ex2 we built a working tool for a lecturer and students:

- attendance by a flickering QR code: each phone is signed in with its own Google account, so a friend can't scan for you and a photo of the code sent home has already expired;
- a class photo that counts heads, with each student marking himself in the photo;
- live questions, comments and Kahoot-style quizzes from the phone;
- a lesson recording turned into a transcript and a summary that the lecturer checks before publishing;
- assignment submission with AI feedback before the deadline (ID numbers, e-mails and phone numbers are removed before anything reaches the AI);
- several courses per lecturer and per student.

The course project takes SmartClass from an assignment to a product a real lecturer can run a real semester with.

## Goal

A lecturer opens SmartClass at the start of the semester, adds the course, and uses it every lesson with no help from us. Students use only their phones. Everything runs on free services.

## Milestones

Dates are targets; each milestone ends with a tagged release, a test report and a short demo.

| # | By | Milestone | Done when |
|---|----|-----------|-----------|
| M0 | 2 Dec 2026 | This repo, README, plan | Form submitted |
| M1 | 9 Dec 2026 | Hardening from Ex2 | Join requests tested on the real database; the double reload after joining is fixed; a one-click setup script for a new lecturer's own Firebase project |
| M2 | 16 Dec 2026 | Pilot in a real class | SmartClass used in a real lesson; scan time, number scanned and photo head count measured and written down |
| M3 | 23 Dec 2026 | Lecturer's report on all submissions | A list of submitted repos in, a report per student out, with comparison to the class and suggestions to improve |
| M4 | 30 Dec 2026 | Phone app | The student side installs on the phone's home screen; Android app (Java) if time allows |
| M5 | 6 Jan 2027 | Semester tools | Attendance and grades export (Excel / Moodle format), a semester view per course, accessibility and privacy pass |
| M6 | 13 Jan 2027 | Final | Full test report, short video, final demo in class |

## Specification (short)

**Users:** lecturer (computer), student (phone).

**Functional requirements**

1. FR-1: The lecturer opens a lesson; students join it by scanning one QR code.
2. FR-2: Attendance uses a code that changes every few seconds and works only for a student signed in on his own phone; no passwords.
3. FR-3: The lecturer takes a class photo; the system counts heads and compares with the number registered; each student can mark himself in the photo.
4. FR-4: Live questions, comments, likes and quizzes during the lesson, also anonymous.
5. FR-5: A recording becomes a transcript and a summary; nothing reaches the students before the lecturer approves it.
6. FR-6: Students get AI feedback on an assignment before submitting; the lecturer gets a report on all submissions (M3).
7. FR-7: Several courses per lecturer and per student, each with its own home page.
8. FR-8: Export of attendance and submissions (M5).

**Non-functional requirements**

- Phone first; Hebrew (RTL) and English.
- Privacy: no ID numbers, e-mails or phone numbers are sent to the AI; real class photos never go to the repository.
- Free services only (GitHub Pages, Firebase free tier, Cloudflare Worker, free AI tiers).
- Every control is where you need it; nothing tells the user to do something without a button for it.
- Easy to run: one link for students, one setup script for a lecturer.

**Out of scope:** grading students automatically; tracking students by Wi-Fi, NFC or cameras.

## New ideas (Dec 2026)

**Faster QR scanning from the back of the class (ArUco corners)**

From the back rows the attendance QR is small and fuzzy: the phone can't find the QR's own three corner squares, so scanning is slow and often needs zoom. Today the QR has a plain black square frame around it, but a phone can't detect a plain square either (a classroom is full of squares: slides, windows, the screen edge).

The idea: keep the square frame, and turn its 4 corners into ArUco markers (camera markers with a few big cells and an ID each, 0 to 3):

- The phone finds the 4 markers quickly, even from far away or at a slant, so it knows exactly where the QR is.
- It zooms the camera on that spot by itself.
- It straightens the QR (perspective) before reading it, which helps students sitting at the sides.
- It follows the markers frame by frame, so a shaking hand doesn't lose the QR; a few straightened frames can be combined into one sharper image.
- Each corner has its own ID, so 2 or 3 visible corners are still enough when someone's head is in the way.
- The QR keeps flickering inside a frame that stays still, so the phone stays locked on between codes.

The frame still looks like one clean square; a small white gap is kept between each marker and the frame line. Libraries: OpenCV ArUco (Android), js-aruco2 (web). Test: scan time from the back row with and without the markers.

**More ideas we are working on**

- Zoom students can join a lesson, marked "Zoom"; they still need both checks, and a scan alone is treated as suspicious.
- A whiteboard inside SmartClass: the lecturer draws on the screen instead of the physical board. Often the projector screen covers the board, so drawing on the screen lets the whole room see it, and Zoom students see it clearly instead of a blurry camera shot of the board. The lecturer can draw on top of the current slide too, not only on a blank page; students see the drawing live on their phones; and the board is saved with the lesson's summary and recording.
- Finding faces in the class photo: a friend suggested switching from MediaPipe Face Detector to YOLO (a face-detection model), which may find the small faces in the back rows better. We will compare the two on real class photos.
- The whole attendance takes at most 30 seconds for the entire class: about 3 s to scan, up to about 20 s for every student to find themselves in the photo. To get there: the lecturer's phone uploads the photo straight to the lesson (no step through the PC), the face model is loaded when the lesson opens, the photo is split into tiles that run in parallel (Web Workers), the photo reaches the students right away and the face boxes appear as each tile finishes, and every step is timed so we know which one is slow.
- A face turns green once its student has claimed it, so the faces still blue are easy to spot and the last students find themselves fastest.
- Selfie help (only an idea): a student takes a selfie, the phone compares it with the faces in the class photo and shows "this might be you"; the student still confirms with a tap. Nothing is stored and it runs on the phone only. It is still face recognition (biometric data), so we will not try it before getting permission from the lecturer and the university.
- Upload the class list from a sheet.
- Take Moodle's features and rebuild them better, so one app replaces Moodle and Zoom for a course, with a UX that is obvious even to a 70-year-old.
- The phone as the student card (NFC) to open campus doors, so there is no physical card to forget. Only an idea: we will not try it before getting permission from the lecturer and the university's IT.

## Testing strategy

The Ex2 suites stay and grow: logic unit tests, rules tests on the Firebase emulator, browser tests for the lecturer and the student (desktop and phone sizes), planted-bug runs, and an accessibility check. Each milestone adds its own tests and a test report. The pilot (M2) is the real-world test.

## AI use

AI tools are used and logged in `AI_USAGE.md`. We can explain every line we submit.
