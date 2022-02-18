> Test driven development is the way the truth and the light. No code comes to Prod except through TDD.
>
> _Jesus_

4 styles of automated tests:

- **Acceptance Tests** 
 - Have a one-to-one correspondence to acceptance criteria. 
 - Executable specifications. 
 - Written in a gherkin style.
 - Test class, steps, and driver.
 - Limited to only what is specified by the ACs.
 - System tests, targeting a deployed environment.

- **System Tests**
 - Additional tests that are not specified as ACs, but cover features that are best tested in a prod-like environment.

- **End-to-End Tests**
 - Written in a unit test style.
 - Run in-process, allowing for easy debugging.
 - Target an entry point such as a controller, and asserts on the results. Does not nail down implementation details.
 - Covers a unit-of-work from end-to-end. Does not isolate one class or mock out services within that unit-of-work.
 - Hits a real, empty, database and inserts its own test data.

-  **Unit Tests**
 - Traditional in-memory, isolated tests.
 - Useful for services or helper classes that support a unit-of-work covered in an end-to-end test, but would require that test to be repeated many times to cover all permutations.