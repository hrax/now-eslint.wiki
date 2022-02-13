You can customize every profile by adding/editing one of the following files.

# tables.json

```json
{
  "tableName": {
    "fields": ["field1", "field2"]
  }
}
```

# resources.json

By creating `resources.json` in your profile, you can extend some details of your report.

## Adding custom Report Overview - Resources links

```json
{
  "overview-resources": [
    {
      "label": "Google",
      "link": "http://www.google.com"
    },
    {
      "label": "Example domain",
      "link": "http://www.example.com"
    },
  ]
}
```

# eslint.json

Properties to configure ESLint object are the same as for the [ESLint class](https://eslint.org/docs/developer-guide/nodejs-api#eslint-class)

To configure the NOW ESLint to use a specific ESLint configuration you can add `overrideConfig` property to it as such

```json
{
  "overrideConfig": {
    "no-console": 1,
    "no-undef": 0
  },
}
```

To configure the NOW ESLint to use a specific ESLint configuration file you can add `overrideConfigFile` property to it

```json
{
  "overrideConfigFile": "/users/sample-user/.eslintrc"
}
```

If you are using ESLint plugins, you will need to point linter to their intallation folder via

```json
{
  "resolvePluginsRelativeTo": "/users/sample-user/node_modules/"
}
```