The Problems Page is a structured coding environment where users can view problem statements, constraints, and examples while writing and submitting solutions using an embedded Monaco Code Editor.

Users can navigate to a specific problem's page by going to the endpoint /problems/[pid], where "[pid]" is the specific problem's ID.

# Title Box
The title box directly underneath the navigation bar displays the problem title and author inside a styled Box.

# Left Panel (Description & Examples)
The left panel on the problem page shows:
* Problem statement
* Example inputs/outputs
* Constraints

This information will be uniform across all problems stored on the backend and 

# Right Panel (Code Editor)
The right panel on the problem page includes:
* Language selection dropdown (Currently, only C is available)
* Monaco Editor for writing code
* Submit Button

As of now, the submit button simply logs the current code output. However, a future sprint will include full connection to the compiler using the Docker container being created.