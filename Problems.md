# Problems Homepage

The Problems Homepage is a landing page to view problems available for a user to solve. For now, the user is given a grid presentation of all available problems ready to solve. Each card shows the problem's title, author, and a brief description of the problem being solved, along with a button that takes you to the problem's problem-solving page.

The Problems Homepage also involves a search bar at the top that will filter problem titles based on the search query provided. The results will be shown in the same grid presentation as before the search is performed.

In a near-future update, the page will be divided into In-Progress, Solved, and New problems based on a query that is yet to be finished. This will allow the user to:
* Easily continue problems that they have been solving
* View new problems ready for them to tackle

# Problem-Solving Page

The Problem-Solving Page is a structured coding environment where users can view problem statements, constraints, and examples while writing and submitting solutions using an embedded Monaco Code Editor.

Users can navigate to a specific problem's page by going to the endpoint /problems/[pTitle], where "[pTitle]" is the specific problem's title, with any spaces replaced with dashes and all letters lowercase.

## Title Box
The title box directly underneath the navigation bar displays the problem title and author inside a styled Box.

## Left Panel (Description & Examples)
The left panel on the problem page shows:
* Problem statement
* Example inputs/outputs
* Constraints

This information will be uniform across all problems stored on the backend. 

## Right Panel (Code Editor)
The right panel on the problem page includes:
* Language selection dropdown (Currently, only C is available)
* Monaco Editor for writing code
* Submit Button

The Submit Button is currently tied to a backend container that takes in the code through an API endpoint, runs our optimizer on the user's code, and returns performance metrics to evaluate how efficiently the user's code performs.