## The tools:

I’ve tried many tools and finally have found a combination that I like:

* Jest, was created by Facebook and is a testing framework to test JavaScript and React code. Very fast. Has snapshot testing: Helping in reducing the number of tests to write.  Just create a snapshot and if anything changes on the component, an error is generated the next time the test is run. Jest has minimal set-up, has availability to create mocks and spies and gets coverage report with a single command line switch. Also runs tests in parallel which makes it very fast.
* react-test-renderer VS Enzyme : Used to grab snapshots of the DOM tree without the use of jsdom. React-test-rendered doesn’t have an elegant, built in way of rendering and interacting with a component(clicking items, changing text). As such I prefer using Enzyme for all the React unit testing needs. With Enzyme you have the full power of the Enzyme API, including the ability to query elements, get props, set state and interact with various elements in the page.
* enzyme-to-json used to convert Enzyme wrappers for Jest snapshot matcher. You can go testing even without it, but it turns out that the snapshot test will serialize the whole Enzyme wrapper, which is a ton of gibberish that is not relevant to your test. Using enzyme-to-json ensures that you get more focused tests: only the component own markup gets serialized into the snapshot. That also means when the test fails you get a much more focused context to what exactly was the failure. An added benefit is that besides shallow rendering you can use mount and then serialize the component with enzyme-to-json.
* redux-mock-store —Is a small package that will help on mocking a redux store as it’s name suggests. Basically, it emulates the redux store (same API) but just for test purposes.

## What's been tested?

One of the main benefits of Redux is the clear separation that exists between the views and the business logic, which also allows the two parts to be tested independently. Testing our business logic translates into testing the various Redux constructs — reducers, selectors and action handlers (thunks, as I am using redux-thunk).

* Component Tests: Testing the UI (the presentational components - pure stateless components). With Jest there's a very easy way to do this by creating snapshots. Using the shallow renderer of Enzyme to help creating the snapshot. But snapshot doesn’t handle event and props etc, so these should be tested in the component separately:
* Simulating events: For example, testing to check whether the onClick event is being handled correctly. Our click events triggers an alert and we can easily mock this functionality in Jest by using jest.fn(). After shallow rendering our component and simulating a click event. Check if the alert is being called with the correct string. See BankListItem.test.js for an example on the component's folder.
* Testing the state: The state of components can also be easily tested. For example, the onChange event on any form input. Any key presses on the keyboard should change state, that itself re renders the input component with new values. I haven't get down to do any in this app so I don't have examples mention here.
* Components/Connected Components: Components connected to redux store need to use redux-mock-store, as usually the store is needed as a prop. I opted to pass the store directly and shallow render but I also could wrap the connected component in a <Provider> tag and full render. Examples in _containers/Statement/StatementPage.test.js_ and _components/Header/Header.test.js_

## Unit Tests: Testing business logic without UI, as separate units. These comprises tests for:

1. Reducers: Reducers are pure functions that return the new state after the action was applied, and that's the behavior tested. The benefit of pure functions is that there are no side effects so no mocking is required.
2. Selectors: Selectors are also pure functions that take the existing global state and return some derivative data from it. Once again there are no side effects so no mocking is required.
3. Action creators: Action creators are functions which return plain objects. When testing action creators I test whether the correct action creator was called and also whether the right action was returned. For async action creators using Redux Thunk, it's best to completely mock the Redux store for tests, then apply middleware to a mock store using redux-mock-store. 
4. Services: No tests to services have been made.
5. Integration tests for the entire store: Integration testing is about how our units interconnect. No integrations test have been made.

## Code Coverage
Code coverage comes right out of the box and all you have to do is issue the command as shown:

``npm test -- --coverage``

On the project folder, there will be a folder coverage created. Open the index.html from this folder and this is how the report looks in a browser. /nopa/coverage/lcov-report/index.html

