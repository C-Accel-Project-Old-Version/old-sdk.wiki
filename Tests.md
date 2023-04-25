# Software Testing

## Description
Testing can be a big help to catch any bugs and for when we are updating code or refactoring to be sure we are not breaking any other previous code by mistake.

## Simple vs Complex Node Fixtures

### Simple Node Fixtures
Are nodes with just the required arguments and nothing more keeping them very simple

### Complex Node Fixtures
Are nodes with all possible required arguments making them as big as possible



<br/> <br/>

## Best Practices

1. **Write clear and descriptive test names:** The name of the test should describe what is being tested, and it should be easy to understand.
    * Tests should be written for both what **is expected and what is not expected**
    * Tests should have clear **docstrings describing the test**, what its purpose is, and how the test works
    * Tests should have type hinting to keep the code clean and self documenting

1. **Write clean DRY code for test:** if you have the same node/object that needs to be used in multiple tests try creating a fixture for it and put it inside of the conftest.py file to keep the code DRY and reference it in multiple tests as needed. This will make the tests cleaner and easier to update.

1. **Use test fixtures:** Test fixtures are reusable objects that provide a fixed baseline for testing. They can help reduce code duplication and improve test reliability.

1. **Test edge cases:** Test not only the most common input but also test the edge cases to ensure that the function is working as expected in all possible scenarios.

1. **Keep tests independent:** Each test should be independent and not rely on the state of any other test.

1. **Use assert statements:** Use assert statements to check that the expected output of a function or method matches the actual output.

1. **Use code coverage tools:** Use code coverage tools to ensure that all code paths are tested.
    * the [CRIPT Python SDK](https://github.com/C-Accel-CRIPT/Python-SDK) uses [coverage.py](https://coverage.readthedocs.io/en/7.2.3/) code coverage tool that comes in the requirements_dev.txt file

1. **Use test runners:** Use a test runner to automate the execution of tests.

1. **Write tests first:** Follow Test Driven Development (TDD) and write tests before writing the actual implementation code.

1. **Refactor tests:** As your code evolves, make sure to refactor your tests to keep them up to date and maintainable.

1. **Test bugs:** If you just discovered a new bug that was being undetected in the past tests, then write a test for it. This both proves that the bug was fixed and can run in pipelines for future updates to be sure none of them break the code.

## Resources
* [Software testing description video](https://youtu.be/u6QfIXgjwGQ)