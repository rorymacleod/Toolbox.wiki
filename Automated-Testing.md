Any application that is not a throwaway Proof of Concept deserves a comprehensive suite of automated tests.

# Acceptance tests

Acceptance tests take the customer's requirements, expressed as acceptance criteria, and maps them to automated tests that execute the application from end-to-end. For a web application, this might involve using tools like Cypress or Selenium to open a browser. For a web API, the tests might make HTTP calls to the endpoints. 

## Test class structure

## Test environment

## Test isolation




***

# Unit tests

## Definition

Unit tests execute a single class in isolation - all dependencies are mocked, and the tests then assert that the right dependencies are being called with the right arguments. Since each test is inherently isolated and stateless, the unit test suite can be ran in parallel.

## Coverage

The goal for the unit test suite is to cover 100% of the testable surface of the application. This might exclude data access code, integration code, or UI code, although every effort should be made to include as much code as possible.

# Integration tests

## Definition

Integration tests execute the application's business logic, end-to-end, in-process, against a real data store. Tests must run in parallel, and must begin from a known good state. These requirements mean that the database has to be reset between each test.

SQL Server LocalDb is used to allow new instances to quickly be created by the tests. To minimise the overhead of creating so many databases, a pool of databases is created and connection strings are leased out to tests running in parallel.

Integration tests act on the use cases that are the entry points to the application's business logic. As much as possible, setting up the test's state should also be done through use cases.

## Coverage




# Smoke tests