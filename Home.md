# XJCO2913 Software Engineeing Project Wiki

## Table of Contents
- [Introduction](#introduction)
- [Initial Design](#initial-design)
  - [Technology Stack](#Technology-Stack)
  - [Work Distribution](#Work-Distribution)
  - [Schedule](#Schedule)
- [Sprints](#sprints)
  - [Sprint 1](#sprint-1)
  - [Sprint 2](#sprint-2)
  - [Sprint 3](#sprint-3)
  - [Sprint 4](#sprint-4)
- [Meeting Records](#meeting-records)
- [License](#license)

## Introduction
Our project is dedicated to developing a cutting-edge application that revolutionizes the way users interact with and visualize their travel experiences. This application is designed to allow users to upload and view GPS data trails of their journeys on a map, offering a unique and interactive way to revisit their travels. By requiring users to register and subscribe, we ensure a personalized and secure experience, while also providing valuable statistics and social features, like forming groups with friends to share and compare journey insights.

## Initial Design
Achieved in project first meeting.
### Technology Stack
Server: Tomcat  
Database: MYSQL, Mybatis  
Frontend: Vue  
Backend: JavaEE  
Framework: Spring, SpringMVC, SpringBoot, Maven
### Work Distribution
Project Management: Li Jinlin   
Backend: Mao Jiehong, Song Jiahao  
Frontend: Wang Xingyu, Nie Haoyu  
Database Management: Nie Haoyu, Wang Shuhan  
Testing and Quality Assurance and Documentation: Wang Shuhan, Li Jinlin
### Schedule
![image](https://github.com/Vincent123Nie/XJCO2913-SE-CW/assets/118335114/75c39d8d-64c1-4fe2-bf57-f8c43709d37e)

## Sprints

### Sprint 1
#### Objectives
Initialize an overall framework for the project, try to achieve several basic functionalities.

#### Tasks

- [ ] Task 1 Setup the database.
- [ ] Task 2 Configure the backend environment and connect to the database
- [ ] Task 3 Implement the functions of adding, deleting, modifying, and querying employees on the management end.
- [ ] Task 4 Implement enabling and disabling functions.
- [ ] Task 5 Implemented JWT token for login verification

#### Outcome
All tasks have been completed successfully. Basic DB and backend structure have been initialized.  
Below is an instance of sprint 1 implementation.  
![_}~YO~Z97S3SUZQT9$ %1JK_tmb](https://github.com/Vincent123Nie/XJCO2913-SE-CW/assets/118335114/264a254c-4244-4a79-97aa-ff17ac3bf863)  

### Sprint 2
#### Objectives
Achieve certain progress in backend, frontend and database. Achieve some key features like Baidu map API access. Implement a fundamental structure of administrator and client platforms. Complete interface document for convinence of future integration between backend and frontend.

#### Tasks
- [ ] Task 1 Recast database structure basing on requirment list. 
- [ ] Task 2 Implement backend functionality test.
- [ ] Task 3 Complete interface document.
- [ ] Task 4 Achieve the calling of Baidu map API from phone
- [ ] Task 5 Implement fundamental frontend structure.

#### Outcome
Database structure and interface document are constructed successfully. Backend testing goes well and some key techinical points are realized. Frontend has also achieved progress. Below is the DB structure after recasting.    
<img width="324" alt="216728EFB3371285062AE3BE86039BAF" src="https://github.com/Vincent123Nie/XJCO2913-SE-CW/assets/118335114/2b790f5d-5adc-48db-a997-0142d1f41342">


### Sprint 3
#### Objectives
Focus on the development and refinement of the frontend for both the user-side application and the management platform. Implement key frontend interfaces such as the homepage, lesson interface, activity interface, user personal interface, and membership recharge interface. Ensure successful backend integration with the login interface.

#### Tasks
- [ ] Task 1 Complete frontend development for the user app, including the homepage, lesson interface, activity interface, and user personal interface.
- [ ] Task 2 Implement the membership recharge interface with backend support for transaction processing.
- [ ] Task 3 Integrate the user app's login interface with backend services to ensure smooth login and authentication processes.
- [ ] Task 4 Refine the frontend of the management platform to enhance usability and interaction.
- [ ] Task 5 Enhance backend functionality and complete additional interface documentation for new features.

#### Outcome
The frontend for both the user app and management platform has been developed and refined successfully. Key interfaces on the user app are fully functional and aesthetically pleasing, providing a seamless user experience. Backend integration, particularly with the login interface, has been executed flawlessly, allowing for secure and efficient user authentication. The management platform's frontend has also seen significant improvements, making it more intuitive and easier to use for administrators. Additional backend functionalities have been documented, ensuring future development can proceed smoothly. Below is an example of the user app's homepage after the updates.

### Sprint 4
#### Objectives
Finalize and refine all previous functionalities and interfaces. Focus on thorough testing and debugging across all components of the system. Prepare for deployment by ensuring system stability, security, and performance. Improve user and administrative documentation to aid in future maintenance and updates.

#### Tasks
- [ ] Task 1 Conduct comprehensive system integration testing to ensure all components work seamlessly together.
- [ ] Task 2 Perform extensive security checks to identify and fix potential vulnerabilities.
- [ ] Task 3 Optimize system performance, focusing on load times and responsiveness.
- [ ] Task 4 Update user and administrative documentation with detailed instructions and troubleshooting tips.
- [ ] Task 5 Prepare the system for deployment, including final adjustments to server settings and environment configurations.

#### Outcome
All system components are fully integrated and functioning without issues, providing a robust platform ready for deployment. Security checks have been completed, ensuring that the system is protected against common vulnerabilities. Performance optimizations have made the system faster and more responsive, enhancing the user experience. Comprehensive documentation is now available, aiding both users and administrators in navigating and maintaining the system efficiently. The system is now fully prepared for deployment, with all server settings and environmental configurations finalized.

## Meeting Records
### Meeting Date: 2023-12-5
- **Participants**: Li Jinlin, Mao Jiehong, Nie Haoyu, Wang Xingyu, Wang Shuhan, Song Jiahao
- **Venue**: X30544
- **Key Points**:
  - **Point 1**: The team discussed the best technology stack for the project. They evaluated various programming languages, frameworks, and databases. They ultimately chose Python for the backend, JavaScript with React for the frontend, and PostgreSQL for the database, with Docker for containerization.
  - **Point 2**: The initial work distribution was decided. Each team member was assigned specific tasks based on their expertise. Nie Haoyu and Wang Xingyu focused on backend development, Li Jinlin and Mao Jiehong on frontend, and Wang Shuhan and Song Jiahao on database setup and integration.
- **Action Items**:
  - [ ] **Action 1**: The team agreed to prepare for the first project presentation, ensuring everyone understands their responsibilities.
- **Attendance**: Full attendance

### Meeting Date: 2024-2-5
- **Participants**: Li Jinlin, Mao Jiehong, Nie Haoyu, Wang Xingyu, Wang Shuhan, Song Jiahao
- **Venue**: Online via Tencent Meeting
- **Key Points**:
  - **Point 1**: The team discussed feedback from the project advisor and incorporated suggestions for improving the initial project scope and objectives.
  - **Point 2**: The team initialized the project schedule, detailing timelines for different phases, including sprint 1 objectives and tasks.
  - **Point 3**: The team defined sprint 1's tasks, focusing on backend setup, database configuration, and basic CRUD operations.
- **Action Items**:
  - [ ] **Action 1**: Setup the Github repository for version control, allowing each member to track changes and collaborate efficiently.
  - [ ] **Action 2**: Begin development for sprint 1, starting with setting up the database and connecting it to the backend.
- **Attendance**: Full attendance

### Meeting Date: 2024-2-28
- **Participants**: Li Jinlin, Mao Jiehong, Nie Haoyu, Wang Xingyu, Wang Shuhan, Song Jiahao
- **Venue**: X30544
- **Key Points**:
  - **Point 1**: The team shared their progress in sprint 1, focusing on database setup and basic backend functionalities.
  - **Point 2**: The team discussed potential issues in team assessment and planned how to evaluate each member's contribution effectively.
- **Action Items**:
  - [ ] **Action 1**: Document the project's progress in the Github Wiki to maintain a clear record of decisions and outcomes.
  - [ ] **Action 2**: Complete individual questionnaires to assess each team member's role and performance.
- **Attendance**: Full attendance except Wang Shuhan (Sick leave)

### Meeting Date: 2024-3-7
- **Participants**: Li Jinlin, Mao Jiehong, Nie Haoyu, Wang Xingyu, Wang Shuhan, Song Jiahao
- **Venue**: X30515
- **Key Points**:
  - **Point 1**: The team evaluated the progress made during sprint 1, with feedback on the completed backend setup and database structure.
  - **Point 2**: They designed the page structure for the client-side application, focusing on usability and responsiveness.
- **Action Items**:
  - [ ] **Action 1**: Update the Github Wiki to include a requirement list and details on the client-side structure.
  - [ ] **Action 2**: Research suitable templates for the administrator's frontend to ensure a smooth user experience.
- **Attendance**: Full attendance

### Meeting Date: 2024-3-15
- **Participants**: Li Jinlin, Mao Jiehong, Nie Haoyu, Wang Xingyu, Wang Shuhan, Song Jiahao
- **Venue**: X30515
- **Key Points**:
  - **Point 1**: The team evaluated sprint 1's outcome, discussing which tasks were completed successfully and which needed additional work.
  - **Point 2**: They recast the requirement list to ensure it aligns with the project's overall objectives and adjusts the timeline accordingly.
  - **Point 3**: They designed the page structure for the client-side application, focusing on a user-friendly interface.
  - **Point 4**: Sprint 2's progress and objectives were initialized, with tasks distributed among team members.
- **Action Items**:
  - [ ] **Action 1**: Assign work distribution for sprint 2 based on expertise and availability.
  - [ ] **Action 2**: Start frontend development to meet sprint 2 objectives.
- **Attendance**: Full attendance

### Meeting Date: 2024-3-24
- **Participants**: Li Jinlin, Mao Jiehong, Nie Haoyu, Wang Xingyu, Wang Shuhan, Song Jiahao
- **Venue**: X30515
- **Key Points**:
  - **Point 1**: The team discussed the progress of sprint 2, focusing on backend integration with frontend.
  - **Point 2**: They prepared for the sprint 1 presentation, ensuring all relevant information was ready for the presentation.
- **Action Items**:
  - [ ] **Action 1**: Learn how to use Uni-App for encapsulation, allowing for easier mobile app development.
- **Attendance**: Full attendance

### Meeting Date: 2024-4-5
- **Participants**: Li Jinlin, Mao Jiehong, Nie Haoyu, Wang Xingyu, Wang Shuhan, Song Jiahao
- **Venue**: X30515
- **Key Points**:
  - **Point 1**: The team evaluated and summarized the sprint 2 outcomes, highlighting areas where they succeeded and where improvements could be made.
  - **Point 2**: They discussed the upcoming sprint 2 presentation, outlining key topics and ensuring all team members were prepared.
  - **Point 3**: The team defined the sprint 3 objectives and work distribution, focusing on frontend and backend integration.
- **Action Items**:
  - [ ] **Action 1**: Update the Wiki record to reflect sprint 2's achievements and plan for sprint 3.
- **Attendance**: Full attendance

### Meeting Date: 2024-4-12
- **Participants**: Li Jinlin, Mao Jiehong, Nie Haoyu, Wang Xingyu, Wang Shuhan, Song Jiahao
- **Venue**: X30515
- **Key Points**:
  - **Point 1**: The team assessed the progress made during sprint 3 and discussed the next steps to ensure successful completion.
  - **Point 2**: They shared the challenges encountered during sprint 3, such as frontend integration issues and database connection problems.
  - **Point 3**: They prepared for the sprint 3 presentation, finalizing the content and design.
- **Action Items**:
  - [ ] **Action 1**: Complete frontend integration with the backend for user authentication to ensure a smooth login experience.
  - [ ] **Action 2**: Revise the interface design based on feedback from initial testing, focusing on user experience.
- **Attendance**: Full attendance

### Meeting Date: 2024-4-19
- **Participants**: Li Jinlin, Mao Jiehong, Nie Haoyu, Wang Xingyu, Wang Shuhan, Song Jiahao
- **Venue**: X30515
- **Key Points**:
  - **Point 1**: The team reviewed the outcomes of sprint 3 and discussed necessary adjustments for sprint 4 to address any gaps.
  - **Point 2**: They discussed user feedback collected during sprint 3, determining key areas for improvement and adjustments in functionality.
  - **Point 3**: The team planned additional functionalities to be implemented during sprint 4, focusing on user requirements and feedback.
- **Action Items**:
  - [ ] **Action 1**: Document sprint 3 outcomes and update the project roadmap to reflect the progress made and the adjustments required.
  - [ ] **Action 2**: Prioritize user feedback for sprint 4, ensuring the next sprint aligns with user needs.
  - [ ] **Action 3**: Refactor the database structure based on new requirements to accommodate planned functionalities.
- **Attendance**: Full attendance

### Meeting Date: 2024-4-25
- **Participants**: Li Jinlin, Mao Jiehong, Nie Haoyu, Wang Xingyu, Wang Shuhan, Song Jiahao
- **Venue**: X30515
- **Key Points**:
  - **Point 1**: The team reviewed the initial progress made in sprint 4, focusing on refining and debugging key functionalities based on feedback.
  - **Point 2**: They discussed the integration of additional security features, including advanced encryption for data transmission and storage.
  - **Point 3**: The team assessed the effectiveness of the new database structure, ensuring it supports the enhanced functionalities without impacting performance.
- **Action Items**:
  - [ ] **Action 1**: Implement advanced encryption methods to enhance security.
  - [ ] **Action 2**: Test and validate the new database structure for performance and scalability.
  - [ ] **Action 3**: Prepare a detailed progress report for the upcoming sprint 4 mid-review presentation.
- **Attendance**: Full attendance

### Meeting Date: 2024-5-3
- **Participants**: Li Jinlin, Mao Jiehong, Nie Haoyu, Wang Xingyu, Wang Shuhan, Song Jiahao
- **Venue**: X30515
- **Key Points**:
  - **Point 1**: The team conducted a mid-sprint review of sprint 4, evaluating the status of tasks and identifying any delays or blockers.
  - **Point 2**: Feedback from the user testing sessions was discussed, with particular attention to usability issues and feature requests.
  - **Point 3**: Plans were made for the final phase of sprint 4, including final testing, documentation updates, and preparation for the final project presentation.
- **Action Items**:
  - [ ] **Action 1**: Address usability issues identified during user testing to enhance the user experience.
  - [ ] **Action 2**: Finalize all sprint 4 tasks, focusing on rigorous testing and quality assurance.
  - [ ] **Action 3**: Update documentation to reflect all changes and enhancements made during sprint 4.
- **Attendance**: Full attendance


### **Meeting 1**

**Date:** 2023-12-05  
**Start Time:** 14:00  
**End Time:** 15:00  
**Location:** X30544  
**Present:** Li Jinlin, Mao Jiehong, Nie Haoyu, Wang Xingyu, Wang Shuhan, Song Jiahao  
**Absent with apologies:** None  
**Absent without Apologies:** None  
**Chair:** Nie Haoyu  
**Minutes:** Wang Xingyu  

1. **Review of Minutes of Last Meeting**  
   This is the first meeting.

2. **Discussion Issues**  
   (1) Evaluate the best technology stack for the project, including programming languages and frameworks.  
   (2) Decide the initial work distribution and task assignments among team members.

3. **Actions Arising**  
   | Date      | Action                                       | Who            | When                | Status       |
   |-----------|----------------------------------------------|----------------|---------------------|--------------|
   | 2023-12-05| Prepare for the first project presentation   | All Members    | Until next meeting  | To be completed |

4. **Date and Time of Next Meeting**  
   **Date:** 2024-02-05  
   **Time:** 14:00  
   **Location:** Online via Tencent Meeting

---

### **Meeting 2**

**Date:** 2024-02-05  
**Start Time:** 14:00  
**End Time:** 15:00  
**Location:** Online via Tencent Meeting  
**Present:** Li Jinlin, Mao Jiehong, Nie Haoyu, Wang Xingyu, Wang Shuhan, Song Jiahao  
**Absent with apologies:** None  
**Absent without Apologies:** None  
**Chair:** Mao Jiehong  
**Minutes:** Li Jinlin  

1. **Review of Minutes of Last Meeting**  
   Reviewed the selection of technology stack and initial task assignments.

2. **Discussion Issues**  
   (1) Incorporate feedback from project advisor to refine project scope.  
   (2) Initialize the project schedule and detail timelines for sprint 1.

3. **Actions Arising**  
   | Date      | Action                                  | Who            | When                | Status       |
   |-----------|-----------------------------------------|----------------|---------------------|--------------|
   | 2024-02-05| Setup the Github repository             | All Members    | Until next meeting  | To be completed |
   | 2024-02-05| Start development for sprint 1          | All Members    | Until next meeting  | To be completed |

4. **Date and Time of Next Meeting**  
   **Date:** 2024-02-28  
   **Time:** 14:30  
   **Location:** X30544

---

### **Meeting 3**

**Date:** 2024-02-28  
**Start Time:** 14:30  
**End Time:** 15:30  
**Location:** X30544  
**Present:** Li Jinlin, Mao Jiehong, Nie Haoyu, Wang Xingyu, Wang Shuhan, Song Jiahao  
**Absent with apologies:** Wang Shuhan (Sick leave)  
**Absent without Apologies:** None  
**Chair:** Wang Xingyu  
**Minutes:** Nie Haoyu  

1. **Review of Minutes of Last Meeting**  
   Reviewed the progress on the Github setup and initial tasks for sprint 1.

2. **Discussion Issues**  
   (1) Share progress on database setup and basic backend functionalities.  
   (2) Discuss evaluation methods for team member contributions.

3. **Actions Arising**  
   | Date      | Action                                       | Who                | When                | Status       |
   |-----------|----------------------------------------------|--------------------|---------------------|--------------|
   | 2024-02-28| Document progress in the Github Wiki         | Mao Jiehong        | Until next meeting  | To be completed |
   | 2024-02-28| Setup individual performance assessments     | Wang Xingyu        | Until next meeting  | To be completed |

4. **Date and Time of Next Meeting**  
   **Date:** 2024-03-07  
   **Time:** 14:30  
   **Location:** X30544

### **Meeting 4**

**Date:** 2024-03-07  
**Start Time:** 14:00  
**End Time:** 15:00  
**Location:** X30515  
**Present:** Li Jinlin, Mao Jiehong, Nie Haoyu, Wang Xingyu, Wang Shuhan, Song Jiahao  
**Absent with apologies:** None  
**Absent without Apologies:** None  
**Chair:** Song Jiahao  
**Minutes:** Mao Jiehong  

1. **Review of Minutes of Last Meeting**  
   Reviewed the progress on documentation and individual assessments, and the feedback from the previous sprint review.

2. **Discussion Issues**  
   (1) Evaluate the technical achievements and feedback on the backend setup and database from sprint 1.  
   (2) Design page structure for the client-side application with a focus on usability and responsiveness.

3. **Actions Arising**  
   | Date      | Action                                         | Who            | When                | Status       |
   |-----------|------------------------------------------------|----------------|---------------------|--------------|
   | 2024-03-07| Update the Github Wiki with new client-side structure details | All Members    | Until next meeting  | To be completed |
   | 2024-03-07| Research suitable templates for the administrator frontend | Li Jinlin      | Until next meeting  | To be completed |

4. **Date and Time of Next Meeting**  
   **Date:** 2024-03-15  
   **Time:** 14:00  
   **Location:** X30515

---

### **Meeting 5**

**Date:** 2024-03-15  
**Start Time:** 14:00  
**End Time:** 15:00  
**Location:** X30515  
**Present:** Li Jinlin, Mao Jiehong, Nie Haoyu, Wang Xingyu, Wang Shuhan, Song Jiahao  
**Absent with apologies:** None  
**Absent without Apologies:** None  
**Chair:** Wang Shuhan  
**Minutes:** Wang Xingyu  

1. **Review of Minutes of Last Meeting**  
   Reviewed the initial client-side design decisions and the action items regarding the Github Wiki updates and template research.

2. **Discussion Issues**  
   (1) Evaluate the overall outcome of sprint 1 and discuss necessary adjustments.  
   (2) Plan and initialize sprint 2, focusing on frontend development and revised timelines.

3. **Actions Arising**  
   | Date      | Action                                 | Who                | When                | Status       |
   |-----------|----------------------------------------|--------------------|---------------------|--------------|
   | 2024-03-15| Assign tasks for sprint 2 based on expertise | All Members        | Until next meeting  | To be completed |
   | 2024-03-15| Start frontend development for sprint 2 | Nie Haoyu, Li Jinlin| Until next meeting  | To be completed |

4. **Date and Time of Next Meeting**  
   **Date:** 2024-03-24  
   **Time:** 14:00  
   **Location:** X30515

---

### **Meeting 6**

**Date:** 2024-03-24  
**Start Time:** 14:00  
**End Time:** 15:00  
**Location:** X30515  
**Present:** Li Jinlin, Mao Jiehong, Nie Haoyu, Wang Xingyu, Wang Shuhan, Song Jiahao  
**Absent with apologies:** None  
**Absent without Apologies:** None  
**Chair:** Li Jinlin  
**Minutes:** Song Jiahao  

1. **Review of Minutes of Last Meeting**  
   Reviewed the commencement of sprint 2's tasks and the progress on frontend development.

2. **Discussion Issues**  
   (1) Discuss the integration of backend and frontend in sprint 2.  
   (2) Prepare for the presentation of sprint 1's outcomes.

3. **Actions Arising**  
   | Date      | Action                                  | Who            | When                | Status       |
   |-----------|-----------------------------------------|----------------|---------------------|--------------|
   | 2024-03-24| Learn and implement Uni-App for mobile app development | Mao Jiehong      | Until next meeting  | To be completed |

4. **Date and Time of Next Meeting**  
   **Date:** 2024-04-07  
   **Time:** 14:00  
   **Location:** X30515

### **Meeting 7**

**Date:** 2024-04-05  
**Start Time:** 14:00  
**End Time:** 15:00  
**Location:** X30515  
**Present:** Li Jinlin, Mao Jiehong, Nie Haoyu, Wang Xingyu, Wang Shuhan, Song Jiahao  
**Absent with apologies:** None  
**Absent without Apologies:** None  
**Chair:** Wang Shuhan  
**Minutes:** Nie Haoyu  

1. **Review of Minutes of Last Meeting**  
   Reviewed the action items and progress from the last meeting concerning Uni-App implementation and sprint 1 presentation preparations.

2. **Discussion Issues**  
   (1) Evaluate and summarize the outcomes of sprint 2.  
   (2) Discuss the preparation for the upcoming sprint 2 presentation.  
   (3) Define the objectives and work distribution for sprint 3 with a focus on frontend and backend integration.

3. **Actions Arising**  
   | Date      | Action                                    | Who            | When                | Status       |
   |-----------|-------------------------------------------|----------------|---------------------|--------------|
   | 2024-04-05| Update the Wiki with sprint 2 outcomes and sprint 3 plans | All Members    | Until next meeting  | To be completed |

4. **Date and Time of Next Meeting**  
   **Date:** 2024-04-12  
   **Time:** 14:00  
   **Location:** X30515

---

### **Meeting 8**

**Date:** 2024-04-12  
**Start Time:** 14:00  
**End Time:** 15:00  
**Location:** X30515  
**Present:** Li Jinlin, Mao Jiehong, Nie Haoyu, Wang Xingyu, Wang Shuhan, Song Jiahao  
**Absent with apologies:** None  
**Absent without Apologies:** None  
**Chair:** Mao Jiehong  
**Minutes:** Song Jiahao  

1. **Review of Minutes of Last Meeting**  
   Reviewed the updates to the Wiki and preparations for sprint 2 presentation.

2. **Discussion Issues**  
   (1) Assess progress during sprint 3 and plan next steps.  
   (2) Share challenges encountered with frontend integration and database connections.  
   (3) Prepare for the sprint 3 presentation, finalizing content and design.

3. **Actions Arising**  
   | Date      | Action                                         | Who                | When                | Status       |
   |-----------|------------------------------------------------|--------------------|---------------------|--------------|
   | 2024-04-12| Complete frontend integration with backend     | Li Jinlin, Mao Jiehong | Until next meeting  | To be completed |
   | 2024-04-12| Revise interface design based on testing feedback | Wang Xingyu      | Until next meeting  | To be completed |

4. **Date and Time of Next Meeting**  
   **Date:** 2024-04-19  
   **Time:** 14:00  
   **Location:** X30515

---

### **Meeting 9**

**Date:** 2024-04-19  
**Start Time:** 14:00  
**End Time:** 15:00  
**Location:** X30515  
**Present:** Li Jinlin, Mao Jiehong, Nie Haoyu, Wang Xingyu, Wang Shuhan, Song Jiahao  
**Absent with apologies:** None  
**Absent without Apologies:** None  
**Chair:** Li Jinlin  
**Minutes:** Wang Xingyu  

1. **Review of Minutes of Last Meeting**  
   Reviewed the progress on frontend integration and interface design revisions.

2. **Discussion Issues**  
   (1) Review outcomes of sprint 3 and discuss necessary adjustments for sprint 4.  
   (2) Discuss user feedback from sprint 3 to determine areas for improvement.  
   (3) Plan additional functionalities for sprint 4 based on user feedback and requirements.

3. **Actions Arising**  
   | Date      | Action                                  | Who                | When                | Status       |
   |-----------|-----------------------------------------|--------------------|---------------------|--------------|
   | 2024-04-19| Document sprint 3 outcomes and update project roadmap | All Members        | Until next meeting  | To be completed |
   | 2024-04-19| Prioritize user feedback for sprint 4 planning  | Nie Haoyu          | Until next meeting  | To be completed |
   | 2024-04-19| Refactor database structure for new functionalities | Wang Shuhan       | Until next meeting  | To be completed |

4. **Date and Time of Next Meeting**  
   **Date:** 2024-04-26  
   **Time:** 14:00  
   **Location:** X30515

### **Meeting 10**

**Date:** 2024-04-25  
**Start Time:** 14:00  
**End Time:** 15:00  
**Location:** X30515  
**Present:** Li Jinlin, Mao Jiehong, Nie Haoyu, Wang Xingyu, Wang Shuhan, Song Jiahao  
**Absent with apologies:** None  
**Absent without Apologies:** None  
**Chair:** Nie Haoyu  
**Minutes:** Mao Jiehong  

1. **Review of Minutes of Last Meeting**  
   Reviewed the actions taken on documenting sprint 3 outcomes, prioritizing user feedback, and refactoring the database structure.

2. **Discussion Issues**  
   (1) Review initial progress in sprint 4, focusing on refining and debugging key functionalities.  
   (2) Discuss the integration of advanced encryption for data transmission and storage.  
   (3) Assess the new database structure's effectiveness in supporting enhanced functionalities.

3. **Actions Arising**  
   | Date      | Action                                      | Who                | When                | Status       |
   |-----------|---------------------------------------------|--------------------|---------------------|--------------|
   | 2024-04-25| Implement advanced encryption methods       | Wang Xingyu        | Until next meeting  | To be completed |
   | 2024-04-25| Test and validate new database structure    | Song Jiahao        | Until next meeting  | To be completed |
   | 2024-04-25| Prepare progress report for mid-review      | Li Jinlin          | Until next meeting  | To be completed |

4. **Date and Time of Next Meeting**  
   **Date:** 2024-05-03  
   **Time:** 14:00  
   **Location:** X30515

---

### **Meeting 11**

**Date:** 2024-05-03  
**Start Time:** 14:00  
**End Time:** 15:00  
**Location:** X30515  
**Present:** Li Jinlin, Mao Jiehong, Nie Haoyu, Wang Xingyu, Wang Shuhan, Song Jiahao  
**Absent with apologies:** None  
**Absent without Apologies:** None  
**Chair:** Wang Shuhan  
**Minutes:** Wang Xingyu  

1. **Review of Minutes of Last Meeting**  
   Reviewed the progress on implementing encryption methods, testing the new database structure, and preparing the sprint 4 mid-review report.

2. **Discussion Issues**  
   (1) Conduct a mid-sprint review of sprint 4 to evaluate task status and identify any issues.  
   (2) Discuss feedback from user testing, focusing on usability issues and feature requests.  
   (3) Plan the final phase of sprint 4, including testing, documentation updates, and preparation for the final project presentation.

3. **Actions Arising**  
   | Date      | Action                                      | Who                | When                | Status       |
   |-----------|---------------------------------------------|--------------------|---------------------|--------------|
   | 2024-05-03| Address usability issues from user testing  | Mao Jiehong        | Until next meeting  | To be completed |
   | 2024-05-03| Finalize all tasks for sprint 4             | All Members        | Until next meeting  | To be completed |
   | 2024-05-03| Update documentation for sprint 4           | Nie Haoyu          | Until next meeting  | To be completed |

4. **Date and Time of Next Meeting**  
   **Date:** 2024-05-10  
   **Time:** 14:00  
   **Location:** X30515

## License
GPL-3.0 license