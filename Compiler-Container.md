## Overview

The Compiler Container provides an isolated environment to compile and process user-submitted CUDA or C code using our custom compiler. Unlike the Test Case Container, which validates code by compiling it with test case input arguments, the Compiler Container is solely designed to run our custom compilation workflow. This process returns performance metrics and other data without running test cases.

## API Endpoint

### POST /check

### Purpose:
Compile user-submitted code using the custom compiler (via c_preprocess.py) and return performance metrics.

### Expected Payload Structure:

The JSON payload must include the following keys:
* code: A string containing the user’s complete code (which might not include main(), since the custom compiler works on the function code directly).
* user: The authenticated user ID.
* probID: A unique problem identifier.
* cuda: A Boolean flag indicating whether the submitted code is CUDA (if true, a CUDA-specific preprocessing script is run).

Processing Flow
1. Request Reception & Parsing:
* The Flask server receives a POST request at the /check endpoint.
* It extracts the code along with metadata: user, probID, and the cuda flag.

2. File Preparation:
* The server writes the submitted code to a designated file (e.g., testing.c) in the repository folder (repo_path) where the custom compiler scripts are located.
	
3. Running the Custom Compiler:
* Depending on the cuda flag, the server runs one of two subprocess commands:
* For standard C: It calls c_preprocess.py with required parameters.
* For CUDA code: It calls cuda_preprocess.py.
* These commands are executed in the context of the repository folder, ensuring access to the proper resources (like GPU libraries for CUDA).
	
4. Capturing Compiler Output:
* The output (and errors) from the subprocess call is captured.
* The custom compiler returns performance metrics (for example, CPU and GPU metrics or other relevant measures).
	
5. Response Generation:
* The server wraps the compiler output (metrics) in a JSON response and sends it back to the caller.
* If any errors occur (e.g., compilation errors), the server returns these in a structured JSON response.