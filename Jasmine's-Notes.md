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

### Cypress Tests
* All requests being mocked are returning the data that would be returned from the UI's API, **not** the Rode API, meaning they have already been mapped to the client model (if applicable). All the mock responses live in the `cypress/fixture` files.
* If you run the Cypress tests against a real instance of Rode, most of the tests will fail because a lot of the assumptions are based on the mock data, ensuring that the correct pieces of data are showing on the screen.
