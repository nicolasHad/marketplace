---
name: algolysis-unit-testing
description: Unit testing is a software testing method by which individual units of our code are tested to determine whether they are fit for use. This skill provides a set of best practices for unit testing in Algolysis.
---

When writing unit tests:
- Try not to introduce dependencies on other infrastructure when writin unit tests.
- The names of the tests should consist of three parts (i) Name of the method being tested, (ii) the scenario being tested, and (iii) the expected behavior. For example, `Add_SingleNumber_ReturnsSameNumber` is a good name for a test that checks that the `Add` method returns the same number when adding a single number.
- Use the AAA (Arrange, Act, Assert) pattern when writing unit tests. This pattern helps to structure the test code and makes it easier to read and understand.
- Write minimally passing tests. This means that the test should only test the specific behavior being tested and not include any additional logic or assertions.
- Avoid magic strings and numbers in your tests. Instead, use constants or variables to make the tests more readable and maintainable.
- Avoid coding logic in your tests (manual string concatenation, logical conditions such as if, while, for, etc.).
- Avoid multiple act tasks.

After writing unit tests:
- Provide the user with the exact commands to run the tests.
- Provide a comprehensive of all tests implemented, including the name of the test, the scenario being tested, and the expected behavior and the result of the test (pass/fail). Put these information in a file called 'Unit tests report' in the same directory as the test file. This will help the user to understand what tests have been implemented and what their results are.


