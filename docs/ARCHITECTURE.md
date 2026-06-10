# LMS SPFx Architecture

Architecture Style:
Component-Based Modular Architecture

Structure:

WebPart
↓
Pages
↓
Reusable Components
↓
Services
↓
SharePoint Lists & Libraries

Folder Structure:

src/
├── components
├── services
├── models
├── hooks
├── utils
├── styles
└── webparts

Service Layer:

* All SharePoint operations must use services
* UI components must not directly call SharePoint

Component Rules:

* Keep components reusable
* Keep components small
* Separate UI and business logic

Role-Based Rendering:

* Employee View
* Manager View
* HR/Admin View
* IT Admin View

Data Access:

* Use PnP JS
* Use async/await
* Handle errors properly

Styling:

* Use SCSS Modules
* Use Fluent UI styles
* Maintain consistent spacing

Performance:

* Use lazy loading if needed
* Avoid unnecessary renders
* Optimize SharePoint calls
