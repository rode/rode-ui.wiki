This document reflects the structure of the project in June 2021. This information may not be accurate if you are viewing this at a later date.

Rode UI was built using [Next JS](https://nextjs.org/docs/getting-started) so some of the project structure is dictated by the framework. Those directories that are special for Next JS will be noted.

The project structure is heavily influenced by how the UI presents the ideas of "Resources" and "Policies" and how you might interact with those entities. You will see references to "occurrences", which are metadata about a resource. Think of a Docker image being built by a CI pipeline; this produces a Build Occurrence that you could see details of by viewing that resource.  You will see references to the "playground", where you select a resource and a policy to see how the resource fares against the policy code. 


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

### UI elements and styles

`/pages` is a Next JS special directory. Any JS file created under this directory will automatically create a route within the application. for example, creating the file `pages/hello.js` will allow you to navigate to `localhost:3000/hello`. There are some special files, such as `_app.js` and `_error.js` that allow us to customize out-of-the-box NextJS features to fit our liking.

`/pages/api` is another Next JS special directory, that acts in a similar way to its parent `/pages` directory but will create endpoints that can be reached from the client. I tried to structure these in a RESTful way that closely resembles the Rode API.

`/components` houses all of the React components that are used in the application (with the exception of the larger page components). Anything living at the root of the `/components` directory is a "dumb" component that can be used anywhere as long as you pass the correct props. 

`/components/icons` house all the [HeroIcons](https://heroicons.com/) we are using in the app. If you need to add a new icon, copy an existing icon file, copy the JSX from HeroIcons, and paste into the file. Remember to add a `title` tag for accessibility and testing purposes.
All the other subdirectories of `/components` should reflect where the actual component is used. There is a `/components/shared` directory that houses some things that are shared between different entities, such as the `SearchBar`.