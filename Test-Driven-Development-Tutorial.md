# Test Driven Development

Combines test-first development

- Write a test before writing production code
    - Will not write a new function until there is a first test that fails
- Fulfil the test and refactor

Goals

- Specification and not validation
- Think about requirements before writing code
- Helps writing clean code that works
- Continuous delivery (code is robust)
- Tests themselves are tested (must fail first)
- Code is easy to test

Steps

1. Select what will implement
2. Write test that validates behaviour
3. Run tests to see if it actually fails
4. Add code to make new test pass
    1. Do enough work for the test suit to pass
5. Refactor code

Observations

- Do in very small steps
- Requires discipline
- Pair programming helps to keep in track
- Can write either single acceptance test or unit test
- Source code is throughly tested at confirmatory level
- Test with purpose
- Achieve 100% coverage test
- If not worth testing, why waste time building?

Documentation

- Well-written test units provide enough specification of functional code
    - Becomes part of technical documentation
- Acceptance test: define what stakeholders expect (critical requirements)
- Regression test: detailed executable specifications
- Not sufficient documentation, but important part of it

IBM Practices

- You are not allowed to write any production code unless it is to make a failing unit test pass.
- You are not allowed to write any more of a unit test than is sufficient to fail; and compilation failures are failures.
- You are not allowed to write any more production code than is sufficient to pass the one failing unit test.
- Run all tests that are developed as part of your development pipeline. A failing test must stop the pipeline.

Dockerfiles

- Can't really test Dockerfiles.
- Correctness is intrinsically tested within other specific requirements
- E.g. If we are test that you can call an endpoint for the server running in the docker container, then when we test that endpoint it will indirectly verify that the dockerfile was implemented correctly.