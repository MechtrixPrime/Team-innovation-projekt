
# Meeting Minutes #01 – Initial Client Consultation

**Project:** PRG Citroën/Chapron Database  
**Meeting:** Initial Client Consultation – Project Requirements  
**Date:** Thursday, 15 October 2026  
**Time:** 2:30 PM – Approximately 3:00 PM (AWST)  
**Location:** TAFE Campus / Microsoft Teams  
**Client:** Guido Verschoor  
**Meeting Facilitator:** Nelson Gómez  
**Document Status:** Draft – Pending Review

---

## 1. Attendance

| Name | Role / Attendance |
|---|---|
| Guido Verschoor | Client – In person |
| Nelson Gómez | Project Team – In person |
| Kaushik City of Palaces | Project Team – In person |
| Cameron Hendriskse | Project Team – Online |
| Edwin Tosen | Project Team – Online |
| Lilli Hooper | Project Team – Unable to attend |
| Tshen Lim | Project Team – Unable to attend |

---

## 2. Meeting Purpose

The purpose of this meeting was to:

- Introduce the project team to the client.
- Understand the existing Citroën/Chapron vehicle database.
- Identify the client's main requirements and expectations.
- Review the development completed by previous students.
- Discuss potential technologies and hosting arrangements.
- Establish communication methods and next steps.

---

## 3. Discussion Summary

### 3.1 Project Background

Guido explained that he has been collecting and documenting historical Citroën vehicle information for over 40 years.

He uses this information to produce historical reference books containing vehicle illustrations, photographs, and technical specifications.

The existing information is maintained in a large Excel workbook developed over approximately 30 years.

The workbook contains:

- Thousands of vehicle records.
- Approximately 30 worksheets.
- Vehicle technical specifications.
- Historical reference information.
- Vehicle illustrations and supporting photographs.

Managing this information through Excel has become increasingly difficult because of:

- The large volume of data.
- Duplicate or missing records.
- Limited searching and sorting capabilities.
- Difficulties organising images and technical information.
- Challenges maintaining relationships between different vehicle specifications.

**Client's main objective:**

Replace the spreadsheet-based workflow with a structured relational database and a user-friendly administration interface.

### 3.2 Previous Project Development

Guido confirmed that a previous group of students had already started developing the system.

The existing work reportedly includes:

- An initial database containing approximately three tables.
- An API supporting communication with the database.
- An initial administration portal.
- Sample vehicle data.
- Project scope documentation.
- Handover notes from the previous development team.

Guido indicated that these resources should be available through the previous project's repository or documentation.

**Required follow-up:**

Contact Tony, the current lecturer, to obtain access to the previous project's resources before beginning further development.

The team should review the existing implementation and extend it where appropriate rather than immediately starting a new system.

### 3.3 Functional Requirements

The following requirements were identified during the discussion.

#### 3.3.1 Database Management

The proposed system should support:

- Adding new vehicle records.
- Editing existing vehicle information.
- Deleting vehicle records when required.
- Searching and sorting vehicle information.
- Organising data using relational database tables.
- Identifying duplicate or missing information.
- Importing and exporting vehicle data.

#### 3.3.2 Vehicle Information

The database should accommodate technical information including:

| Category | Example Information |
|---|---|
| Vehicle Models | Model names, variants, and versions |
| Body Configuration | Sedan, ambulance, number of doors |
| Engines | Engine capacity, diesel, turbo, engine options |
| Transmission | Manual and automatic gearbox options |
| Mechanical Components | Alternators, tyres, and other specifications |
| Colours | Available vehicle colours |
| Vehicle Configuration | Number of wheels and seats |
| Images | Vehicle illustrations and supporting photographs |

The exact database schema and relationships will be determined after reviewing the existing implementation and sample data.

#### 3.3.3 Administration Portal

The client requires an administration interface that allows him to manage vehicle information without directly manipulating database tables or relying on Excel.

The interface should provide straightforward access to vehicle records and their associated technical information.

#### 3.3.4 Vehicle Display Interface

A simple web interface should allow the client to:

- View individual vehicle records.
- Display vehicle illustrations.
- View supporting photographs.
- Access relevant technical specifications.
- Navigate and search vehicle information.

**Important clarification:**

Guido does not require a full commercial website, WordPress implementation, or advanced content management system.

The priority is a functional database, administration portal, and simple vehicle display interface.

### 3.4 Technology and Hosting

The team discussed using **Laravel and MySQL**.

Guido confirmed that he has no specific technology preference, provided the proposed solution meets the project requirements.

The following information was established:

- The client has access to his own Linux hosting environment.
- The client owns domain names that may be used for deployment.
- Development and testing can take place in a suitable Linux environment.
- Deployment to the client's server may be considered later.
- The existing project's technology stack should be reviewed before finalising implementation decisions.

**Technology decision:** Laravel and MySQL are acceptable options, but the final stack has not yet been formally selected.

### 3.5 User Access and Responsive Design

Guido indicated that the system would primarily be used by himself.

Cameron raised a question regarding mobile accessibility.

Guido clarified that:

- A dedicated mobile application is not required.
- The interface should work on desktop computers.
- Tablet accessibility would be beneficial.
- Responsive design is preferred to accommodate different screen sizes.

### 3.6 Existing Data and Import Requirements

Guido explained that the existing information is stored in Excel and can be exported into different formats.

Potential data formats discussed include:

- CSV
- XML
- JSON
- Text files

The client is willing to provide additional sample data according to the team's technical requirements.

Guido also mentioned that import/export functionality may require further development.

**Required follow-up:**

Review the existing database and API before determining the most appropriate data import and export formats.

### 3.7 Communication and Collaboration

Guido confirmed that **Microsoft Teams is his preferred communication channel** because he receives a large volume of emails.

Microsoft Teams will be used to:

- Ask project-related questions.
- Share documentation and screenshots.
- Request client feedback.
- Arrange follow-up meetings.
- Submit documents for review or approval.
- Communicate development progress.

### 3.8 Project Presentation and Industry Showcase

Guido informed the team about the upcoming graduation showcase in **Week 19**.

He encouraged the team to prepare a demonstration of the project's progress.

The showcase may provide opportunities to:

- Present the project's development progress.
- Demonstrate completed functionality.
- Explain the development process.
- Connect with industry representatives.

Guido emphasised that both the development process and the final product are important.

**Key client priority:**

Functionality and usability should take priority over advanced visual design.

---

## 4. Key Decisions and Agreements

| ID | Decision / Agreement |
|---|---|
| D-01 | Review and build upon the previous students' work where appropriate. |
| D-02 | Prioritise the relational database and administration portal. |
| D-03 | Include a simple interface for displaying vehicle information. |
| D-04 | Consider Laravel and MySQL as acceptable technology options. |
| D-05 | Support responsive layouts, particularly for desktop and tablet use. |
| D-06 | Use Microsoft Teams as the primary communication channel. |
| D-07 | Request additional sample data from Guido when required. |
| D-08 | Prioritise functionality and usability over advanced visual design. |

---

## 5. Action Items

The following actions were identified during the meeting or derived from the agreed next steps.

| ID | Action Item | Responsible | Status |
|---|---|---|---|
| A-01 | Contact Tony to obtain the previous project's repository, documentation, and handover notes. | Nelson / Project Team | Pending |
| A-02 | Review the existing database, API, and administration portal. | Development Team | Pending |
| A-03 | Identify existing functionality, limitations, and incomplete features. | Development Team | Pending |
| A-04 | Review the database structure and identify additional tables required. | Development Team | Pending |
| A-05 | Determine appropriate data import/export formats. | Development Team | Pending |
| A-06 | Request additional sample data when necessary. | Project Team / Guido | Pending |
| A-07 | Prepare the initial project action plan and development priorities. | Project Team | Pending |
| A-08 | Share the meeting minutes with all team members, including those absent. | Nelson | Pending |
| A-09 | Arrange the next client meeting through Microsoft Teams. | Nelson / Project Team | Pending |
| A-10 | Bring examples of historical reference books to the next meeting. | Guido | Agreed |

> **Note:** Individual development responsibilities and deadlines will be confirmed after the team reviews the previous project and establishes the action plan.

---

## 6. Outstanding Items

The following matters require further investigation or confirmation.

- [ ] Locate and access the previous project's repository.
- [ ] Obtain the previous project's handover documentation.
- [ ] Review the existing API and database structure.
- [ ] Assess the current administration portal.
- [ ] Confirm the number and purpose of additional database tables.
- [ ] Review the structure and quality of the existing Excel data.
- [ ] Investigate duplicate and missing data.
- [ ] Confirm import/export functionality and supported formats.
- [ ] Establish development priorities and project milestones.
- [ ] Confirm hosting and deployment requirements.
- [ ] Schedule the next client meeting.

---

## 7. Next Meeting

**Date:** To be confirmed  
**Platform:** In person / Microsoft Teams

### Proposed Agenda

1. Review the previous project's documentation and implementation.
2. Present initial findings from the database and API review.
3. Confirm development priorities and project scope.
4. Review sample vehicle records and Guido's reference books.
5. Discuss the project action plan.
6. Allocate development responsibilities.
7. Agree on milestones and next steps.

### Client Availability

Guido indicated that he is generally available on:

- Mondays
- Wednesdays
- Thursdays

Availability remains subject to his teaching commitments.

Thursday meetings should finish before **3:00 PM**.

---

## 8. Meeting Conclusion

The meeting provided the project team with a clearer understanding of the client's requirements and the intended direction of the Citroën/Chapron Database project.

The immediate priorities are to:

1. Obtain and review the previous students' work.
2. Assess the existing database, API, and administration portal.
3. Identify the remaining development requirements.
4. Prepare a realistic project action plan.
5. Coordinate the next client consultation.

The team thanked Guido for his time, valuable insights, and willingness to provide additional project information.

---

## 9. Document Information

| Field | Details |
|---|---|
| Document | Initial Client Consultation – Meeting Minutes |
| Project | PRG Citroën/Chapron Database |
| Prepared By | Nelson Gómez |
| Meeting Date | 15 October 2026 |
| Prepared On | 20 October 2026 |
| Version | 1.0 |
| Status | Draft – Subject to Team and Client Review |

---

*End of Meeting Minutes*
