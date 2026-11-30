# Decisions

Decisions that hold across the specs.

- **Everything is in English**: questions, screens, messages and emails.
- **Question types**:
  - Multiple-choice: exactly 3 options (max 400 characters each), one correct, worth 1 point.
  - True/false: a statement with the options True and False (always in that order), one correct, worth 1 point.
  - Open number-series: a series of whole numbers with an optional `+` (e.g. `60, 65, 70, 70+`), worth 4 points, minus 1 per wrong, missing or extra entry. Order is ignored and duplicates are not allowed.
- **Exam**: all questions, shuffled per candidate (options too), no time limit, answers are autosaved, one attempt per invite, no expiry on the link. A submitted exam cannot be reopened.
- **Results**: scored automatically. Examiners can override a question score with a note, and must release the result before the candidate sees it. The pass mark is fixed at 80%. Candidates see only the total, percentage and pass/fail.
- **Question edits** apply to exams started afterwards; answers keep the question version they were given. Deleted questions cannot be restored.
- **Examiner accounts**: created by an administrator, who is an examiner with extra rights. The first administrator is created at setup. There is no password reset and no promotion to administrator.
- **Removed from scope**: tagging questions by TCRR chapter (story 004) and setting an exam window or expiry per candidate (story 006).
- **Unanswered open question** scores 4 minus the number of its correct entries (every entry counts as missing), never below 0.
- **Default questions**: a new database starts with the 101 imported IWF 2026 questions; deleted questions are not brought back on a later start. Examiners can edit or delete them like any other question.
- **Question source**: the question bank was filled with the IWF Technical Officials' Examination 2026 and its official answer key (101 of 110 questions). The 9 that need free-text or table answers are not imported; see issue #20.
