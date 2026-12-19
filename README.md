# Safe-Campus
# SafeNUST — Campus Safety and Lost & Found System

SafeNUST is a web-based prototype designed to improve campus safety, incident reporting and lost-and-found management at NUST H-12. It provides a centralized platform where students can report incidents, submit lost or found items and track their reports.

## Project Information

| Detail | Description |
|---|---|
| University | National University of Sciences and Technology (NUST) |
| School | SEECS |
| Course | CS-117 – Application of ICT |
| Semester | Fall 2026 |
| Section | BESE-17 B |
| Team | 5 |
| Project Track | SafeCampus |
| Instructor | Mr. Saud Kamran |

## Project Objectives

- Simplify campus incident reporting.
- Improve the recovery of lost and found items.
- Provide a centralized reporting platform.
- Improve communication between students and security personnel.
- Enable report tracking and status updates.
- Promote responsible handling of personal information.

## Main Features

- Security incident reporting
- Lost and found item reporting
- Report tracking and status updates
- Student and security personnel views
- Search and filtering of reports
- Campus location guide
- Emergency helplines
- Simulated SOS alerts and safe walk requests

## Live Prototype

[Click here to open SafeNUST](https://sbilalbese26seecs-jpg.github.io/Safe-Campus/SafeNUST-Demo.html)

The prototype can be accessed directly through a web browser without installing additional software.

### How to Test the Prototype

1. Open the live prototype.
2. Select Report Lost Item from Quick Actions.
3. Enter the item details and campus location.
4. Submit the report.
5. Check the Recent Campus Reports section.
6. Switch to Security View.
7. Update the report status.

## Technologies and Tools

| Technology | Purpose |
|---|---|
| HTML | Webpage structure |
| CSS | Styling and responsive layout |
| JavaScript | Interactive functionality |
| Local Storage | Temporary demonstration data |
| Visual Studio Code | Prototype development |
| Google Sheets | Database and sample data |
| draw.io | Diagrams and system architecture |
| Microsoft Word | Project documentation |
| Python and Google Colab | Data analysis and visualization |
| GitHub | Version control and collaboration |

## Database Design

The SafeNUST database consists of three related entities.

| Entity | Purpose | Records |
|---|---|---:|
| Users | Stores user information | 12 |
| Reports | Stores submitted reports | 16 |
| Items | Stores lost and found item details | 12 |

### Report Distribution

| Report Type | Count |
|---|---:|
| Lost Items | 6 |
| Found Items | 5 |
| Security Incidents | 5 |
| **Total** | **16** |

A single report may contain multiple items. For example, R015 contains a backpack and a laptop but is counted as one report.

[View Google Sheets Database](https://docs.google.com/spreadsheets/d/12zA0CJil_6uZ5EVz2KD-tIGXfMsph-x-9yr1huSAMDs/edit?usp=sharing)

## Project Documentation

| Document | Description |
|---|---|
| [Report 1](CS117_Project_B_Team5_R1.pdf) | The Problem and the Features |
| [Report 2](CS117_Project_B_Team5_R2.pdf) | The Data |
| [Report 3](CS117_Project_B_Team5_R3.pdf) | The System and the Prototype |
| [Meeting Log](meeting-log.md) | Team discussions, coordination and progress |

## Project Team

| Name | CMS ID | Role |
|---|---|---|
| Muhammad Jamal Shah | 598594 | Team Lead |
| Sarmad Bilal | 622478 | Requirements Lead |
| Muhammad Amaar Rehan | 599154 | Design Lead |
| Abdullah Khan Orakzai | 585816 | Quality Assurance Lead |
| Hassan Abbas | 598378 | Data Lead |
| Salman Tahir | 606573 | Prototype Lead |

## Team Collaboration

The team used WhatsApp for coordination, task distribution and progress discussions. GitHub was used to share project files, maintain documentation and track individual contributions.

## Privacy and Data Protection

The proposed system incorporates:

- Role-based access control
- Restricted access to sensitive information
- Protection of personal details in public listings
- Collection of only necessary user information

## Prototype Limitations

SafeNUST is an academic demonstration prototype. The current version stores demonstration data locally in the browser and does not communicate with an operational campus security server.

Emergency alerts and safe walk requests are simulated. The prototype must not be used for real emergencies.

## Future Improvements

- Integration with NUST student authentication
- Centralized server and database
- Real-time notifications
- Automated lost and found matching
- Interactive campus map
- Mobile application support

---

Developed by Team 5, BESE-17 B, SEECS, NUST.
Fall 2026 | CS-117 – Application of ICT
