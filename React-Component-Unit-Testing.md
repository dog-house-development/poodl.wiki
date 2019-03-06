# Testing a React Component

The following guide will give you an outline of how we set up our unit tests for React Components

## Our testing environment

Tools we use:

- Jest: unit testing

- enzyme: snapshot testing

- enzyme serializer: snapshot serializing

## Creating a new test file

- Test files should be placed in a folder called tests that is in the same directory as the component that you are testing.

- A template for testing a connected component can be found [here](Template-For-A-Connected-Component).

- A template for testing a non connected component can be found [here](Template-For-A-Normal-Component)

## Setting up the tests

In the template that you chose, you will see a function that is called `setInstanceAndWrapper`.

In this function, you will set:

- Application State

- Props for the component

- The wrapper and the instance of the wrapper

This function is called before each test is run to set the environment for the test

## Creating a new test

When creating a test for a method, you will wrap it in a `describe` for that method.

For example, a method named `render` would be testing in a wrapper looking like:

```javascript
describe('render', () => {...
```

Then, you will create the individual tests for that method inside that describe wrapper.

```javascript
describe('render', () => {
    it('should match the stored snapshot', () => {
        expect(wrapper).toMatchSnapshot();
    });
});
```

Tests for methods should be very descriptive of what they are testing.