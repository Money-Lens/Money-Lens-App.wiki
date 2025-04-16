# Test Documentation

Below you will find the test plan for the project which describes our testing approach and the tools used. 

[Test Plan](https://github.com/Money-Lens/Money-Lens-App/blob/main/documentation/architecture/Money-Lens_Test-Plan.pdf)

Below you will find the manual acceptance test document with a test for each feature. 

[Acceptance Test](https://github.com/Money-Lens/Money-Lens-App/blob/main/documentation/AcceptanceTests.md)

# Running Tests

## Unit and Integration:

- cd tests
- `npm install --save-dev jest supertest @jest/globals`
- `npx jest --coverage` to show coverage or `npx jest` for just test suite summary
- npm test

Run a specific test file

- cd tests/integration_tests
- npm test [filename]

Run test coverage

- npm run test:coverage

## Test Account for Sign ins

For Plaid account connection:

user: user_good

password: pass_good