# Event Handlers

When calling `new Network()` (see above), there is an optional option `handlers`,
which is an object containing event handlers which are called, if the user
does an action which requires the network to be changed permanently.

These are the possible events:

- `initialized` - Is called when the diagram is initialized
- `prepare` - Is called after data is loaded. It gets this data as parameter and should return data in the same form, but it can modify the data, for example make some of the nodes visible.
- `prepareLink` - Is called for each link created with the data of the link: `{id, source, target}` which can be extended here and should be returned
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
