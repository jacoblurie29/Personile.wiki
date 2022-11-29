## This is just a page of past and future thoughts for the project

## Sprint Length and Bridge Tasks
I want to make the length of each sprint variable. For example, the user can say "actually never-mind, I want my sprints to be in one week increments" and change that.

The logic behind this sort of hurts my head to think about. There two 'types' essentially of tasks, ones with due dates and ones without due dates. Let's say a user has a sprint with two items, both with no due dates, and they switch the sprint length from 2 weeks to 1 week. What governs which sprint those tasks should be put in?

As I see it now there are a few solutions to this:

1. Sprint length can ONLY be decided upon creation of a group and the main sprint board is permanently defaulted to 2 weeks (easiest option, also least desirable)
2. Upon changing the sprint length, one of two things can happen. If the new sprints are LONGER that is fine and the tasks will be assigned to the new 'parent sprint' that contains the previous date range of the sprint. If the new sprints are SHORTER, a screen will appear and the user must assign EACH available task to a sprint. The tasks that have due dates will be defaulted to the sprint that contains their due date UNLESS the task is due on a monday/tuesday/wednesday and has an effort greater than 5), then it will be put in the previous sprint.
The above challenge is optimal because it will allow users to have full control over their sprints and their boards. This brings along another challenge with it though. I'm going to call them "bridge" tasks. These are tasks that belong to more than one sprint. Each sprint will need a drop down menu. The menu will have two options: "Push to next sprint" and "Bridge to next sprint". These are pretty self explanatory. That will make that task a child of BOTH sprints. We can give that task a marker. If the current sprint is before the one being bridged to, then that task is copied in the next sprint. If the current sprint is the latter of the bridged sprints, then that task is displayed as "completed" and "bridged" in the previous sprint. The logic for this is still eluding me so I will deal with it after I make groups.

My other thought for this is to change the relationship between parent/child sprint/task to a many-to-many relationship. Where each task has many sprints and each sprint has many tasks. This would make the bridging process way easier but would involve a heavy rewrite of the backend.

## Collaborative Features
The necessity for the grouping features comes from my desire for this to be a collaborative app. The more I think about this, the more I want to shape it into a project management software aimed directly at students. There are tons of project management softwares out there (monday.com, asana, Azure, etc.) but none of them are primarily aimed at students, at least not one that follows the "Agile/Kanban" style of organization. I want students to be able to invite their friends and organize their projects on the boards. Which begs the necessity of the grouping feature.


## One day events
In the future, I want to be able to add "one day events" similar to a calendar style event which could signal a deadline, a presentation, etc. This can bring in a more "calendar-style" feel and approach to it so that it doesn't feel so business-y When you add an event, you can be given the immediate option to add tasks to that event which can be assigned to sprints so that you can stay on top of things.

## Recommend sprint length algorithm
Also, I want to come up with algorithm that can recommend sprint length to the users. I think that is what can really set this application apart. Imagine you write the details and due date of a project (which can also be indefinite) and the app says "Sprint length: 5 days (recommended)" and then has a custom feature where the users can enter in their own length

## Machine learning thoughts
I really want to include machine learning into this application in some way. I have ZERO idea how to, but I have read some sources/documentation on implementing it as well as some potentially real-world application examples in web apps so that will be something I can implement way in the future.

## Class sync ideas
So originally I had wanted to create an application where students could post homework and tests and other students could connect with them to help study/etc. This didn't happen but that idea makes me think of another thing to potentially add to this application. Let's call it - "Class sync" It can be a data structure that someone populates with info about a class and invites the students to. It can have an admin (could be a teacher or an ambitious student) and it can then have all of the due dates and such for the class. These can then be synced into whatever boards on their application the student wants so that they can have these events on their boards and plan around them.

## Message Boards/Comments
I am thinking of adding a section to each board that allows users to message with in a board. The message can be linked to a specific task or mention other users (have to devise a notification system for this). Also I want the tasks to be able to have comments which will be show in the side bar when the task accordion is expanded. Need to research more about messaging data structures and obviously this will have to come after the multi-user board features are added

## Summary Page
Thinking about creating a summary/backlog page (a page with all the tasks that a user can edit, add, and move them to specific sprints). Adding will happen at the top since this is a top down sorted list. Don’t know how to sort them yet. Probably need to modify backend data to create an “order” variable. Thinking potentially to make the sprint page a two-sectioned page (maybe tabbed) with the back log and sprint columns as the two ways of displaying the data. Top right corner could have a two section rounded button that says “Sprint view” and “Summary View”. This can be expanded in the future to add more views of the data (drop down in the future).

Probably a new card view will have to be created with action buttons and an expandable pain for the information. Will use React router as function for editing the task. Should look the same as the column cards except written out horizontally instead of vertically.

## Original Tasks Creation Page
There should be a new page that allows you to populate the creation of a board with preliminary tasks. This could almost be like an activity that has to be completed by the author of the board so that the board starts off with some details.
