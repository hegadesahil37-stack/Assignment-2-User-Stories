# Ready-to-copy GitHub Issue Descriptions

Create one GitHub Issue for each story below. Use the title shown and paste the matching body into the issue description.

---

## Issue US-01 – Student Registration
**Priority:** High  
**User story:** As a student, I want to create an account using my student details, so that I can access the Student Activity Management System.

**Acceptance criteria**
- Given the student is on the registration page, when valid required details are submitted, then the system creates an account and displays a success message.
- Given the email address or student ID already exists, when the form is submitted, then the system rejects the duplicate account and displays a helpful message.
- Given required details are missing or invalid, when the form is submitted, then validation messages are displayed and no account is created.

---

## Issue US-02 – Secure Student Login
**Priority:** High  
**User story:** As a registered student, I want to log in securely, so that I can access my personal account and event services.

**Acceptance criteria**
- Given the student has an active account, when correct credentials are submitted, then the student dashboard opens.
- Given an incorrect password is entered, when the form is submitted, then access is denied and an error message is displayed.
- Given a required field is empty, when the form is submitted, then the system requests the missing information and does not log in the student.

---

## Issue US-03 – View Upcoming Events
**Priority:** High  
**User story:** As a student, I want to view upcoming cultural and sports events, so that I can choose activities in which I am interested.

**Acceptance criteria**
- Given the student is logged in, when the Events page is opened, then published upcoming events show title, date, time, venue, and available seats.
- Given no upcoming event is available, when the Events page is opened, then a no-events message is displayed.

---

## Issue US-04 – Search and Filter Events
**Priority:** Medium  
**User story:** As a student, I want to search and filter events by name, category, or date, so that I can find suitable activities quickly.

**Acceptance criteria**
- Given the student is on the Events page, when an event name is entered, then matching events are displayed.
- Given events from multiple categories are available, when a category or date filter is selected, then only matching events are displayed.
- Given no event matches, when the search/filter is applied, then a no-matching-events message is displayed.

---

## Issue US-05 – Register for an Event
**Priority:** High  
**User story:** As a student, I want to register for an available event, so that my participation is recorded.

**Acceptance criteria**
- Given the student is logged in and seats are available, when Register is selected, then the registration is saved and confirmation is displayed.
- Given the student has already registered, when the student tries again, then duplicate registration is prevented.
- Given the event is full, when Register is selected, then registration is not created and an event-full message is displayed.

---

## Issue US-06 – Cancel an Event Registration
**Priority:** Medium  
**User story:** As a student, I want to cancel my event registration, so that I can release my seat when I am unable to attend.

**Acceptance criteria**
- Given an active registration exists and cancellation is allowed, when the student confirms cancellation, then the status changes to Cancelled and the available seat count is updated.
- Given no active registration exists, when registration details are opened, then no active cancellation option is shown.

---

## Issue US-07 – Create a New Event
**Priority:** High  
**User story:** As an administrator, I want to create a new cultural or sports event, so that students can view and join the activity.

**Acceptance criteria**
- Given the administrator has event-management permission, when valid event details are saved, then the event is created.
- Given required event details are missing, when the form is submitted, then validation messages are shown and the event is not saved.
- Given an event is saved as Draft, when it has not been published, then it is not shown to students as an upcoming event.

---

## Issue US-08 – Update or Cancel an Event
**Priority:** High  
**User story:** As an administrator, I want to update or cancel an event, so that students receive accurate event information.

**Acceptance criteria**
- Given an existing event and proper permission, when updated details are saved, then the system stores the new details.
- Given an event must be cancelled, when cancellation is confirmed, then its status becomes Cancelled and new registrations are prevented.
- Given event details or status change, when a registered student views the event, then the latest information is displayed.

---

## Issue US-09 – View Participation Reports
**Priority:** Medium  
**User story:** As a faculty coordinator, I want to view event-wise student participation reports, so that I can monitor student involvement.

**Acceptance criteria**
- Given the coordinator has report-view permission, when an event report is opened, then registered students, registration statuses, and participation totals are displayed.
- Given a date range is selected, when the filter is applied, then only matching event data is displayed.
- Given no participation data exists, when the report is opened, then a no-data message is displayed.

---

## Issue US-10 – Export Event Reports
**Priority:** Low  
**User story:** As a management user, I want to export event participation reports, so that I can review and share activity summaries.

**Acceptance criteria**
- Given the management user has export permission, when Export CSV is selected, then a CSV file containing the filtered report data is downloaded.
- Given the report has no records, when Export is selected, then the system explains that there is no data to export.
- Given the user has no export permission, when export is attempted, then access is denied.
