RefLinks allow the user to show connections to other nodes to be shown by a single click. When enabled, for each type of connection a button is shown beside each node when the node is hovered with the mouse. When the user clicks on one of these buttons, the connections of this type are made visible.

## Enabling RefLinks

To enable RefLinks, simply add the option `showRefLinks: true` to your `NodeRenderer`:

    const network = new Network({
      dataUrl: name,
      domSelector: '#root',
      nodeRenderer: new NodeRenderer({showRefLinks: true})
    })

## Customizing RefLinks

You can easily use language specific texts for your RefLinks buttons by providing the `NodeRenderer` with a `texts` option containing an object with attributes for each type which has the language specific text as its value.

If you prefer to use icons as your RefLinks buttons, you need to overwrite `renderRefLinksContent` function in your NodeRenderer. Here is an example:

    const icons = {
      topic: '💬',
      person: '👤'
    }
    const nodeRenderer = new NodeRenderer({showRefLinks: true})
    nodeRenderer.renderRefLinksContent = function (enter) {
      enter.text(d => icons[d.type])
    }
    const network = new Network({
      dataUrl: name,
      domSelector: '#root',
      nodeRenderer
    })