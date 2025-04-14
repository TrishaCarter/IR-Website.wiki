## Overview

The Test Case Container is a dedicated service for validating user submissions of C code using pre-defined test cases. This container runs a Flask server that:
* Receives JSON payloads containing a user’s C code, the target function’s metadata (such as the function name and result type), and a testCase describing the expected inputs and output.
* Dynamically generates a main() function (if necessary) from the provided test case inputs, appends it to the user-submitted code, and writes the combined code to a temporary file.
* Uses gcc to compile the code and, if successful, executes the resulting binary to capture its output.
* Compares the execution output with the expected output (from the test case) and returns a JSON response indicating whether the test case passed or failed.

This container is deployed separately from our custom compiler service so that validation and compilation have distinct responsibilities and environments.

## API Construction

Endpoint: POST /run_test

### Purpose:
Validate user-submitted C code against test cases.

### Expected Payload Structure:
The request JSON should contain the following keys:
* code: A string containing the user’s C code (which may or may not include a main() function).
* functionName: The name of the function to test (e.g., "gcd", "isPrime", etc.).
* resultType: A string that specifies the C return type of the function (e.g., "int", "float", "int*").
* testCase: A test case object that must include:
* inputs: An array of objects. Each object defines an input for the function and must have:
* name: The variable name.
* type: The C data type for that variable (for example, "int" or "int[]").
* value: A string or list containing the value. (If provided as a string beginning with “[”, it is parsed as JSON.)
* output: A string representing the expected output for that test case.