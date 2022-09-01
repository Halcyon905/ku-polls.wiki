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

## Milestones
| Iteration | Milestone |
|-----------|-----------|
|         1 | Application display list of polls and allows voting in each of them. |
|           | The polls have set start dates and amount of votes can be viewed.    |
|         2 | The polls have end dates after which voting is not allowed.          |
|           | The application has a working back button which brings user to poll list page. |
|           | Has automated unit tests which cover most of the program. |
|         3 | Application has authentication system. Users must login before voting. |
|           | User can change his/her only vote while within polling period. |

## Software Process

* Iterative and Incremental Development with 1 week iterations
* Iteration plan with goal, milestones, and tasks updated before start of each iteration
* Project board and Issue Tracker are kept up-to-date and show actual status
* Github Flow to manage development using branches
* Unit testing and code review of all code
* Retrospective at the end of each week. A summary of findings is added to each Iteration Plan.

## Technology and Tools

Python - programming language for server-side web application. <br>
Django web framework used for the application. <br>
Python extensions as needed, such as python-decouple to externalize configuration. <br>
Github as source code repository, issue tracking, and automatic testing. <br>
Github Wiki for project documents. <br>
Github Project for backlog, tasks, and work management. <br>
Pydev IDE (Eclipse) for coding. <br>

## Open Issues

In my opinion, even if it is an individual project, we should still make a pull-request when merging into the main branch in order to keep track of work history.