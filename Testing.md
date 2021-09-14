# E2E Tests

## Cypress instalation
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