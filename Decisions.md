# Decisions

Decisions that hold across the specs.

- **Everything is in English**: questions, screens, messages and emails.
- **Question types**:
  - Multiple-choice: exactly 3 options, one correct, worth 1 point.
  - Open number-series: a series of whole numbers with an optional `+` (e.g. `60, 65, 70, 70+`), worth 4 points, minus 1 per wrong, missing or extra entry. Order is ignored and duplicates are not allowed.
- **Exam**: all questions, shuffled per candidate (options too), no time limit, answers are autosaved, one attempt per invite, no expiry on the link. A submitted exam cannot be reopened.
- **Results**: scored automatically. Examiners can override a question score with a note, and must release the result before the candidate sees it. The pass mark is fixed at 80%. Candidates see only the total, percentage and pass/fail.
- **Question edits** apply to exams started afterwards; answers keep the question version they were given. Deleted questions cannot be restored.
- **Examiner accounts**: created by an administrator, who is an examiner with extra rights. The first administrator is created at setup. There is no password reset and no promotion to administrator.
- **Removed from scope**: tagging questions by TCRR chapter (story 004) and setting an exam window or expiry per candidate (story 006).
- **Unanswered open question** scores 0 points (implementation decision, to be confirmed: spec 006 open question 3).
