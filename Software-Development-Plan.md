## Timeline

| Iteration | features                                    |
|-----------|---------------------------------------------|
|         1 | Display list of poll questions.                                                                                |
|           | Voters can select a certain poll and vote in it and the votes is added correctly.                              |
|           | Polls have start date and is only visible after this.                                                          |
|           | Voters can see real-time amount of votes in poll.                                                              |
|           | Administrators can edit poll questions and choices.                                                            |
|         2 | A Poll has an end date. No voting allowed after the end date.                                                  |
|           | Question has methods for is_published and can_vote with unit tests.                                            |
|           | Navigation: user can return to polls list screen from any page or view results w/o voting.                     |
|           | If user enters URL of a poll not yet published then inform user that poll is not open and return to poll list. |
|           | Separate sensitive configuration data from code.                                                               |
|           | Automate running of unit tests.                                                                                |
|           | Add code coverage to measure how well unit tests cover our code.                                               |
|           | Improve formatting of poll detail and poll results page. Layout things in columns.                             |
|         3 | User must authenticate (login) in order to vote.                                                               |
|           | Unauthenticated users cannot vote, and poll detail page has a link to login page.                              |
|           | Each user has only one vote per poll question.                                                                 |
|           | A user can change his previous vote while a poll is open.                                                      |
|           | Provide instructions for installing and running application.                                                   |
|           | Provide sample data for polls, and instructions how to import it.                                              |
