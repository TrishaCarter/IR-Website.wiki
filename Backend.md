For this project, we wanted to integrate our knowledge of Cloud Computing by using it as the backend of our project, focusing on Google Cloud services.

## Google Cloud
The Internal Representation Website  hosted using Google Cloud'sApp Engine to deploy the app. It can be accessed at https://irwebsite-444921.uc.r.appspot.com/login.

When pulled from GitHub:

### npm run build
### gcloud app deploy
### gcloud app browse or go to website directly
(Must have Google Cloud project permission)

## Firestore Database
This Google Firebase project includes a Firestore Database which is integrated using an event listener. The database currently stores data for users, user settings, problems, and problem solutions. The structure is as follows:

users (collection)
  - username (string): The unique identifier for the user.
  - email (string): The user's email address.
  - uid (string): Unique identifier for the user
  - currency_tracking (number initialized as 0): tracking of points, or the "fake currency" used for solution rewards.

settings (collection)
  - uid (string): The user ID this setting belongs to.
  - setting1, ..., settingN (string(s)): Custom settings.
      - ex. contrast, mode, theme

problems (collection)
  - problem_id (string): Unique problem identifier.
  - name (string): Problem title.
  - description (string): Detailed description of the problem.
  - submitter_sol (string): Submitter's proposed solution.

solutions (collection)
  - uid (string): Unique identifier for solution owner
  - sol_id (string): Unique identifier for the solution.
  - prob_id (string): Associated problem's ID.
  - solution (string): The proposed solution content.
  - cpu_metric (string): Statistics for returned metrics targeting the CPU.
  - gpu_metric (string): Statistics for returned metrics targeting the GPU.
  - rank (string): Measurement compared to other solutions.

The database also has some basic security rules to check for null values in primary keys before writing.
