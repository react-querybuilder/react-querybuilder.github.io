# Getting started

## TL;DR

* [Basic example (TypeScript)](/sandbox?t=basic-ts)
* [Basic example (JavaScript)](/sandbox?t=basic)
* [More examples](https://github.com/react-querybuilder/react-querybuilder/tree/main/examples/)

## Installation

Install `react-querybuilder` using [npm](https://www.npmjs.com/), [Yarn](https://yarnpkg.com/), [pnpm](https://pnpm.io/), or [Bun](https://bun.sh/), or follow [buildless setup instructions](/docs/buildless.md).

```bash
npm i react-querybuilder
```

### Supported environments

The published packages use the following built-in methods and do not include polyfills for them. This applies to every build, including the `legacy-esm` files, which use older *syntax* (ES2017) but the same methods.

| Method                        | Chrome/Edge | Firefox | Safari | Node.js |
| ----------------------------- | ----------- | ------- | ------ | ------- |
| `String.prototype.replaceAll` | 85          | 77      | 13.1   | 15      |
| `Array.prototype.at`          | 92          | 90      | 15.4   | 16.6    |
| `Object.hasOwn`               | 93          | 92      | 15.4   | 16.9    |
| `structuredClone`             | 98          | 94      | 15.4   | 17      |
| `Array.prototype.toSorted`    | 110         | 115     | 16     | 20      |

To support older environments, load polyfills (e.g. from [`core-js`](https://github.com/zloirock/core-js)) before React Query Builder. For React Native, see [Compatibility packages](/docs/compat.md#react-native).

## Basics

Create a basic query builder by rendering `QueryBuilder` with no props. Import the official stylesheet (available in `.css` and `.scss` formats).

This query builder works but isn't very useful yet. To get real value from it, you need to define fields for users to select from. Pass an array of field objects to the `fields` prop.

In the query builder below, click the "+ Rule" button and then the field selector to see the field choices.

Much better! However, you'll likely want to monitor and control user interactions with the query builder. Let's add state management using React's `useState` hook to store the query object and make it accessible to other components.

The `query` state variable gets passed to the `query` prop, and the `setQuery` setter function handles the `onQueryChange` callback. We'll also initialize the query with some example rules, ensuring each rule's `field` property matches a field `name` from our fields array.

Non-TypeScript version

```jsx
import { useState } from 'react';
import { QueryBuilder } from 'react-querybuilder';
import 'react-querybuilder/dist/query-builder.css';

const fields = [
  { name: 'firstName', label: 'First Name' },
  { name: 'lastName', label: 'Last Name' },
];

export default () => {
  const [query, setQuery] = useState({
    combinator: 'and',
    rules: [
      { field: 'firstName', operator: '=', value: 'Steve' },
      { field: 'lastName', operator: '=', value: 'Vai' },
    ],
  });

  return <QueryBuilder fields={fields} query={query} onQueryChange={setQuery} />;
};
```

## Exporting queries

Use the `formatQuery` function to convert query objects to formats like [SQL](https://en.wikipedia.org/wiki/SQL), [MongoDB](https://www.mongodb.com/), and [CEL](https://cel.dev) ([full documentation](/docs/utils/export.md)). The example below shows real-time SQL generation—modify the query and watch the SQL update automatically.

## Onward and upward!

Explore all React Query Builder options in the [main component documentation](/docs/components/querybuilder.md). Try different configurations, export/import formats, and features in the interactive [demo](/demo).

Coming from another library? See [how React Query Builder compares](/docs/tips/comparison.md), and the guides for migrating from [react-awesome-query-builder](/docs/tips/migrate-from-raqb.md) and [jQuery QueryBuilder](/docs/tips/migrate-from-jquery-querybuilder.md).

## Using with AI agents

React Query Builder publishes an [agent skill](https://agentskills.io) that teaches coding agents to use the library correctly:

```bash
npx skills add react-querybuilder/react-querybuilder --skill react-querybuilder
```

See [Using with AI agents](/docs/ai.md) for manual skill installation, MCP server configuration, LLM-friendly docs ([`/llms.txt`](/llms.txt), [`/llms-full.txt`](/llms-full.txt), [`/llms-api.txt`](/llms-api.txt)), and generated [recipes](/docs/tips/recipes.md).

## Training

For an extended tutorial on configuration and customization of `react-querybuilder`, including information about integrating it with a backend API and advanced reporting components (grids, maps, charts, etc.), check out the course [Building Advanced Admin Reporting in React](https://www.newline.co/courses/building-advanced-admin-reporting-in-react), taught by this library's maintainer at [newline](https://www.newline.co/).
