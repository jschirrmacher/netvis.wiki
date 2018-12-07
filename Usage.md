# Usage

To use the package, all you need to do is include the JavaScript bundle into your html

```html
<script src="https://jschirrmacher.github.io/netvis/dist/bundle.js"></script>
```

and define a SVG image like that:

```html
<svg id="root"></svg>
```

All you need else is an initialization call:

```html
<script>
  new Network({
    dataUrl: 'data.json',
    domSelector: '#root'
  })
</script>
```

It reads data from the URL given as `dataUrl` parameter and displays the network
in the svg referenced by the selector defined by `domSelector` parameter.

You can find an example in the repository [netvis-server](https://jschirrmacher.github.io/netvis-server/).

## Structure of network data

The data which is displayed, needs to be JSON encoded and should contain only a `nodes` element on the top level. Nodes is a list of nodes to display.

Each node therefore has an ID, which can be referenced in other nodes:

```json
{
    "nodes": [
        {"id": 1, "name": "First", "shape": "circle", "open": true},
        {"id": 2, "name": "Second", "shape": "rect", "open": true, "links": {"topics": [1]}}
    ]
}
```

Links are grouped by a `type`, so that it is possible to show all connections of a specific type.
Cyclic references are possible.

The `name` contains the name of the node and is displayed inside the node,
the `shape` defines the shape of the node.

There are some optional attributes in a node:

- `image` - image to use as the background for the node. THis could be a photo
  of the person represented by the node, a logo or some other picture.
  It should not be too large, because this influences performance very much.
- `visible` - makes the node initially visible but can be closed by the
  user.
- `open` identifies nodes which should be initially visible together with
  the nodes linked to it, regardless of their initial visibility.
- `keepVisible` - this attribute, when set `true`, keeps the node visible
  and it can't be closed by the user. By making important nodes (the root
  of the network for example) always visible, the user cannot by
  inadvertently close all nodes in the network.
- `connectable` - when set `true`, a button is shown when the user clicks
  a node, allowing to create a new node connected to the current one. See the
  chapter "Handlers" to learn what you should do to make that persistent.
- `deletable` - a flag indicating that the node may be deleted.
- `details` - an URL which returns detail data for the node in JSON format. If
  no details are provided, the node data is used. It only allows for having
  the network view use only some of the node data and then dynamically load
  more data when showing the details.
- `fontSize` - a relative size for the text (1 as the default)
- `className` - a css class to style nodes

You find a more complete example in the [netvis-server](https://jschirrmacher.github.io/netvis-server/) respository.

## Options of Network constructor

- *dataUrl* - URL to fetch data from
- *domSelector* - CSS selector to find DOM element to put the diagram to, should be an SVG
- *handlers* - Event handlers (see separate chapter below)
- *nodeRenderer* - A class which handles rendering of nodes. If not specified, a standard implementation takes place
- *maxLevel* - A maximum level for calculating distances

## Handlers

When calling `new Network()` (see above), there is an optional option `handlers`,
which is an object containing event handlers which are called, if the user
does an action which requires the network to be changed permanently.

These are the possible events:

- `initialized` - Is called when the diagram is initialized
- `prepare` - Is called after data is loaded. It gets this data as parameter and should return data in the same form, but it can modify the data, for example make some of the nodes visible.
- `nameRequired` - The user is required to enter or select a node name. This
  event is sent, if a new connection is to be created. The handler should
  open a dialog and return a Promise which receives the entered node name.
- `newNode` - a new node was created. The handler gets the node name as a
  parameter. It should return a data structure for the new node which is then
  added to the network visualization.
- `nodeRemoved` - a node was deleted. The handler gets the data structure
  defining the node. All connections of the node are deleted as well.
- `newLink` - a new link between two nodes was created. The handler
  gets the data structure `{source, target}` of the link as a parameter.
- `showDetails` - the node has been clicked to show its details.
  The handler function gets a parameter with the detail data of the node,
  the DOM element to which the details form should be placed into and the
  d3 node structure for the node clicked.
  It should return a promise which resolves, when the details dialog is
  closed by the user and should be hidden.

Normally, an application should store data in a database or the file
system, when `newNode`, `nodeRemoved` or `newLink` events arrive.

If the handlers aren't defined, simply nothing happens.

## Network functions

Available functions are currently:

- `openNode(node)` - shows the node's connections.
- `closeNode(node)` - hides the connections of the node, leaving these, which are
  explicitly shown by other opened nodes.
- `toggle(node)` - opens or closes a node, depending on its current state.
- `newConnection(node)` - create a new connection to the given node after asking the user about the name
  for the new node. If the new node doesn't yet exist, it is created. In both cases, a connection from the
  given node to the created or referenced node is created.
- `removeNode(node)` - Delete the node with all its connections.
- `showDetails(node)` - Loads details for the given node and shows a dialog box with this
  detail info. The dialog itself is generated by the `showDetails` handler which
  gets this detail data as a paramter.
- `showNodes(node, type)` - Makes all nodes visible which are connected to the current node
  via links of the given type.
- `updateNode(node)` - updates the view for a node
- `scaleToNode(node)` - brings the node into view and scales the diagram to factor 1
- `update()` - updates the whole diagram
- `scale(factor)` - scales the diagram to the given factor

## Changing nodes

When executing the `showDetails` command, an event handler with the same name is called which is normally used to
display detail information about the selected node. If you use a dialog form to let the user change this information,
you can change the node's representation by resolving to this changed information.

A typical implementation could be like this:

```javascript
function showDetails(data, form) {
  return new Promise(resolve => {
    form.innerHTML = detailFormTemplate(data)
    form.addEventListener('submit', event => {
      event.preventDefault()
      Object.keys(data).forEach(function (key) {
        data[key] = form.elements[key].value
      })
      resolve(data)
    })
  })
}
```

## Zoom buttons

You can add zoom buttons like in the following example:

```html
<div class="zoom">
    <div>
        <div id="zoomOut" onclick="network.scale(0.66)">&#xe016</div>
        <div id="zoomIn" onclick="network.scale(1.5)">&#xe015</div>
    </div>
</div>
```
The intermediate `<div>` is needed to position the buttons in the vertical center. You need a suitable font for that like 'Glyphicons Halflings' from https://www.glyphicons.com/ but it is possible to use other symbols as well, if you replace the entities.

A possible scss for these zoom buttons would be
```css
.zoom {
  position: absolute;
  right: 5px;
  top: 50%;
  font: 20px 'Glyphicons Halflings';

  > div {
    margin-top: -100%;

    > * {
      cursor: pointer;
      background: white;
      padding: 5px 6.5px;
      border-radius: 50%;
      border: 1px solid #ccc;
      margin: 10px 0;
    }
  }
}
```
