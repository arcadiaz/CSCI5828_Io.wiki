## Project Set-Up (Homework 4)
We met in person to develop user stories and implementation tasks. Bu Sun typed these tasks into Trello as they were discussed. Arcadia did research on Twitch IRC clients and Bu Sun set up a EC2 instance and deployed a basic template project.

## Iteration 1 (Homework 5)

(Estimated) Velocity for Iteration 1: 2 (days)

### Our Thought Process
This is a 3 credit hour course, so we each spend approximately 6-8 hours outside of class per week. There are two of us, so we have 2 days of ideal work per week, and 4 days for a 2 week iteration. If we assume we have a .5 conversion from ideal to actual days, we have 2 business days, or 16 hours between both of us.


![](https://docs.google.com/spreadsheets/d/e/2PACX-1vS17GU9K06428Gijz3YvFnFnD4fiM5oX7XFYI2_Zxkt7m79ZN2dPIuYYEo8896yQJ9CYcGwWHj7lN5K/pubchart?oid=969310715&format=image)

Actual velocity: 4 story points.

(Arcadia accidentally pushed some changes using another Github account)

Arcadia:
* created mockups (shown on the project page)
* worked on establishing the connection with the Twitch IRC (sending and displaying messages)
* added a basic frontend chat UI that works with the IRC
* developed a basic login page where users could enter their nickname, password, and desired channel

Bu Sun 
* refined the chatbox CSS 
* deployed to the EC2 instance.
* worked on documentation

Please see the homepage of the wiki for instructions on how to access our prototype.

## Iteration 2 (Homework 5)
We took in 5 story points (7 hrs of estimated implementation tasks) and completed 6.5 hrs worth of implementation tasks.
![](https://docs.google.com/spreadsheets/d/e/2PACX-1vS17GU9K06428Gijz3YvFnFnD4fiM5oX7XFYI2_Zxkt7m79ZN2dPIuYYEo8896yQJ9CYcGwWHj7lN5K/pubchart?oid=2024658506&format=image)
![](https://docs.google.com/spreadsheets/d/e/2PACX-1vS17GU9K06428Gijz3YvFnFnD4fiM5oX7XFYI2_Zxkt7m79ZN2dPIuYYEo8896yQJ9CYcGwWHj7lN5K/pubchart?oid=281188134&format=image)


Arcadia:
* improved UI with bootstrap
* added validation and error messages for failed logins
* set up remote mySQL database on AWS RDS
* refactored index.js to separate database functionality into an external file db_tools.js
* added mocha/chai dependency for testing

Bu Sun
* reformatted CSS for login error messages
* created database table to store messages
* created local mySQL database and functions to insert messages and retrieve recent messages
* wrote some unit tests for testing database functions

Actual velocity: 4 story points

## Iteration 3
![](https://docs.google.com/spreadsheets/d/e/2PACX-1vS17GU9K06428Gijz3YvFnFnD4fiM5oX7XFYI2_Zxkt7m79ZN2dPIuYYEo8896yQJ9CYcGwWHj7lN5K/pubchart?oid=979467382&format=image)
![](https://docs.google.com/spreadsheets/d/e/2PACX-1vS17GU9K06428Gijz3YvFnFnD4fiM5oX7XFYI2_Zxkt7m79ZN2dPIuYYEo8896yQJ9CYcGwWHj7lN5K/pubchart?oid=2024658506&format=image)
We took in 8 points and were able to complete them. There are some uncompleted stories left in trello.

Arcadia
* modifying CSS
* add database functionality to Python
* natural language processing to get statistics in Python

Bu Sun
* modifying CSS
* setting up Flask
* creating jquery get request to python
* deployment on AWS

[Link to Spreadsheet for Story Point Tracking](https://docs.google.com/spreadsheets/d/1GUbwNDZugFDieAeu9uQVZKs0s0tv3uuCIPcVop3HMfA/edit?usp=sharing)
