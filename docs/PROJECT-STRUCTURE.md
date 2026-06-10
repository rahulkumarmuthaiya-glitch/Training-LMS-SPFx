# LMS SPFx Project Structure

Project Architecture:
Enterprise modular SPFx architecture.

Folder Structure:

src/
├── webparts/
│
├── components/
│   ├── layout/
│   ├── dashboard/
│   ├── course/
│   ├── assignment/
│   ├── reports/
│   ├── common/
│   └── widgets/
│
├── services/
│   ├── sharepoint/
│   ├── authentication/
│   └── notifications/
│
├── models/
│
├── hooks/
│
├── utils/
│
├── styles/
│
├── constants/
│
└── assets/

Architecture Rules:

1. Components

* Keep reusable
* Small TSX files
* One responsibility per component

2. Services

* All SharePoint logic inside services
* No SharePoint calls inside components

3. Models

* Separate interfaces for each list
* Strong TypeScript typing

4. Styling

* Use SCSS Modules
* Shared variables
* Responsive design

5. Naming Convention

* PascalCase for components
* camelCase for variables
* LMS prefix for services and models

Example Components:

* LMSHeader
* LMSSidebar
* LMSDashboardCard
* LMSCourseCard
* LMSAssignmentTable

Example Services:

* LMSCourseService
* LMSAssignmentService
* LMSNotificationService

Example Models:

* ILMSCourse
* ILMSAssignment
* ILMSNotification

Dashboard Architecture:

* Employee Dashboard
* Manager Dashboard
* HR Dashboard
* Admin Dashboard

Reusable Widgets:

* KPI Cards
* Progress Charts
* Status Badges
* Dashboard Tables
* Notification Panel

Development Priority:

1. Layout
2. Dashboard
3. Course Management
4. Assignment Management
5. Reports
6. Notifications

Important:
Focus on reusable enterprise architecture.
Avoid duplicate components.
