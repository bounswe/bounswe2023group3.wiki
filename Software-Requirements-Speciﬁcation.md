<h1> Functional Requirements </h1>
<h2> User Requirements </h2>
<details> 
<summary>1.1: Authentication </summary>
<ul>
  <li>These requirements are yet to be determined.</li>
</ul>
</details>
<details> 
<summary>1.2: Guest Actions </summary>
<ul>
  <li>Guests shall be able to view polls, comments, tags and profile page of the users.</li>
  <li>Guests shall not be able to send prediction poll request, comment, follow users and chat with users.(i.e They can't change the state of the web page)</li>
</ul>
</details>
<details> 
<summary>1.3: User Actions </summary>
<ul>
  <li>Users shall be able to vote in prediction polls.</li>
  <li>Users shall be able to send prediction poll creation requests to moderator users. They shall provide a deadline for the prediction poll voting and they shall provide the prediction poll creation request with at least one tag.</li>
  <li>Users should be able to comment on the prediction polls.</li>
  <li>Users should be able to express like or dislike for a prediction poll.</li>
  <li>Users should be able to report inappropriate prediction polls or if he/she believes there is an error with the reported event outcome.</li>
  <li>Users shall be able to vote and open polls anonymously if they want.</li>
  <li>Users should be able to follow each other.</li>
  <li>Users should be able to chat privately with each other.</li>
  <li>Users shall be able to send the outcome result request of a poll they created to the moderators. This outcome result request should consist of the outcome, and the reference of the outcome so that a moderator can check and approve/disapprove it easily.</li>
</ul>
</details>
<details> 
<summary>1.4: Moderator Actions </summary>
<ul>
  <li>Moderators shall be able to inspect the prediction poll creation requests of the users.</li>
  <li>Moderators shall approve/disapprove the prediction poll creation requests of the users.</li>
  <li>Moderators shall be able to check and approve/disapprove the outcome result request of the users.</li>
  <li>Moderators shall be able to modify the tags of the prediction poll. </li>
  <li>Moderators shall give their reasons for disapproval to the users.</li>
  <li>Moderators should be able to ban users who misbehave/get reported.</li>
</ul>
</details>
<h2> System Requirements </h2>
<details> 
<summary>2.1: Rating </summary>
<ul>
  <li>The system shall calculate the weight of the event and add/distract it to/from the rating of the user after the event's outcome is settled.</li>
</ul>
</details>
<details> 
<summary>2.2: Categorization </summary>
<ul>
  <li>Every poll and rating of the users shall be categorized using tags.</li>
</ul>
</details>
<details> 
<summary>2.3: User Roles </summary>
<ul>
  <li>There shall be users with different roles in the system. There shall be moderators and regular users.</li>
</ul>
</details>
<details> 
<summary>2.4: Collective Estimate Of The Result Of The Predictions Made </summary>
<ul>
  <li>There shall be an algorithm that calculates the contribution of the users to the collective estimate according to their rating.</li>
</ul>
</details>
<details> 
<summary>2.5: Ranking System </summary>
<ul>
  <li>Platform shall include a ranking system based on general and tag specific ratings.</li>
</ul>
</details>
<details> 
<summary>2.6: Popular Section </summary>
<ul>
  <li>Platform should have a section called "popular" which shows the most popular polls in the platform.</li>
</ul>
</details>
<details> 
<summary>2.7: Poll Types </summary>
<ul>
  <li>There shall be different poll options in the platform such as true-false polls, multiple choice etc.</li>
</ul>
</details>
<h1> Nonfunctional Requirements </h1>
<details> 
<summary>3.1: Portability </summary>
<ul>
  <li>People should be able to access webpage of the platform from commonly used browsers such as Chrome, Safari, Firefox and Internet Explorer. UI,UX and performance should not be effected much from browser to browser.</li>
  <li>Mobile App should be supported on all Android versions later than Android 13 without any UI,UX or performance issues.</li>
</ul>
</details>
<details> 
<summary>3.2: Privacy </summary>
<ul>
  <li>The platform shall comply with the rules specified by KVKK and GDPR.</li>
  <li>Users shall agree to the Privacy Policy and Terms of Service before signing up.</li>
  <li>If the Privacy Policy changes, users must be notified about it.</li>
</ul>
</details>
<details> 
<summary>3.3: Security </summary>
<ul>
  <li>The platform shall use HTTPS protocol.</li>
  <li>The platform shall have a SSL certificate.</li>
  <li>All sensitive user data, such as passwords, shall be encrypted using a salted hashing algorithm(such as SHA-256).</li>
  <li>The platform should be robust against Cross-Site Scripting and SQL Injection.</li>
  <li>Users shall be notified in the event of a password change.</li>
</ul>
</details>
<details> 
<summary>3.4: Performance and Reliability </summary>
<ul>
  <li>Load time of any page in the platform shall be maximum 6 seconds.</li>
  <li>Load time of any page in the platform shall be under 3 seconds on average.</li>
  <li>The platform shall be able to handle at least 10.000 users and 500 user actions simultaneously.</li>
  <li>The platform shall respond to any request in at most 3 seconds excluding network based delay.</li>
  <li>The platform's average time for responding requests shall be less than 2 seconds excluding network based delay.</li>
</ul>
</details>

