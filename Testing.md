# E2E Tests

## Cypress instalation (as dev dependency)
```
yarn add cypress eslint-plugin-cypress -D
````

## Add script to package.json
```
scripts: {
  "test:integration:open": "cypress open"
}
```

## Create cypress.json configuration file
```
{
  "baseUrl": "http://localhost:3000",
  "video": false,
  "testFiles": "pages/*/*.spec.js"
}
```
Maybe this configuration does not load all your tests files.

## Configure .eslint.js
```
env: {
    browser: true,
    es2021: true,
    'cypress/globals': true,
  },
  ...
  extends: [
    'plugin:cypress/recommended',
    'plugin:react/recommended',
    'airbnb',
  ],
```

## Ignore tests from git
```
# cypress
cypress/fixtures
cypress/integration/1-getting-started
cypress/integration/2-advanced-examples
```

# Unit tests

## Jest installation (as dev dependency)
```
yarn add -D eslint-plugin-jest jest @types/jest
```

## Jest Configuration for unit tests
### jest.config.js
```
module.exports = {
  setupFilesAfterEnv: ['<rootDir>/jest.setup.js'],
  moduleDirectories: [
    '<rootDir>/node_modules',
    'node_modules',
  ],
  testPathIgnorePatterns: [
    '<rootDir>/.next/',
    '<rootDir>/cypress/',
    '<rootDir>/dist/',
  ],
  testEnvironment: 'jsdom',
};
````

### jest.setup.js
```
// Jest Configs and Extensions
```

## package.json
```
scripts: {
    "test": "jest",
    "test:watch": "jest --watch"
}
```

# React Component Tests
## React Testing Library Installation (as dev dependency)
```
yarn add @testing-library/react-hooks @testing-library/jest-dom @testing-library/react jest-styled-components jest-canvas-mock eslint-plugin-jest -D
```

## jest.setup.js
```
import 'jest-styled-components'; // Styled Components
import 'jest-canvas-mock'; // <Lottie /> (JS-DOM)
import '@testing-library/jest-dom'; // Traz expects decentes para lidar com styles e outras coisas do HTML
```

## .eslint.rc
```
module.exports = {
  env: {
    'jest/globals': true,
  },
  extends: [
    'plugin:react/recommended',
  ],
  ....
  overrides: [
    {
      files: [
        '**/*.test.js',
      ],
      plugins: ['jest'],
      env: {
        jest: true,
      },
      // eslint-disable-next-line global-require, import/no-extraneous-dependencies
      ...require('eslint-plugin-jest').configs.recommended,
    },
  ],
};
```
