For this project, we wanted to integrate our knowledge of Cloud Computing by using it as the backend of our project, focusing on Google Cloud services.

## Google Cloud
The Internal Representation Website  hosted using Google Cloud's App Engine to deploy the app. It can be accessed at https://irwebsite-444921.uc.r.appspot.com/login.


## Firestore Database
This Google Firebase project includes a Firestore Database which is integrated using an event listener. The database currently stores data for users, problems, and problem solutions. The structure is as follows:

### users (collection)
| Field             | Type   | Description                     |
--------------------|--------|----------------------------------
| username          | string | User’s public handle            |
| displayName       | string | Full name or nickname           |
| email             | string | Email address                   |
| currency          | number | Points or in-app currency       |
| badges            | array  | Earned achievements             |
| skills            | array  | Areas of interest/expertise     |
| favoriteLanguages | array  | Preferred programming languages |


### problems (collection)
| Field          | Type     | Description                        |
| -------------- | -------- | ---------------------------------- |
| `title`        | `string` | Title shown to users               |
| `slugTitle`    | `string` | URL-safe identifier                |
| `description`  | `string` | Explanation of the problem         |
| `functionName` | `string` | Name of the function to implement  |
| `defaultCode`  | `string` | Pre-filled starter code            |
| `resultType`   | `string` | Expected return type               |
| `author`       | `string` | Creator or team behind the problem |
| `args`         | `array`  | List of input parameters           |
| `constraints`  | `array`  | Input/output constraints           |
| `examples`     | `array`  | Test cases with inputs/outputs     |


### solutions (collection)
| Field        | Type      | Description                     |
| ------------ | --------- | ------------------------------- |
| `code`       | `string`  | Submitted solution code         |
| `finished`   | `boolean` | Whether all tests passed        |
| `cpu_metric` | `number`  | CPU performance score           |
| `gpu_metric` | `number`  | GPU performance score           |
| `score`      | `number`  | Points awarded for the solution |
| `uid`        | `string`  | Foreign key to a user           |
| `probid`     | `string`  | Foreign key to a problem        |

```
![database_scheme](https://github.com/user-attachments/assets/8e45779b-511b-422d-999f-7ade1a4fb360)
```
The database has added security measures included restrictions of read/write access, authentication, and role-based access.

## Compiler Docker Instance
The backend includes a Cloud Run instance hosting a Flask reverse proxy server to connect with our physical backend that runs our `perf stat` commands and optimizer that need a physical CPU to get proper metrics.