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

## Compiler Docker Instance
The backend includes a Docker instance hosting a Flask server. This flask server is to serve as an API endpoint for the frontend to connect to the compiler in the cloud.

The Docker instance runs the python script app.py, which opens a flask server running the following POST request opening:

`@app.route('/run', methods=['POST'])
def run_script():
    try:
        output = subprocess.check_output(["python", "script.py"], universal_newlines=True)
        return jsonify({"output": output})
    except subprocess.CalledProcessError as e:
        return jsonify({"error": str(e)}), 500`

This runs on port 1738 for the frontend to send requests to the compiler. As of now, the "script.py" file that is running simply involves a console log; however, this will soon be replaced with compiler code to begin the full process from the frontend to the optimizer.