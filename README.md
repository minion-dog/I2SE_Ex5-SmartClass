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

## Testing strategy

The Ex2 suites stay and grow: logic unit tests, rules tests on the Firebase emulator, browser tests for the lecturer and the student (desktop and phone sizes), planted-bug runs, and an accessibility check. Each milestone adds its own tests and a test report. The pilot (M2) is the real-world test.

## AI use

AI tools are used and logged in `AI_USAGE.md`. We can explain every line we submit.
