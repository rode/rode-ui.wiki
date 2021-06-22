This document reflects the structure of the project in June 2021. This information may not be accurate if you are viewing this at a later date.

Rode UI was built using [Next JS](https://nextjs.org/docs/getting-started) so some of the project structure is dictated by the framework. Those directories that are special for Next JS will be noted.

The project structure is heavily influenced by how the UI presents the ideas of "Resources" and "Policies" and how you might interact with those entities. You will see references to "occurrences", which are metadata about a resource. Think of a Docker image being built by a CI pipeline; this produces a Build Occurrence that you could see details of by viewing that resource.  You will see references to the "playground", where you select a resource and a policy to see how the resource fares against the policy code. 


***

### Testing Directories
* `/__mocks__`  
This directory houses manual mock implementations for tests. The directory name and location is dictated by [Jest](https://jestjs.io/docs/manual-mocks).

* `/test`  
This directory houses all of the unit tests for this project. The internal structure of the directory reflects the structure of the project itself. 
  * `test/testing-utils` houses additional tooling, such as components used to test hooks, mock object creation functions, and a render wrapper.

* `/cypress`  
Holds everything related to integration tests. Integration tests are implemented using [Cypress](https://www.cypress.io/) and [Cucumber](https://github.com/TheBrainFamily/cypress-cucumber-preprocessor). The internal structure of this directory is heavily dictated by Cypress, so feel free to explore their documentation for more info.
  * `/cypress/fixtures` Mock data to return from API calls. The data in this directory at the time of writing this documentation was the data returned to the client from the NextJS backend, not the raw data that you would have received by calling directly to Rode.
  * `/cypress/integration` houses the step definition and feature files that make up the core of the integration tests. Shared step definitions live inside `cypress/integration/common`, and any feature-specific steps live inside of their respective directory.
  * `/cypress/mock-responses` similar to `cypress/fixtures`, mock responses are used to isolate the tests and enable them to run without standing up the Rode backend.
  * `/cypress/page-objects` Tells the step definitions how to target a specific element on the page. Structured to reflect the feature files.
  * `/cypress/support/commands.js` A file to create custom Cypress commands. Great for any logic that you find yourself duplicating across step definitions.


***

### UI elements and styles

* `/pages` is a Next JS special directory. Any JS file created under this directory will automatically create a route within the application. For example: creating the file `pages/hello.js` will allow you to navigate to `localhost:3000/hello`. 
  * There are some special files, such as `_app.js` and `_error.js` that allow us to customize out-of-the-box NextJS features to fit our liking. Read the [Advanced Features guide](https://nextjs.org/docs/advanced-features/custom-app) to learn more about those files.
  * `/pages/api` is another Next JS special directory, that acts in a similar way to its parent, `/pages`, but will create endpoints that can be reached from the client. These are structured in a RESTful way that closely resembles the Rode API.
  * `/pages/api/utils` holds API specific utility functions, like model mapping functions and fetch helpers.

* `/components` houses all of the React components that are used in the application, with the exception of the larger page components. 
  * Anything living at the root of the `/components` directory is a "dumb" component that can be used anywhere as long as you pass the correct props. 
  * `/components/icons` houses all the [Icons](https://heroicons.com/) we are using in the app.
  * All the other subdirectories of `/components` should reflect where the actual component is used. There is a `/components/shared` directory that houses some things that are shared between different entities, such as the `SearchBar`.

* `/prism` holds the code that performs syntax highlighting.
* `/styles` holds all the styling for the application.
  * `/styles/constants.scss` holds all the named colors in the application. Any variable starting with `$LT_` is a light-theme based color, and should have a `$DT_` (dark theme) counterpart. There are varying levels of background and text colors that should enable you to pick colors that go well together without having to put too much thought into it, but feel free to expand into the other colors if you feel the need.
  * `/styles/dropdown.scss` holds styles specific to the `<Dropdown/>` component. You can read more about styling the dropdown [here](https://react-select.com/styles).
  * `/styles/globals.scss` holds styles that are applied to everything within the app. Beware that anything you put in here, especially styles targeting specific classes, can clash with the names in individual modules, so only add to this when you truly want a style to be globally applied.
  * `/styles/mixins.scss` provides some helper functions to enable mobile styling as well as some basic transitions that you can apply to elements that need some pizazz. 
  * `/styles/prism.scss` holds the styling to enable code syntax highlighting. See the Prism section below for more details.
  * `/styles/modules` holds the targeted styles for the application. The styles are structured in a similar way to the components themselves, but if you are ever lost about where to find a style, you can follow the import in the React component. You are free to import multiple CSS modules into one React component, just be conscious of conflicting class names between the imported modules.

#### Adding New Icons
If you want to add a new icon to the project, follow these steps.
1. Copy & paste an existing icon file into the icon directory.
1. Copy the JSX from [HeroIcons](https://heroicons.com/), and paste into the file. If you are getting an icon from another source, you may need to massage the SVG data to fit the React syntax.
1. Add a `title` tag for accessibility and testing purposes. 
1. Find the file `utils/icon-utils.js` and import your icon. 
1. Create a name constant and add the icon to the `ICON_COMPONENTS` map and `ICON_NAMES` object. 
1. Add a test to `/tests/components/Icon.spec.js`.
You will now be able to use your new Icon by using the `<Icon/>` component or by using the `<Button buttonType="icon"/>`. This [commit](https://github.com/rode/rode-ui/pull/106/commits/7068e8a1d239824bd036bcfe523040828b3c4db4?file-filters%5B%5D=.js) shows an example of adding a new icon, as well as consuming the icon as a standalone element and as a button.

#### Prism
To perform syntax highlighting in the app, we use [Prism](https://prismjs.com/index.html). The file `/prism/prism.js` is a copy of the [code provided by Prism](https://prismjs.com/download.html#themes=prism-okaidia&languages=markup+css+clike+javascript+json+rego) with JSON and Rego selected. If the app needs additional language support or functionality, you will need to download a new copy and replace the contents of the file. The styles used by Prism live in `/styles/prism.scss`. The classes can be moved around to fit whatever styling is desired. If you update Prism to include additional functionality, you may need to copy their provided stylesheet in order to get any new class names that may apply.

***
### State Management
State management in this application is inspired heavily by [Redux](https://redux.js.org/). State is available in any component by calling the appropriate hook (`useResources` or `usePolicies`). You can manipulate state by dispatching actions.
* `/reducers` hold the logic for how state should change in response to the specified action.
* `/providers` hold the logic for creating the hook and provider that allows you to use state from anywhere. You can learn more about context and providers in the [React documentation](https://reactjs.org/docs/context.html).

***
### Everything Else
* `/docs` holds all the resources used in the `README`.
* `/hooks` stores all [custom hooks](https://reactjs.org/docs/hooks-custom.html).
* `/schemas` stores all the form schemas used in form validation. This project uses [Yup](https://github.com/jquense/yup) for validation.
* `/utils` holds additional logic and utility functions used in the app.
  * `/utils/resource-utils.js` holds all the logic used to determine a resource's type, version, name, as well as other pieces of information that we want to display to the user. 