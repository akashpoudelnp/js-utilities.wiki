
The `JSCollection` class is a core utility provided by the JS Utilities package. It enables you to manipulate and work with collections of data easily.

## Basic Usage

Here's a basic example of using the `JSCollection` class:

```javascript
import { JSCollection } from 'neat-js-utilities';

const arr = [
    { id: 1, name: 'John' },
    { id: 2, name: 'Jane' },
    { id: 3, name: 'Joe' }
];

const collection = new JSCollection(arr);

collection.where('id', '>', 2).toArray();
// Output: [{ id: 3, name: 'Joe' }]
Stay tuned for more examples and utility methods in the following pages!

markdown
Copy code

**Wiki Page 3: JSCollection Utility Methods**
JSCollection Utility Methods
The JSCollection class comes with various utility methods that allow you to filter, manipulate, and extract data from your collections.

Utility Methods Example
Here's an example demonstrating some of the utility methods available:

javascript
Copy code
import { JSCollection } from 'neat-js-utilities';

const arr = [
    { id: 1, name: 'John' },
    { id: 2, name: 'Jane' },
    { id: 3, name: 'Joe' }
];

const collection = new JSCollection(arr);

// Get the items where the id is greater than 2
collection.where('id', '>', 2).toArray(); // [{ id: 3, name: 'Joe' }]

// Get the first item where the id is greater than 2
collection.where('id', '>', 2).first(); // { id: 3, name: 'Joe' }

// Get the last item where the id is greater than 2
collection.where('id', '>', 2).last(); // { id: 3, name: 'Joe' }

// Get the keys of the items where the id is greater than 2
collection.where('id', '>', 2).keys('name'); // ['Joe']