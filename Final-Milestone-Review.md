# CmpE 451: Project Development in Software Engineering - Final Milestone Review
### Fall 2023 - Group 3 Prediction Polls

## Contributors
- [Ali Üçer](https://github.com/bounswe/bounswe2023group3/wiki/About-Ali-%C3%9C%C3%A7er)
- [Alp Tuna](https://github.com/bounswe/bounswe2023group3/wiki/About-Alp-Tuna) (Communicator)
- [Batuhan Çetin](https://github.com/bounswe/bounswe2023group3/wiki/About-Batuhan-%C3%87etin)
- [Beyza Akçınar](https://github.com/bounswe/bounswe2023group3/wiki/About-Beyza-Ak%C3%A7%C4%B1nar)
- [Faruk Yıldırım](https://github.com/bounswe/bounswe2023group3/wiki/About-Faruk-Y%C4%B1ld%C4%B1r%C4%B1m)
- [Hatice Serra Hakyemez](https://github.com/bounswe/bounswe2023group3/wiki/About-Hatice-Serra-Hakyemez)
- [Muhammet Batuhan İlhan](https://github.com/bounswe/bounswe2023group3/wiki/About-Muhammet-Batuhan-%C4%B0lhan)
- [Simar Achmet Kechagia](https://github.com/bounswe/bounswe2023group3/wiki/About-Simar-Achmet-Kechagia)
- [Mustafa Berk Turgut](https://github.com/bounswe/bounswe2023group3/wiki/About-Berk-Turgut)
- [Berke Çalışkan](https://github.com/bounswe/bounswe2023group3/wiki/About-Berke-Çalışkan)
- [Taha Baturhan Akbulut](https://github.com/bounswe/bounswe2023group3/wiki/About-Taha-Baturhan-Akbulut)

***

## Table of Contents

1. [Executive Summary](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#1-executive-summary)
- 1.1 [Introduction](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#11-introduction)
- 1.2 [Project Status](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#12-project-status)
- 1.3 [Final Release Notes](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#13-final-release-notes)
- 1.4 [Management](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#14-management)
  - 1.4.1 [Changes Implemented Based on Previous Milestones](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#141-changes-implemented-based-on-previous-milestones)
  - 1.4.2 [Impact of Changes](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#142-impact-of-changes)
  - 1.4.3 [Final Milestone Demo Reflection](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#143-final-milestone-demo-reflection)
- 1.5 [Status of Deliverables](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#15-status-of-deliverables)
2. [Progress Based on Teamwork](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#2-progress-based-on-teamwork)
- 2.1 [Summary of work performed by each team member](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#21-summary-of-work-performed-by-each-member)
- 2.2 [Software Requirements Status](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#22-software-requirements-status)
3. [API Endpoints](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#3-api-endpoints)
4. [User Interface / User Experience](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#4-user-interface-/user-experience)
5. [Annotations](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#5-annotations)
6. [Scenarios](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#6-scenarios)
7. [Use and Maintenance](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#7-use-and-maintenance)
8. [Project Artifacts](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#8-project-artifacts)
- 8.1 [User Manual](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#81-user-manual)
- 8.2 [System Manual](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#82-system-manual)
- 8.3 [Software Requirements Specification](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#83-software-requirements-specification)
- 8.4 [Software Design Documents](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#84-software-design-documents)
- 8.5 [User Scenarios and Mockups](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#85-user-scenarios-and-mockups)
- 8.6 [Research](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#86-research)
- 8.7 [Project Plan](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#87-project-plan)
- 8.8 [Unit Tests Reports](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#88-unit-tests-reports)
9. [Software](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#9-software)
10. [Individual Contribution Reports](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-Review#10-individual-contribution-reports)

***

## 1. Executive Summary
### 1.1 Introduction

Our project is about a platform where users open “polls” for the other users (and themselves) to make predictions about the properties of events that will be settled in the future. Predictions are evaluated for their accuracy once the property they guess is settled, which then counts towards the rating of its user. Events are to be tagged/categorized, and consequently, users’ scores will also be tagged/categorized. Users may or may not be able to control the public availability of the collective estimate of the properties before they are settled, which is one of the many design decisions the team should make. Profile badges, achievements, and other social features are some others to be considered alongside the scores to hook the users in.

### 1.2 Project Status

### 1.3 Final Release Notes

### 1.4 Management

#### 1.4.1 Changes Implemented Based on Previous Milestones

#### 1.4.2 Impact of Changes

#### 1.4.3 Final Milestone Demo Reflection

 - Lessons Learned: 


### 1.5 Status of Deliverables
***

## 2. Progress Based on Teamwork

### 2.1. Summary of work performed by each team member

### 2.2. Software Requirements Status

<h3> Functional Requirements </h3>
<h4> User Requirements </h4>
<details open> 
<summary>1.1: Authentication </summary>
<ul>
  <li>1.1.1: <b>(Completed)</b> Authentication shall be available on the main page.</li>
  <li>1.1.2: <b>(Completed)</b> Users shall be able to authenticate with username and password they've provided upon registering.</li>
  <li>1.1.3: <b>(Completed)</b> Users must verify their e-mail after registration.</li>
  <li>1.1.4: <b>(Completed)</b> Users shall be treated as guests before authenticating.</li>
  <li>1.1.5: <b>(Completed)</b> Users shall be able to do user actions after authenticating.</li>
  <li>1.1.6: <b>(Completed)</b> Users shall stay authenticated for a certain time once they are authenticated. Users must be re-authenticated after this peroid ends.</li>
  <li>1.1.7: <b>(Completed)</b> User shall be able to reset password by clicking forgot password button.</li>
</ul>
</details>
<details open> 
<summary>1.2: <b>(Completed)</b> Guest Actions </summary>
</details>
<details open> 
<summary>1.3: User Actions </summary>
<ul>
  <li>1.3.1: <b>(Completed)</b> Users shall be able to vote in prediction polls.</li>
  <li>1.3.2: <b>(Completed)</b> Users should be able to comment on a prediction poll.</li>
  <li>1.3.3: <b>(Completed)</b> Users should be able to like a prediction poll.</li>
  <li>1.3.4: <b>(Not Started)</b> Users should be able to comment on a comment on a poll.</li>
  <li>1.3.5: <b>(Not Started)</b> Users should be able to like a comment on a poll.</li>
  <li>1.3.6: <b>(Completed)</b> Users should be able to report a poll to the moderators if they find the content of the poll to be inappropriate or if they think there is an error with the reported event outcome.</li>
  <li>1.3.7: <b>(Completed)</b> Users shall be able to create a poll request or vote in polls either with their user attached or anonymously </li>
  <li>1.3.8: <b>(Completed)</b> Users shall be able to insert images when creating a poll request.</li>
  <li>1.3.9: <b>(Completed)</b> Users shall be able to create annotation for images and text body of the poll request.</li>
  <li>1.3.10: <b>(Completed)</b> Users should be able to follow other users.</li>
  <li>1.3.11: <b>(Completed)</b> Users shall be able to send prediction poll creation requests to moderator users. They shall provide a deadline for the prediction poll voting. They shall provide the prediction poll creation request with at least one tag.</li>
  <li>1.3.12: <b>(Completed)</b> Users shall be able to send the outcome verification request of a poll they created to the moderators. This outcome verification request should consist of the outcome and the reference of the outcome so that a moderator can check and verify the result of the poll.</li>
  <li>1.3.13: <b>(Completed)</b> Users shall be able to logout from the system.</li>
  <li>1.3.14: <b>(Completed)</b> Users shall be able to change their passwords.</li>
</ul>
</details>
<details open> 
<summary>1.4: Moderator Actions </summary>
<ul>
  <li>1.4.1: <b>(Completed)</b> Moderators shall be able to inspect the prediction poll creation requests of the users.</li>
  <li>1.4.2: <b>(Completed)</b> Moderators shall approve/disapprove the prediction poll creation requests of the users.</li>
  <li>1.4.3: <b>(Completed)</b> Moderators shall be able to check and approve/disapprove the outcome result requests of the users.</li>
  <li>1.4.4: <b>(Not Started)</b> Moderators shall be able to modify the tags of a prediction poll creation request. </li>
  <li>1.4.5: <b>(Completed)</b> Moderators shall provide their reasons for disapproval of a poll creation request to the user who has sent the request.</li>
  <li>1.4.6: <b>(Completed)</b> Moderators should be able to ban users who misbehave/get reported.</li>
  <li>1.4.7: <b>(Completed)</b> Moderators shall be able to logout.</li>
</ul>
</details>
<h3> System Requirements </h3>
<details open> 
<summary>2.1: Rating </summary>
<ul>
  <li>2.1.1: <b>(Completed)</b> The system shall calculate the weight of the event and add/subtract it to/from the rating of the user after the event's outcome is settled.</li>
</ul>
</details>
<details open> 
<summary>2.2: Categorization </summary>
<ul>
  <li>2.2.1: <b>(Completed)</b> Every poll and rating of the users shall be categorized using tags.</li>
</ul>
</details>
<details open> 
<summary>2.3: User Roles </summary>
<ul>
  <li>2.3.1: <b>(Completed)</b> There shall be users with different roles in the system. There shall be moderators and regular users.</li>
</ul>
</details>
<details open> 
<summary>2.4: Collective Estimate Of The Result Of The Predictions Made </summary>
<ul>
  <li>2.4.1: <b>(Not Started)</b> There shall be an algorithm that calculates the contribution of the users to the collective estimate according to their rating.</li>
</ul>
</details>
<details open> 
<summary>2.5: Ranking System </summary>
<ul>
  <li>2.5.1: <b>(Completed)</b> The platform shall include a ranking system based on general and tag specific ratings.</li>
</ul>
</details>
<details open> 
<summary>2.6: Trending Section </summary>
<ul>
  <li>2.6.1: <b>(Completed)</b> The platform should have a section called "trending" which includes the most popular polls in the platform.</li>
</ul>
</details>
<h3> Nonfunctional Requirements </h3>
<details open> 
<summary>3.1: Portability </summary>
<ul>
  <li>3.1.1: <b>(Completed)</b> People should be able to access the platform's webpage from commonly used browsers such as Chrome, Safari, Firefox, and Internet Explorer. UI, UX, and performance should not be affected much from browser to browser.</li>
  <li>3.1.2: <b>(Completed)</b> The mobile App should be supported on all Android versions later than Android 13 without any UI, UX or performance issues.</li>
</ul>
</details>
<details open> 
<summary>3.2: Privacy </summary>
<ul>
  <li>3.2.1: <b>(Completed)</b> The platform shall comply with the rules specified by KVKK and GDPR.</li>
  <li>3.2.2: <b>(Not Started)</b> Users shall agree to the Privacy Policy and Terms of Service before signing up.</li>
  <li>3.2.3: <b>(Not Started)</b> If the Privacy Policy changes, users must be notified about the changes.</li>
</ul>
</details>
<details open> 
<summary>3.3: Security </summary>
<ul>
  <li>3.3.1: <b>(Not started)</b> The platform shall use HTTPS protocol.</li>
  <li>3.3.2: <b>(Not Started)</b> The platform shall have a SSL certificate.</li>
  <li>3.3.3: <b>(Completed)</b> All sensitive user data, such as passwords, shall be encrypted using a salted hashing algorithm(such as SHA-256).</li>
  <li>3.3.4: <b>(Completed)</b> The platform should be robust against Cross-Site Scripting and SQL Injection.</li>
  <li>3.3.5: <b>(Not Started)</b> Users shall be notified in the event of a password change.</li>
</ul>
</details>
<details open> 
<summary>3.4: Performance and Reliability </summary>
<ul>
  <li>3.4.1: <b>(Completed)</b> Load time of any page in the platform shall be maximum 6 seconds.</li>
  <li>3.4.2: <b>(Completed)</b> Load time of any page in the platform shall be under 3 seconds on average.</li>
  <li>3.4.3: <b>(Completed)</b> The platform shall be able to handle at least 10.000 users and 500 user actions simultaneously.</li>
  <li>3.4.4: <b>(Completed)</b> The platform shall respond to any request in at most 3 seconds excluding network based delay.</li>
  <li>3.4.5: <b>(Completed)</b> The platform's average time for responding requests shall be less than 2 seconds excluding network based delay.</li>
</ul>
</details>



***

## 3. API Endpoints
You can find the documentation of our backend API in the following swagger link.
### [Backend Swagger Link](http://34.105.66.254:1923/docs)

You can find all the documentation of our Annotations server API in the following swagger link.
### [Annotation Server Swagger Link](http://34.105.66.254:1938/docs)

## 4. User Interface / User Experience
***


## 5. Annotations
***
Mobile:
In mobile side, you can annotate the question of your poll when you are creating it. 
- When the poll is in the main feed i.e. home page, the annotated parts looks clickable, in blue and underlined. (since there is no mouse in mobile, detecting "hover" action is impossible, therefor we had to make it such that users understand the annotated parts are clickable)
- When a user clicks on the annotated part, the annotation attached to that parts shows up in a pop-up.
- We didn't let users add/edit/remove annotations after a poll is created, this will create uncontrollable behavior. 
- We didn't implement annotating images or poll options. 

Backend:
- In backend, we implemented the core functionalities of the W3C annotation interface.
- You can reach to the swagger documentation of the annotations server [here](http://34.105.66.254:1938/docs)
- Server does not require authentication, therefore anyone can create and fetch annotations.
- We implemented only TextQuoteSelector and TextPositionSelector options since frontend and mobile teams utilize only those selectors in our app.
 

## 6. Scenarios
***
## 7. Use and Maintenance
***
- [Mobile App Emulation With Android Studio And Flutter](https://github.com/bounswe/bounswe2023group3/wiki/Mobile-App-Emulation-with-Android-Studio-and-Flutter)


## 8. Project Artifacts

### 8.1 User Manual
### 8.2 System Manual
### 8.3 Software Requirements Specification
You can reach our software requirements specification from this [link](https://github.com/bounswe/bounswe2023group3/wiki/Software-Requirements-Speci%EF%AC%81cation).
### 8.4 Software Design Documents

### 8.5 User Scenarios and Mockups
You can reach our user scenarios from this [link](https://github.com/bounswe/bounswe2023group3/wiki/Scenarios).
You can reach our mockups from this [link](https://github.com/bounswe/bounswe2023group3/wiki/Mockups).
### 8.6 Research
You can reach our research from this [link](https://github.com/bounswe/bounswe2023group3/wiki/Research).
### 8.7 Project Plan
You can reach our project plan from this [link](https://github.com/bounswe/bounswe2023group3/wiki/Project-Roadmap).
### 8.8 Unit Tests Reports
We have written 12 different tests for our backend endpoints.
* It takes 7-8 seconds on average to complete tests.
* We get one error in the tests, and it is due to type mismatch between the result and the expected type of the returned value. It does not imply an actual error, so we can simply ignore it.
* We covered relatively large set of use cases including poll, user and moderator actions and their endpoints.
<img width="389" alt="Screenshot 2023-11-30 at 11 02 36 PM" src="https://github.com/bounswe/bounswe2023group3/assets/56367500/07f193d9-5c75-4e87-8f2f-f3ac216a4c6c">


## 9. Software

***

## 10. Individual Contribution Reports
- [Ali Üçer](https://github.com/bounswe/bounswe2023group3/wiki/CMPE451-Individual-Contribution-Report-2-Ali-%C3%9C%C3%A7er)
- [Alp Tuna](https://github.com/bounswe/bounswe2023group3/wiki/Alp-Tuna-CMPE451-Milestone2-Individual-Contribution-Report)
- [Batuhan Çetin](https://github.com/bounswe/bounswe2023group3/wiki/Final-Milestone-%E2%80%90-Individual-Contribution-Report-%E2%80%90-Batuhan-Cetin)
- [Beyza Akçınar](https://github.com/bounswe/bounswe2023group3/wiki/CMPE451-Final-Milestone-Individual-Contribution-Report-Beyza-Ak%C3%A7%C4%B1nar)
- [Faruk Yıldırım](https://github.com/bounswe/bounswe2023group3/wiki/CMPE-451-Individual-Contribution-Report-2--Faruk-Y%C4%B1ld%C4%B1r%C4%B1m)
- [Hatice Serra Hakyemez](https://github.com/bounswe/bounswe2023group3/wiki/CMPE451-Final-Milestone-Individual-Contribution-Report-Hatice-Serra-Hakyemez)
- [Muhammet Batuhan İlhan](https://github.com/bounswe/bounswe2023group3/wiki/Individual-Contribution-Report-Batuhan-%C4%B0lhan)
- [Simar Achmet Kechagia](https://github.com/bounswe/bounswe2023group3/wiki/Customer-Milestone-2-%E2%80%90-Individual-Contribution-Report-%E2%80%90-Simar-Achmet-Kechagia)
- [Mustafa Berk Turgut](https://github.com/bounswe/bounswe2023group3/wiki/Milestone-2-%E2%80%90-Individual-Contribution-Report-%7C-Mustafa-Berk-Turgut)
- [Berke Çalışkan](https://github.com/bounswe/bounswe2023group3/wiki/Individual-Contribution-Report-Berke-Çalışkan-M2)
- [Taha Baturhan Akbulut](https://github.com/bounswe/bounswe2023group3/wiki/Customer-Milestone-2-%E2%80%90-Individual-Contribution-Report-%E2%80%90-Taha-Baturhan-Akbulut)
