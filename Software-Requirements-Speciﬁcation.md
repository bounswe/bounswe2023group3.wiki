<h1> Functional Requirements </h1>
<h2> User Requirements </h2>
<details> 
<summary>1.1: Authentication </summary>
<ul>
  <li>Users shall be authenticated.</li>
  <li>Users should be able to view the platform without logging in. However, such users should not be able to vote, comment, chat with other users and open polls.</li>
</ul>
</details>
<details> 
<summary>1.2: User Actions </summary>
<ul>
  <li>Users shall be able to vote in prediction polls.</li>
  <li>Users shall be able to send prediction poll creation requests to moderator users. They shall provide a deadline for the prediction poll voting and they shall provide the prediction poll creation request with at least one tag.</li>
  <li>Users should be able to comment on the prediction polls.</li>
  <li>Users should be able to express like or dislike for a prediction poll.</li>
  <li>Users should be able to report inappropriate prediction polls or if he/she believes there is an error with the reported event outcome.</li>
  <li>Authenticated users shall be able to vote and open polls anonymously if they want.</li>
  <li>Users should be able to follow each other.</li>
  <li>Users should be able to chat privately with each other.</li>
  <li>Users shall be able to send the outcome result request of a poll they created to the moderators. This outcome result request should consist of the outcome, and the reference of the outcome so that a moderator can check and approve/disapprove it easily.</li>
</ul>
</details>
<details> 
<summary>1.3: Moderator User Actions </summary>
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
<summary>2.1: Prediction Power Score </summary>
<ul>
  <li>The system shall calculate the prediction power score of the event and add it to the overall score of the user after the event's outcome is settled.</li>
</ul>
</details>
<details> 
<summary>2.2: Categorization </summary>
<ul>
  <li>Every poll and prediction power score of the users shall be categorized using tags.</li>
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
  <li>There shall be an algorithm that calculates the contribution of the users to the collective estimate according to their prediction power score.</li>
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
<summary>3.1: Privacy </summary>
<ul>
  <li>The platform shall comply with the rules specified by KVKK and GDPR.</li>
  <li>Users shall agree to the Privacy Policy and Terms of Service before signing up.</li>
  <li>If the Privacy Policy changes, users must be notified about it.</li>
</ul>
</details>

