## Goal
The application only allows authenticated users to vote once per question and un-authenticated users to only view the list of polls. Users can change his/her vote during the voting period.

## Features
1. A visitor can login and logout.
2. Only an authenticated (logged in) user can submit a vote.
3. Anyone can view the list of polls and poll results (same as before)
4. A user can change his vote on a poll during the voting period, and his new vote replaces his old vote.
5. If a user selects a poll he already voted for, the list of choices shows which choice he/she previously selected. For example, a radio button is pre-selected for his previous vote.
6. Add a link to “Login” or “Logout” to the polls index page.

## Tasks
1. Add user authentication. <br>
  1.1 Add link to login and logout in index page. <br>
2. Create new model called Vote. <br>
  2.1 The Vote model has 2 ForeignKeys pointing to Choice and User.
3. Adjust Choice model. <br>
  3.1 Choice model counts votes through Vote database. <br>
  3.2 vote view adds Vote instead of adding directly in the choice's attributes. <br>
4. Add login and logout. <br>
  4.1 Only allow logged in users to vote. <br>
  4.2 Anyone can see the polls list. <br>
  4.3 Limit users to vote only once per question. <br>
  4.4 Users can change their vote while in voting period. <br>
5. Write unittests for new features.

## Evaluation
The application has login and logout capabilities. Anyone can see the questions and only logged in users can vote. Users can see their previous vote and change it within the voting period.

## Retrospective
### What went right?
tba
### What went wrong?
tba
### What I learned?
tba