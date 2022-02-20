<b > This wiki under heavy development awaiting a stable release, the API is currently subject to change </b> 
<br>

Welcome to the `pretty-grid` wiki!
Here you will find everything you need to know about `pretty-grid`'s core-concepts, API and tutorials. 


# Getting started

## Browser

For a browser based project, add the folowing script tag to your `index.html` file

```html
<script src="https://cdn.jsdelivr.net/npm/pretty-grid"></script>
```

All `pretty-grid` features can now be accessed from the `prettyGrid` global object.

```js
const grid = new prettyGrid.Grid(3, 5, 500, 500);
grid.draw(point => ...));
```

A browser example project can be found [here](https://github.com/VadimGouskov/pretty-grid/tree/main/examples/browser-simple-p5)

## Node

For a nodejs based project, install `pretty-grid` using:

```bash
npm install pretty-grid
```

import features from `pretty-grid`

```js
import { Grid } from 'pretty-grid';

const grid = new Grid(3, 5, 500, 500);
grid.draw(point => ...));
```

A node based example project can be found [here](https://github.com/VadimGouskov/pretty-grid/tree/main/examples/node-typescript-p5)
<br/>
<br/>

Now that you got everything ready, visit the [API reference](https://github.com/VadimGouskov/pretty-grid/wiki/API) or [Tutorials](https://github.com/VadimGouskov/pretty-grid/wiki/Tutorials) pages to start making Grids!
