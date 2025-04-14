## Overview

The CUDA Code Submission page allows users to submit CUDA code in the same manner as they would submit standard C code. This page is designed to provide a familiar environment for users who are accustomed to the regular C submission flow while also accommodating the unique aspects of CUDA programming, such as GPU-related headers and compiler flags.

Key Features
*  Unified Submission Interface:
Users can paste or edit CUDA code in an embedded code editor (powered by @monaco-editor/react) with syntax highlighting for CUDA.
* Test Case Integration:
Similar to the C code submission page, users can run test cases for their CUDA code. These test cases help validate the correctness of the code before final submission.
* Compiler Interaction:
Once the code and test cases are validated, the page interacts with a dedicated compiler endpoint that runs a custom CUDA compiler (for example, preprocessing CUDA-specific aspects using a CUDA-preprocess script).
* Notifications & Feedback:
The page uses the Mantine notifications system to provide immediate visual feedback (e.g., “Test Case X passed” or “Compilation successful”) after running tests and compiling code.

User Flow
	1.	Code Entry:
The user navigates to the CUDA submission page and sees an editor preloaded with default CUDA template code. They can modify or paste their CUDA code directly into the editor.
	2.	Test Case Execution:
The user has the option to run test cases using predefined inputs and expected outputs. This process is nearly identical to the C submission page; it sends the entered CUDA code and test case details to a validation endpoint.
	3.	Compilation and Metrics:
Upon passing all tests, the user submits the code, which is then sent to the compiler server. The compiler server—configured to process CUDA code—runs the CUDA-preprocess script and returns compilation metrics (e.g., GPU metrics and performance scores).
	4.	Results and Rewards:
The page displays result notifications (using Mantine notifications) and, if applicable, updates the user’s progress or in-platform currency based on the solution’s performance.

Validation Endpoint:
* The page sends a POST request to the /run_test endpoint (running in a separate validation container) where the CUDA code and test case data are compiled with NVCC (or a custom CUDA-preprocess script) for correctness.

Compilation Endpoint:
* After passing tests, the page sends another POST request to a dedicated /check endpoint (hosted on the compiler server) which executes the CUDA-preprocess script for full compilation and returns GPU metrics.

As of now, both the validation and compiler endpoints are deployed as separate Docker containers on dedicated ports, ensuring that CUDA submissions are handled with proper isolation and environment setup (e.g., ensuring access to the GPU or CUDA libraries if needed).