## Goal
A working web application able to display polls which users can vote. The polls have a start date (publish date) and are not visible before this set date. The amount of votes is correctly counted and is saved even after closing application.

## Features
1. Display a list of current polls.
2. Visitors can select polls which display that poll's choices. The visitor can then choose 1 and click a button to submit his/her vote.
3. Polls have a set start date before which the poll is not visible.
4. After voting, the total votes for each choice is displayed.
5. The voter's response is saved to a database.
6. Polls are created through the admin interface.

## Tasks
1. Create task board on Github for this iteration.
2. Create the base application with ```Question``` and ```Choice``` classes. (Tutorial part 2)
3. Design the UI <br>
    3.1 Create the home page which contains all the poll questions and links to vote. <br>
    3.2 Question detail page which displays the question and its choices. <br>
    3.3 Results page containing the vote count for a specific question with links. <br>
4. Implement home page and question detail page. (Tutorial part 3)
5. Implement a web form for question detail page, and back-end to handle the form submission and record a vote (Tutorial part 4)
6. Write Unit Tests (Tutorial part 5) <br>
    6.1 test that question is not displayed before ```pub_date``` <br>
    6.2 test that question is displayed after ```pub_date``` <br>
    6.3 test that votes are counted correctly <br>
    6.4 test that index page is shown correctly even with no questions <br>
7. Add styling using CSS (Tutorial part 6)
8. Add at least 2 questions to the application *no stupid trivial questions

## Evaluation
1. Application runs, displays list of current poll questions.
2. User can select a poll question, see a list of choices, select a choice, and submit his choice. His selection is added to the "vote" count for the selected choice.
3. After user submits his choice, application shows vote totals for each answer to a question.
4. Application passes all unit tests.
5. All navigation links work correctly.
6. Application has some CSS styling and text is easy to read.
7. Application has at least 2 interesting questions.
8. All code first committed to Github on iteration1 branch and then merged into master.

## Retrospective
### What went right?
By following the tutorial, this iteration went by pretty smoothly.
### What went wrong?
There were no major setbacks but there were some problems when implementing the CSS because I did my directories incorrectly.
### What I learned?
I understand what each individual command does, but the tutorial doesn't explain in depth about what is happening in the backend. So, in terms of learning about web application, I really didn't learn much.