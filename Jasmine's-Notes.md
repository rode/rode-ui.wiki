Notes and thoughts that might alleviate some headaches in the future.

### Non-paginated but technically paginated calls
There are a few calls being made to Rode that are not paginated in the UI but are paginated in Rode. The API endpoints in the UI are all specifying `pageSize=1000` to pull back the relevant data. Those endpoints are....
  * `/api/occurrences` called in the [resource details screen](https://github.com/rode/rode-ui/blob/d7fbb6d7e4e2fe708b356757eb18ab7718fb0215/pages/resources/%5BresourceUri%5D.js#L64-L66)
  * `/api/policies/[id]/assignments` called in the [policy assignments screen](https://github.com/rode/rode-ui/blob/d7fbb6d7e4e2fe708b356757eb18ab7718fb0215/components/policies/PolicyAssignments.js#L31)

These are all currently using the `useFetch` hook to get their data. If you want to make these calls paginated, it is only a few steps to achieve
1. Swap out `useFetch` for `usePaginatedFetch`. The first two parameters are the same but you will need to add a third parameter to specify the page size you want to fetch. There are some [constants](https://github.com/rode/rode-ui/blob/d7fbb6d7e4e2fe708b356757eb18ab7718fb0215/utils/constants.js#L21-L22) used for searching and the policy playground if you want to use those.
2. In the API endpoint, add the call to [`buildPaginationParams`](https://github.com/rode/rode-ui/blob/d7fbb6d7e4e2fe708b356757eb18ab7718fb0215/pages/api/utils/api-utils.js#L67-L78) to pass the `pageSize` and `pageToken` to the request.
3. In the component that is receiving the paginated data, add a check for [`isLastPage`](https://github.com/rode/rode-ui/blob/d7fbb6d7e4e2fe708b356757eb18ab7718fb0215/components/resources/EvaluationHistory.js#L55-L61) to determine whether or not to show the "View More"-type button.

The endpoint `/api/policy-groups/[name]/assignments` is called in the [`usePolicyGroupAssignments` hook](https://github.com/rode/rode-ui/blob/d7fbb6d7e4e2fe708b356757eb18ab7718fb0215/hooks/usePolicyGroupAssignments.js#L30-L35) and is also paginated by Rode but not in the UI. Because this endpoint is also used when managing assignments, this call will not easily be updated to use pagination without rethinking how assigning a policy will work in the UI. I hope that people are not assigning 1000+ policies to a policy group, but who am I to say?

***

### Jasmine's CSS & UI advice
These are not fool proof, but these ideas help me stay somewhat consistent in the UI.  

**Use `rem` for your CSS unit.**  
  I think the only things using `px` are borders or box-shadows. 

**Use [constants](https://github.com/rode/rode-ui/blob/main/styles/constants.scss) whenever possible**  
  This is just a consistency thing so we don't have 5000 variations of grey in the app.

**To make a design mobile-friendly, put everything into one column.**  
  This is obviously not the _best_ design, but it will keep the app usable for those who need to use it on their phone for one reason or another. Ideally people won't be using Rode on their phones. Most of the responsive design is focused on enabling tablet and larger devices.

**Use the [`mixins`](https://github.com/rode/rode-ui/blob/main/styles/mixins.scss) to your advantage**  
  If you need to add some pizazz to a hover, add the `transition` mixin! If you need to control for screen size, there are mixins for that! If you need to cut off some super long text, there's a mixin for that!

**When using a drawer, always return something within the `<Drawer></Drawer>` tags**  
  If you render a drawer without showing any content, you will not see the drawer slide out or collapse animation; it will just show or hide. Not a super huge deal, but those fancies can make the user feel like the app is working as expected. You can return an empty `<div/>` or a `<Loading/>` indicator if you need to fill that space.

**Don't forget about styling for the dark theme & light theme**  
When you style for theme, you have to be aware of which `**.module.scss` file you are targeting. If your component is a child component using the same stylesheet as a parent component that specifies the theme, you don't need to add the `style[theme]` class to your child component. However, if you are in a stylesheet that is specific to your component, you will need to pull the theme from context and add the classname at whatever level you deem appropriate (usually the top level tag in the component).
  * Example of inheriting theme: the [`OccurrenceDetails`](https://github.com/rode/rode-ui/blob/d7fbb6d7e4e2fe708b356757eb18ab7718fb0215/components/occurrences/OccurrenceDetails.js#L49) component uses the same stylesheet as it's children components, so those child components, like [`BuildOccurrenceDetails`](https://github.com/rode/rode-ui/blob/main/components/occurrences/BuildOccurrenceDetails.js), can inherit the theme from their parent.
  * Example of needing to specify the theme: the [`DetailsHeader`](https://github.com/rode/rode-ui/blob/main/components/shared/DetailsHeader.js) is a child of the [`Resource`](https://github.com/rode/rode-ui/blob/main/pages/resources/%5BresourceUri%5D.js) and [`Policy`](https://github.com/rode/rode-ui/blob/main/pages/policies/%5Bid%5D.js) pages, but since it has it's own stylesheet it needs to pull the theme from context and pass it as a class name.

***

### Cypress Tests
* All requests being mocked are returning the data that would be returned from the UI's API, **not** the Rode API, meaning they have already been mapped to the client model (if applicable). All the mock responses live in the `cypress/fixture` files.
* If you run the Cypress tests against a real instance of Rode, most of the tests will fail because a lot of the assumptions are based on the mock data, ensuring that the correct pieces of data are showing on the screen.
