# Deliverable 1 – Project Definition and Software Requirements Specification
 
**Universidad EAFIT – Ingeniería de Sistemas – Proyecto Integrador 1**
 
**Team members:**
- Gómez Jiménez, Juan Camilo
- Posso Villegas, Juan Pablo
- Restrepo Cardona, Juan José
- Ospina Idrobo, Tomas
- Villada Orozco, Juan
 
---
 
## 1. Introduction
 
### 1.1. Product Perspective
 
InternshipNow is a web-based platform designed to manage the academic internship process by connecting students and companies in a structured and efficient way.
 
The platform operates as an independent system focused on:
- Managing student profiles and competencies
- Managing company internship offers
- Matching students with internship opportunities based on skills and academic criteria
 
**System constraints and interfaces:**
- **System interfaces:** Authentication and data export services
- **User interfaces:** Web interfaces for students and companies
- **Hardware interfaces:** Internet-enabled devices
- **Communications interfaces:** Secure web communication (HTTPS)
- **Memory:** Cloud-based storage for profiles, applications, and reports
- **Operations:** Internship cycles aligned with academic calendars
- **Site adaptation:** Configurable validation rules for internship eligibility
 
### 1.2. Product Functions
 
- User registration and authentication for students and companies
- Management of student academic and skills profiles
- Management of company profiles and internship offers
- Internship search, application, and status tracking
- Skills-based matching and candidate recommendation
- Automated notifications and alerts
- Performance tracking and analytical reports
- Administrative control and data export
 
### 1.3. User Characteristics
 
| User Type | Characteristics |
|---|---|
| **Students** | Undergraduate university students from any academic discipline who seek academic, internship, or employment opportunities that match their interests, skills, and career goals. |
| **Companies** | Human resources personnel or internship supervisors with a professional background, focused on identifying and managing potential candidates through the platform. |
 
The system is designed to be accessible to users regardless of their technical background, emphasizing simplicity, clarity, and ease of use.
 
### 1.4. Limitations
 
- Dependence on accurate information provided by users
- Compliance with data protection and privacy regulations
- Internet connectivity requirements
- Role-based access restrictions
- Security constraints related to authentication and document handling
 
---
 
## 2. Specific Requirements
 
### 2.1. Functional Requirements
 
| ID | Name | Description |
|---|---|---|
| FR-01 | User Registration with Roles | The system shall allow users to register by selecting a role as student or company. |
| FR-02 | User Authentication | The system shall authenticate users using unique credentials before granting access. |
| FR-03 | Student Profile Management | The system shall allow students to create and update academic, skills, and personal profiles. |
| FR-04 | Company Profile Management | The system shall allow companies to create and manage organizational profiles. |
| FR-05 | Student Account Verification | The system shall verify student accounts before allowing internship applications. |
| FR-06 | Internship Offer Publication | The system shall allow companies to publish, edit, and deactivate internship offers. |
| FR-07 | Advanced Internship Search | The system shall allow students to search internship offers using multiple filters. |
| FR-08 | Internship Application and Status Tracking | The system shall allow students to apply for internships and track application status. |
| FR-09 | Automated Preselection Notifications | The system shall notify students and companies when a preselection decision is made. |
| FR-10 | Legal Document Upload | The system shall allow users to upload required legal documents in PDF format. |
| FR-11 | Skills-Based Matching Calculation | The system shall calculate a compatibility score between students and internship offers. |
| FR-12 | Personalized Internship Suggestions | The system shall provide students with personalized internship recommendations. |
| FR-13 | Candidate Recommendation for Companies | The system shall recommend suitable student candidates to companies. |
| FR-14 | Incomplete Profile Alerts | The system shall notify users when required profile information is missing. |
| FR-15 | Company Metrics Visualization | The system shall provide companies with metrics related to internship offers and candidates. |
| FR-16 | Application Status Update by Companies | The system shall allow companies to update the status of student applications (Pending, Reviewed, Accepted, Rejected). |
| FR-17 | Most Demanded Skills Report | The system shall generate reports identifying the most demanded skills. |
| FR-18 | Internship Performance Tracking | The system shall allow companies to record internship performance evaluations. |
| FR-19 | System Administration | The system shall allow authorized administrators to manage system data. |
| FR-20 | Data Export for Audits | The system shall allow authorized users to export system data for audit purposes. |
 
### 2.2. Usability Requirements
 
| ID | Description |
|---|---|
| UR-01 | The system shall allow users to complete core tasks within three navigation steps. |
| UR-02 | The system shall provide differentiated interfaces for students and companies. |
| UR-03 | The system shall display clear status indicators for internship applications. |
| UR-04 | The system shall provide confirmation messages after critical actions. |
| UR-05 | The system shall be accessible through modern web browsers without additional software installation. |
 
### 2.3. Logical Database Requirements
 
| ID | Description |
|---|---|
| DR-01 | The system shall store student and company profile data. |
| DR-02 | The system shall store internship offers and associated requirements. |
| DR-03 | The system shall store internship application statuses and history. |
| DR-04 | The system shall enforce integrity constraints between users, offers, and applications. |
| DR-05 | The system shall retain internship-related data for at least one academic cycle. |
 
### 2.4. Constraints
 
- The system shall operate exclusively as a web-based platform.
- The system shall implement role-based access control.
- The system shall store personal and legal data securely.
- The system shall comply with applicable data protection regulations.
 
---
 
## 3. Video
 
- **Video:** [InternshipNow – Deliverable 1](https://eafit-my.sharepoint.com/personal/jjrestrepc_eafit_edu_co/_layouts/15/stream.aspx?id=%2Fpersonal%2Fjjrestrepc_eafit_edu_co%2FDocuments%2FIntershipNow%2Emp4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&ga=1&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2E48e1830c-5eb9-429e-bcab-7d2a55897485)
 
---
 
## 4. Project Management

For the full project backlog, weekly meeting notes, and sprint retrospectives, please refer to the [GitHub Project Board](https://github.com/JuanJo0607/InternshipNow/projects).
