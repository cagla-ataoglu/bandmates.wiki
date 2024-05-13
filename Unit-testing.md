## Testing

The chosen frameworks and libraries for unit testing are pytest, unittest, and moto.
The these three are often used in Python-based projects to create a robust and efficient testing environment, 
especially when working with AWS services. All three bring their own good tools:

### 1. Unittest
Unittest is a testing framework built into Python. It provides a solid foundation for writing and running tests with features like:

**TestCase:** A base class for individual tests, ensuring each test runs independently and in a structured manner. <br>
**Test fixtures:** Methods like setUp() and tearDown() for setting up preconditions and cleaning up after tests.<br>
**Test runner:** Built-in functionality to execute tests and provide test results.<br>
**Assertions:** A range of assertion methods to check for various conditions during testing.<br>

### 2. Pytest
Pytest is a powerful, third-party testing framework that extends the capabilities of unittest with additional features:

**Simpler syntax:** Writing tests in pytest requires less boilerplate than unittest.   <br>
**Better test discovery:** Automatically discovers tests in any file prefixed with test_.<br>
**Enhanced reporting:** Provides more detailed and readable reports.<br>

Pytest can run unittests without modification.<br>

### 3. Moto
Moto is a library that mocks AWS services by creating mock versions of AWS services locally, making it possible to test AWS-related code without actually interacting with real AWS services.

**Cost efficiency**: Eliminates the costs associated with AWS service usage during testing.<br>
**Speed**: Tests run faster because they interact with local mock services rather than real AWS endpoints.<br>
**Safety**: Reduces the risk of accidentally modifying real data or resources on AWS.<br>
**Offline testing**: Enables testing AWS-related code without requiring an internet connection.<br>

### Combined Use in Unit Testing
Using moto to mock AWS services.<br>
Use unittest for structured test case and assertions.<br>
Use pytest for better output and easier to run all tests which improve the testing workflow.<br>
The combination is useful for checking that AWS-related code is tested thoroughly while being isolated and controlled, improving the quality and reliability of the application.<br>