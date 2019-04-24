## Framework
[Jest](https://jestjs.io/) and [Babel](https://babeljs.io/) as a testing engine.

[Enzyme](https://airbnb.io/enzyme/) for writing tests, provides an easy API mimicking jQuery's API for DOM manipulation and traversal.


## Structure
Config is located in `client/src/babel.config.js`.

Tests are located in the `client/src/__tests__/` folder.

### Folder structure and naming
Each test will go under the folder of it's type. E.g. components will be at `client/src/__tests__/components/`

Tests are named by what's being tested + .test . E.g. **Navbar.js** component test will be named **Navbar.test.js**