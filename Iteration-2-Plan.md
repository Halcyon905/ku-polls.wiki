## Goal
The KU polls has more functionality and quality of life features such as the home button. Sensitive data should also be externalized and the code should be tested through automatic unit tests.

## Features
1. A Poll has an end date. No voting allowed after the end date.
2. Question has methods for is_published and can_vote with unit tests.
3. Navigation: user can return to polls list screen from any page or view results w/o voting.
4. If user enters URL of a poll not yet published then inform user that poll is not open and return to poll list.
5. Separate sensitive configuration data from code.
6. Automate running of unit tests.
7. Add code coverage to measure how well unit tests cover our code.
8. Improve formatting of poll detail and poll results page. Layout things in columns.

## Tasks
1. Externalize some configurations in ```settings.py```.
2. Update Question model. <br>
  2.1 add ```end_date``` property <br>
  2.2 add ```can_vote``` method <br>
  2.3 add ```is_published``` method <br>
3. Add unit tests to test new features.
4. Implement new features <br>
  4.1 error messages when accessing unpublished questions and questions not in voting period. <br>
  4.2 back to polls list button <br>
  4.3 redirecting detail and results pages by checking ```can_vote``` and ```is_published``` <br>
  4.4 http://localhost:port/ redirects to polls/
5. Change layout of the current template so it looks more beautiful.

## Evaluation
1. Users can only vote in between publish date and end date.
2. Home button correctly returns user to the polls list page.
3. Sensitive settings are externalized.
4. User interface is easier to use and its layout is nice.

## Retrospective

### What went right? <br>
The program has more or less the correct features and is merged successfully into main branch. <br>

### What went wrong? <br>
While writing the code, I had to take some time in reading the documents about django syntax and functionalities. This made the coding process
take longer than expected. I also had to merge the branch multiple times because I kept forgetting implementing some features.

### What I learned? <br>
Don't rush to merge the branch. Check everything carefully before merging.