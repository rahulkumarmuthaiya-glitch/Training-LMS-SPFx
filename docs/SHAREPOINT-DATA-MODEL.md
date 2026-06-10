# SharePoint Data Model - Training LMS SPFx

This document defines all SharePoint Lists and Libraries used in the Training & Learning Management System (LMS).

Naming Convention:

* All lists use LMS prefix
* Internal names use PascalCase
* Avoid spaces in internal names

---

# 1. List: LMSCourses

Purpose:
Stores all training course master data.

List Type:
Custom List

| Display Name      | Internal Name     | Type                   | Required | Purpose                            |
| ----------------- | ----------------- | ---------------------- | -------- | ---------------------------------- |
| Title             | Title             | Single line text       | Yes      | Course title                       |
| CourseCode        | CourseCode        | Single line text       | Yes      | Unique course code                 |
| CourseDescription | CourseDescription | Multiple lines of text | Yes      | Course details                     |
| Category          | Category          | Choice                 | Yes      | Technical / HR / Compliance        |
| DurationHours     | DurationHours     | Number                 | Yes      | Training duration                  |
| Trainer           | Trainer           | Person or Group        | No       | Trainer name                       |
| CourseStatus      | CourseStatus      | Choice                 | Yes      | Active / Inactive                  |
| DifficultyLevel   | DifficultyLevel   | Choice                 | No       | Beginner / Intermediate / Advanced |
| ThumbnailUrl      | ThumbnailUrl      | Hyperlink              | No       | Course image                       |
| DueDays           | DueDays           | Number                 | No       | Completion deadline                |
| IsMandatory       | IsMandatory       | Yes/No                 | No       | Mandatory course                   |
| CreatedByUser     | CreatedByUser     | Person or Group        | No       | Course creator                     |

Choice Values:

Category:

* Technical
* HR
* Compliance
* Management
* Security

CourseStatus:

* Active
* Inactive

DifficultyLevel:

* Beginner
* Intermediate
* Advanced

---

# 2. List: LMSTrainingAssignments

Purpose:
Stores employee training assignments.

List Type:
Custom List

| Display Name         | Internal Name        | Type                   | Required | Purpose              |
| -------------------- | -------------------- | ---------------------- | -------- | -------------------- |
| Title                | Title                | Single line text       | Yes      | Assignment title     |
| Employee             | Employee             | Person or Group        | Yes      | Assigned employee    |
| EmployeeEmail        | EmployeeEmail        | Single line text       | No       | Employee email       |
| Department           | Department           | Single line text       | No       | Employee department  |
| Course               | Course               | Lookup                 | Yes      | Lookup to LMSCourses |
| AssignedDate         | AssignedDate         | Date and Time          | Yes      | Assignment date      |
| DueDate              | DueDate              | Date and Time          | Yes      | Completion due date  |
| AssignmentStatus     | AssignmentStatus     | Choice                 | Yes      | Pending / Completed  |
| CompletionDate       | CompletionDate       | Date and Time          | No       | Completion date      |
| CompletionPercentage | CompletionPercentage | Number                 | No       | Training progress    |
| AssignedBy           | AssignedBy           | Person or Group        | No       | HR/Admin user        |
| Manager              | Manager              | Person or Group        | No       | Employee manager     |
| Remarks              | Remarks              | Multiple lines of text | No       | Additional comments  |

Choice Values:

AssignmentStatus:

* Pending
* In Progress
* Completed
* Overdue

Lookup Configuration:

* Course → LMSCourses:Title

---

# 3. List: LMSLearningHistory

Purpose:
Stores employee completed training history.

List Type:
Custom List

| Display Name      | Internal Name     | Type                   | Required | Purpose                |
| ----------------- | ----------------- | ---------------------- | -------- | ---------------------- |
| Title             | Title             | Single line text       | Yes      | Learning history title |
| Employee          | Employee          | Person or Group        | Yes      | Employee               |
| Course            | Course            | Lookup                 | Yes      | Completed course       |
| CompletionDate    | CompletionDate    | Date and Time          | Yes      | Completion date        |
| CompletionStatus  | CompletionStatus  | Choice                 | Yes      | Completed / Failed     |
| Score             | Score             | Number                 | No       | Training score         |
| Feedback          | Feedback          | Multiple lines of text | No       | Employee feedback      |
| CertificateStatus | CertificateStatus | Choice                 | No       | Future enhancement     |
| LearningHours     | LearningHours     | Number                 | No       | Total hours            |

Choice Values:

CompletionStatus:

* Completed
* Failed

CertificateStatus:

* Pending
* Generated

Lookup Configuration:

* Course → LMSCourses:Title

---

# 4. List: LMSNotifications

Purpose:
Stores LMS notification records.

List Type:
Custom List

| Display Name      | Internal Name     | Type                   | Required | Purpose               |
| ----------------- | ----------------- | ---------------------- | -------- | --------------------- |
| Title             | Title             | Single line text       | Yes      | Notification title    |
| NotificationType  | NotificationType  | Choice                 | Yes      | Assignment / Reminder |
| Recipient         | Recipient         | Person or Group        | Yes      | Notification receiver |
| Message           | Message           | Multiple lines of text | Yes      | Notification content  |
| IsRead            | IsRead            | Yes/No                 | No       | Read status           |
| SentDate          | SentDate          | Date and Time          | Yes      | Notification date     |
| RelatedCourse     | RelatedCourse     | Lookup                 | No       | Related course        |
| RelatedAssignment | RelatedAssignment | Lookup                 | No       | Related assignment    |

Choice Values:

NotificationType:

* Assignment
* Reminder
* Completion
* Overdue

Lookup Configuration:

* RelatedCourse → LMSCourses:Title
* RelatedAssignment → LMSTrainingAssignments:Title

---

# 5. List: LMSAuditLogs

Purpose:
Stores audit tracking information.

List Type:
Custom List

| Display Name | Internal Name | Type                   | Required | Purpose                  |
| ------------ | ------------- | ---------------------- | -------- | ------------------------ |
| Title        | Title         | Single line text       | Yes      | Audit log title          |
| ActionType   | ActionType    | Choice                 | Yes      | Create / Update / Delete |
| ActionBy     | ActionBy      | Person or Group        | Yes      | User action              |
| ActionDate   | ActionDate    | Date and Time          | Yes      | Action timestamp         |
| ModuleName   | ModuleName    | Single line text       | No       | LMS module               |
| ItemId       | ItemId        | Number                 | No       | Related item ID          |
| Remarks      | Remarks       | Multiple lines of text | No       | Additional details       |

Choice Values:

ActionType:

* Create
* Update
* Delete
* Assign
* Complete

---

# 6. List: LMSCategories

Purpose:
Stores reusable course categories.

List Type:
Custom List

| Display Name        | Internal Name       | Type                   | Required | Purpose           |
| ------------------- | ------------------- | ---------------------- | -------- | ----------------- |
| Title               | Title               | Single line text       | Yes      | Category name     |
| CategoryCode        | CategoryCode        | Single line text       | No       | Unique code       |
| CategoryDescription | CategoryDescription | Multiple lines of text | No       | Category details  |
| CategoryStatus      | CategoryStatus      | Choice                 | Yes      | Active / Inactive |

Choice Values:

CategoryStatus:

* Active
* Inactive

---

# 7. Library: LMSLearningMaterials

Purpose:
Stores all course learning materials.

Library Type:
Document Library

Supported Files:

* PDF
* DOCX
* PPTX
* MP4
* XLSX

| Display Name        | Internal Name       | Type                   | Required | Purpose           |
| ------------------- | ------------------- | ---------------------- | -------- | ----------------- |
| Title               | Title               | Single line text       | Yes      | Material title    |
| Course              | Course              | Lookup                 | Yes      | Related course    |
| MaterialType        | MaterialType        | Choice                 | Yes      | PDF / Video / PPT |
| MaterialDescription | MaterialDescription | Multiple lines of text | No       | Material details  |
| UploadedBy          | UploadedBy          | Person or Group        | No       | Uploaded user     |
| UploadDate          | UploadDate          | Date and Time          | No       | Upload date       |
| MaterialStatus      | MaterialStatus      | Choice                 | Yes      | Active / Archived |

Choice Values:

MaterialType:

* PDF
* Video
* PPT
* Document
* Excel

MaterialStatus:

* Active
* Archived

Lookup Configuration:

* Course → LMSCourses:Title

---

# Role Access Summary

| Role     | Access                                                      |
| -------- | ----------------------------------------------------------- |
| Employee | View assigned courses, learning materials, learning history |
| Manager  | View team progress and reports                              |
| HR/Admin | Full course and assignment management                       |
| IT Admin | Technical support and permission management                 |

---

# SharePoint Best Practices

* Enable version history for all lists and libraries
* Enable document versioning for LMSLearningMaterials
* Configure role-based permissions
* Use indexed columns for filtering
* Use lookup columns carefully to avoid threshold issues

---

# Recommended Indexed Columns

LMSCourses:

* CourseStatus
* Category

LMSTrainingAssignments:

* Employee
* AssignmentStatus
* DueDate

LMSLearningHistory:

* Employee
* CompletionDate

LMSNotifications:

* Recipient
* IsRead

---

# Future Enhancements

* Power BI integration
* Microsoft Teams integration
* Certificate generation
* Online assessments
* SCORM package support
