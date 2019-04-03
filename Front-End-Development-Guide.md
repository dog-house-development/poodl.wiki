- [Testing](#testing)
  - [Creating unit tests](#creating-unit-tests)
  - [Running unit tests](#running-unit-tests)
    - [Failing snapshots](#failing-snapshots)
  - [Running tests with code coverage](#running-tests-with-code-coverage)

## Testing

Once you have made changes to the front end, make sure that you add/modify the appropriate tests relating to your changes.

### Creating unit tests

Check out the [React Component Unit Test Guide](React-Component-Unit-Testing)

### Running unit tests

To run unit tests for the front end:

```bash
yarn test:client
```

#### Failing snapshots

If you have failing snapshots when you run the tests, review the differences, and if everything checks out, press `u` to update them. If you are not running the tests in 'watch mode', then run:

```bash
jest -u
```

Our tests are located in sibling directories of the classes that they are testing. For example the tests for `/client/src/components/pages/ViewAllAdmins.js` are located in `/client/src/components/pages/tests/ViewAllAdmins.test.js`

### Running tests with code coverage

```bash
yarn client:coverage
```
