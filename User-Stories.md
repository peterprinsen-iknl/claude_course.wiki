# User Stories

Story numbers are stable identifiers shared with the specs (`US-005` is always story 005). Stories 004 and 006 were removed, so the numbering has gaps.

## Manage the question bank

| #   | Story | Spec | Issue |
| --- | ----- | ---- | ----- |
| 001 | As an examiner, I can add a multiple-choice question with one correct answer. | [[001\|Spec-001-add-multiple-choice-question]] | [#2](https://github.com/peterprinsen-iknl/claude_course/issues/2) |
| 002 | As an examiner, I can add an open question together with a model answer. | [[002\|Spec-002-add-open-number-series-question]] | [#3](https://github.com/peterprinsen-iknl/claude_course/issues/3) |
| 020 | As an examiner, I can add a true/false question with the correct answer. | [[008\|Spec-008-add-true-false-question]] | [#19](https://github.com/peterprinsen-iknl/claude_course/issues/19) |
| 003 | As an examiner, I can edit and delete questions. | [[003\|Spec-003-edit-and-delete-questions]] | [#4](https://github.com/peterprinsen-iknl/claude_course/issues/4) |

## Manage candidate access

| #   | Story | Spec | Issue |
| --- | ----- | ---- | ----- |
| 005 | As an examiner, I can invite a candidate by email with a unique exam link. | [[004\|Spec-004-invite-and-revoke-candidates]] | [#5](https://github.com/peterprinsen-iknl/claude_course/issues/5) |
| 007 | As an examiner, I can revoke a candidate's access. | [[004\|Spec-004-invite-and-revoke-candidates]] | [#6](https://github.com/peterprinsen-iknl/claude_course/issues/6) |

## Take the exam

| #   | Story | Spec | Issue |
| --- | ----- | ---- | ----- |
| 008 | As a candidate, I can open my link and read the exam instructions before starting. | [[005\|Spec-005-take-the-exam]] | [#7](https://github.com/peterprinsen-iknl/claude_course/issues/7) |
| 009 | As a candidate, I can answer multiple-choice, true/false and open questions, without a time limit. | [[005\|Spec-005-take-the-exam]] | [#8](https://github.com/peterprinsen-iknl/claude_course/issues/8) |
| 010 | As a candidate, my answers are autosaved so I can resume after losing connection. | [[005\|Spec-005-take-the-exam]] | [#9](https://github.com/peterprinsen-iknl/claude_course/issues/9) |
| 011 | As a candidate, I can submit my exam and see a confirmation. | [[005\|Spec-005-take-the-exam]] | [#10](https://github.com/peterprinsen-iknl/claude_course/issues/10) |

## Review scores

| #   | Story | Spec | Issue |
| --- | ----- | ---- | ----- |
| 012 | As an examiner, multiple-choice and true/false answers are graded automatically. | [[006\|Spec-006-scoring-and-results]] | [#11](https://github.com/peterprinsen-iknl/claude_course/issues/11) |
| 013 | As an examiner, open number-series answers are scored automatically against the correct series. | [[006\|Spec-006-scoring-and-results]] | [#12](https://github.com/peterprinsen-iknl/claude_course/issues/12) |
| 014 | As an examiner, I can override any score and add a note explaining why. | [[006\|Spec-006-scoring-and-results]] | [#13](https://github.com/peterprinsen-iknl/claude_course/issues/13) |
| 015 | As an examiner, I can see an overview of all candidates' scores, with filter, sort and CSV export. | [[006\|Spec-006-scoring-and-results]] | [#14](https://github.com/peterprinsen-iknl/claude_course/issues/14) |
| 016 | As an examiner, I can see whether a candidate passed, with the pass mark fixed at 80%. | [[006\|Spec-006-scoring-and-results]] | [#15](https://github.com/peterprinsen-iknl/claude_course/issues/15) |
| 017 | As a candidate, I can see my final result once the examiner has finished grading. | [[006\|Spec-006-scoring-and-results]] | [#16](https://github.com/peterprinsen-iknl/claude_course/issues/16) |
| 021 | As an examiner, I can see at a glance which questions the candidate answered correctly, because they are highlighted in light green. | [[009\|Spec-009-highlight-correct-answers]] | [#21](https://github.com/peterprinsen-iknl/claude_course/issues/21) |
| 022 | As an examiner, I can see at a glance which questions the candidate answered incorrectly, because they are highlighted in red. (not implemented yet) | [[010\|Spec-010-highlight-incorrect-answers]] | [#22](https://github.com/peterprinsen-iknl/claude_course/issues/22) |

## Manage examiner access

| #   | Story | Spec | Issue |
| --- | ----- | ---- | ----- |
| 018 | As an examiner, I can log in with my email and password, and log out again. | [[007\|Spec-007-examiner-login-and-accounts]] | [#17](https://github.com/peterprinsen-iknl/claude_course/issues/17) |
| 019 | As an administrator, I can add and remove examiner accounts, so only people I choose have access. | [[007\|Spec-007-examiner-login-and-accounts]] | [#18](https://github.com/peterprinsen-iknl/claude_course/issues/18) |