# Testing a React Component

The following guide will give you an outline of how we set up our unit tests for React Components.

- [Testing a React Component](#testing-a-react-component)
  - [Our testing environment](#our-testing-environment)
  - [Creating a new test file](#creating-a-new-test-file)
  - [Setting up the tests](#setting-up-the-tests)
  - [Creating a new test](#creating-a-new-test)
  - [Testing Return Value](#testing-return-value)
  - [Testing a state change](#testing-a-state-change)
  - [Testing on different props or application state](#testing-on-different-props-or-application-state)
  - [Other ways to test things](#other-ways-to-test-things)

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

## Testing Return Value

To test the return value of a method, we can expect it to equal something.

```javascript
expect(instance.getPartyTime()).toEqual('It is party time!');
```

> You must make sure to use `.toEqual` when testing the return value rather than `.toBe` because `.toBe` is checking to see if they are the exact same object, not whether they are equal or not.

## Testing a state change

To test a `setState()` call, you cannot test the state directly, you have to test the `setState` call

```javascript
// bad
expect(instance.state).toEqual()
//good
expect(instance.setState).toHaveBeenCalledWith({ party: true });
```

## Testing on different props or application state

If you need to test something that would be affected by the props being different, call `setInstanceAndWrapper` at the top of your test

```javascript
it('should be different with different props', () => {
    // change just the props
    setInstanceAndWrapper({ myPropChange: 'I changed it' });
    // change the app state
    setInstanceAndWrapper({}, { myStateChange: 'I changed it' });
});
```

## Other ways to test things

```javascript
// number of times a function has been called
expect(thing).toHaveBeenCalledTimes(2);
// to be null
expect(thing).toBeNull()
// not to be something
expect(thing).not.toEqual()
```
