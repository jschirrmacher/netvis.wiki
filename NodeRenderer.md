#NodeRenderer

This class specifies how nodes are displayed. It provides the following functions:

- `constructor(options)` - is called when a new NodeRenderer is created. Options see below
- `setup(svg)` - Is called by `ForceDiagram` after the svg DOM element is created. This allows the node renderer to create own elements inside the svg like a `<defs>` tag.
- `getTransformation(node)` - Returns the CSS transformation for the node.
- `getClass(node)` - Returns CSS classes to be used for a node.
- `render(selection)` - Renders the nodes in the given selection.

## Options

The following options can be specified when a NodeRenderer is created:

- `showRefLinks` - a boolean flag to enable the usage of RefLinks. If you use more than one type of connections, you might enable this. If you only use very simple networks with only a single type of connection, set it to `false` or leave the option unset (the default).
- `texts` - an object containing language specific texts.
- `imageSuppressionLevel` - the level from which on nodes don't show their image. If you omit the option or set it to `-1` (the default), all nodes use their image.
- `levelSteps` - This is a scaling factor which is used to reduce the size of nodes depending on their level. Use `0` if you don't want to scale nodes (the default).

## Rendering nodes

The `render()` function of the standard NodeRenderer class draws circular and rectangular nodes, which is distinguished by their `shape` attribute. Additionally, a title is placed below the visual representation of the node. If specified in the options, [RefLinks](RefLinks) are shown as well.

This behavior can be modified by overwriting this standard `render()` function. To do this, it is necessary to know, how it is implemented:

    render(enter) {
      this.renderCircle(enter.filter(d => d.shape === 'circle'))
      this.renderRect(enter.filter(d => d.shape === 'rect'))
      this.renderTitle(enter)
      if (this.options.showRefLinks) {
        this.renderRefLinks(enter)
      }
    }

So, if you want, for example, to have only circular nodes without title and reflinks, you could simply overwrite the function like this:

    const nodeRenderer = new NodeRenderer()
    nodeRenderer.render = NodeRenderer.renderCircle

Then, simply specify your modified of nodeRenderer to the options of the `Network` constructor:

    new Network({nodeRenderer, ...})
