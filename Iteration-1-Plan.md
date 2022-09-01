## Goal
A working web application able to display polls which users can vote. The polls have a start date (publish date) and are not visible before this set date. The amount of votes is correctly counted and is saved even after closing application.

## Features
1. Display a list of current polls
2. Visitors can select polls which display that poll's choices and can vote for 1 of them.
3. Polls have a set start date before which the poll is not visible
4. After voting, the total votes for each choice is displayed.
5. The user's response is saved to a database.
6. Administrators can edit the poll question and choices.

## Tasks
1. Create task board on Github for this iteration.
2. Create the base application with ```Question``` and ```Choices``` classes. (Tutorial part 2)
3. Design the UI
    3.1 Create the home page which contains all the poll questions and links to vote.
    3.2 Question detail page which displays the question and its choices.
    3.3 Results page containing the vote count for a specific question.
4. Implement home page and question detail page. (Tutorial part 3)
5. Implement a web form for question detail page, and back-end to handle the form submission and record a vote (Tutorial part 4)
6. Write Unit Tests (Tutorial part 5)
    6.1 test that question is not displayed before ```pub_date```
    6.2 test that question is displayed after ```pub_date```
    6.3 test that votes are counted correctly
    6.4 test that index page is shown correctly
7. Add styling using CSS (Tutorial part 6)
8. Add at least 2 questions to the application *no stupid trivial questions