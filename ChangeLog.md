# ChangeLog

## V6.0 (Currently in Alpha - use branch to test)
- Removed support for separate parameters for Network constructor - use options structure instead.

## V5.9
- New handler `prepareLink` to prepare links, for example to define a `distance`
- NodeRenderer uses `radius` for circular nodes and `width` and `height` for rectangular ones. but defaults to the previous values if not specified.

## V5.8
- New handlers `clickOnNode` and `clickOnRefLink` which default to `showDetails` and `toggleNodes` but can be overwritten to handle these events different.
- Fixed: `toggleNode()` doesn't fail when a link type is set but not an array.

## V5.7
- Support for [RefLinks](https://github.com/jschirrmacher/netvis/wiki/RefLinks).

## V5.6
- Can pass options to fetch now with 'fetchOptions'

## V5.5
- Added new functions to update and scale to nodes.
- Moved node rendering code to separate class `NodeRenderer` to make it easier to overwrite it.
- All classes are in global namespace now.

## V5.4
- New option `suppressImagesAboveLevel` for Network to hide background images of nodes which are 'far away'.
- Fixed: works with data structures which doesn't have `links` in the node.
- Fixed: addNode() handles links of the new node now.
- Added a lot of tests.

## V5.3
- Network constructor now accepts an `options` structure as a single parameter. Separate parameters are deprecated now and leave an information in the console.
- Calculation of node distances works with bi-directional links
- Removed language specific text handling - this can be and should be done outside of this library

## V5.2
- New optional `prepare` handler to prepare data after loading

## V5.1
- Moved example to a [separate project](https://jschirrmacher.github.io/netvis-server/) to make the code base smaller and free of data which is only for demo purposes

## V5.0
- Breaking change: Rolled up to only one bundle.js (74KB) instead of separate JavaScript files
- Use of d3.js v5.7

## V4.1
- Changed handling of language specific texts. Instead of supplying them with the data, they are now in the
  responsibility of the caller und need to be given as another (optional) parameter to the `Network` constructor

## V4.0
- Breaking change: New format of JSON file. Instead of using a separate `links` section in the JSON file, the links of
  a node are placed in an attribute of the node. See chapter [Structure of network data](#stucture-of-network-data)
  for details.

## V3.0
- Improved user experience by reducing the number of clicks needed to show node details.
- Command buttons on the node are removed. Instead, you should use buttons in the details dialog form.
- Your `showDetails` event handler should not append or remove the form to the document body any more. This is done
  automatically now, so you only need to assign the html code to the `innerHTML` property of the `form` parameter.
- The example has two different views now which can be shown via two buttons at the window top.

## V2.10
- Distance between nodes can be configured
- Enhanced example to show different views of the same data

## V2.9
- Can start a dev session via `npm start` using `forever --watch` for an easier development cycle

## V2.8
- New functions to add nodes and to add and remove links

## V2.7
- Nodes can have an optional 'className' attribute which is used to css class them

## V2.6
- Nodes can have an optional 'fontSize' attribute
- Text background is now generated automatically, so there is no need to define text-only
  rectangles any more

## V2.5
- Added a feature to update nodes via the `showDetails` handler

## V2.4
- Fixed an error when removing nodes from the diagram which kept some links and nodes visible
- Moved dependency to Babel to dev-dependencies

## V2.3
- New feature: 'initialized' event

## V2.2
- New feature: Nodes can be deleted if they have the attribute `deleteable`
- Fixed: Fixed problems with hiding and showing nodes
- Fixed: when creating new nodes, identify existing nodes case-insensitivly
- Updated example: command button titles in english, white background for zoom buttons

## V2.1
- New feature: zoom buttons
- Fixed: Javascript error when clicked on background

## V2.0
- Re-organized expected command button DOM structure, so you might need to
  adapt them. See chapter "command buttons" for details.

## V1.2
- Show details of a node, if it has an attribute `details`
- New function `hide` and `show` in `ForceDiagram`
- New function `showDetails` in `Network`

## V1.1
- Moved command buttons out of the classes to make them more easily stylable,
  thus requiring you to define them explicitly in your svg (see chapter
  'Command buttons'.
- Click on nodes doesn't open and close them any more, instead, a menu is
  shown with buttons to show or hide the connections.
- New functions `Network.openNode()` and `Network.closeNode`.
