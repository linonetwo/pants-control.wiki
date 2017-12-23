# How to implement runtime template

In the semantic wiki, templates are rendered on the server side.

But recent trend is storing data at the backend and using templates that are functions from data to HTML.

So the basic idea is using JSON data (user-written JSON and draft-js serialized JSON), and render user-written JSON by React, render draft-js serialized JSON by draft-js.

Finally, we put React generated HTML into draft-js ContentBlock. So at the end, there will only be draft-js ContentBlock.

## Implementation

We need a ContentBlock that can store code like HTML and React.

We need a ContentBlock that can dynamically load HTML from other note.

## Cache

When some React code gets ran, it will generate a note contains static HTML CSS JS for caching.