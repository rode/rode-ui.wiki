This document reflects the structure of the project in June 2021. This information may not be accurate if you are viewing this at a later date.

Rode UI was built using [Next JS](https://nextjs.org/docs/getting-started) so some of the project structure is dictated by the framework. Those directories that are special for Next JS will be noted.


***

### Testing Directories
`/__mocks__`  
This directory houses manual mock implementations for tests. The directory name and location is dictated by [Jest](https://jestjs.io/docs/manual-mocks).

`/test`  
This directory houses all of the unit tests for this project. The internal structure of the directory reflects the structure of the project itself. `test/testing-utils` houses additional tooling, such as components used to test hooks, mock object creation functions, and a render wrapper.

`/cypress`  
Holds everything related to integration tests. Integration tests are implemented using [Cypress](https://www.cypress.io/) and [Cucumber](https://github.com/TheBrainFamily/cypress-cucumber-preprocessor). The internal structure of this directory is heavily dictated by Cypress, so feel free to explore their documentation for more info.

`/cypress/fixtures` Mock data to return from API calls. The data in this directory at the time of writing this documentation was the data returned to the client from the NextJS backend, not the raw data that you would have received by calling directly to Rode.

`/cypress/integration` Houses the step definition and feature files that make up the core of the integration tests. Shared step definitions live inside `cypress/integration/common`, and any feature-specific steps live inside of their respective directory.

`/cypress/mock-responses` Similar to `cypress/fixtures`, mock responses are used as 
`/cypress/page-objects` Tells the step definitions how to target a specific element on the page. Structured to reflect the feature files.

`/cypress/support/commands.js` A file to create custom Cypress commands. Great for any logic that you find yourself duplicating across step definitions.


***
