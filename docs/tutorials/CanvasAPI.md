# Canvas

While the Canvas works with the [Editor]{@tutorial EditorAPI}, it can also
work on its own.

Its methods can be summarized here.

See also the [JSDocs entry for Canvas]{@link module:svgcanvas}.

## Showing two drawings at once

Use one `SvgCanvas` per document. Putting two canvases in different `<div>`s
in the same document does not keep their state separate. After creating the
second canvas, calling `getResolution()` on the first can return the second
drawing's dimensions, and `setDocumentTitle()` can change the second drawing.

To show both drawings on one page, embed your canvas page twice:

```html
<iframe src="./canvas.html" title="First drawing" width="600" height="500"></iframe>
<iframe src="./canvas.html" title="Second drawing" width="600" height="500"></iframe>
```

Here, `canvas.html` is your page that imports `SvgCanvas` and constructs a
single canvas. Run that initialization inside each frame, not in the parent
page. This separates the live drawings, not browser storage shared by frames
on the same origin.

## Exposed `svgCanvas` private methods and properties

These are supplied in an object supplied as the first parameter to each
extension function (see [ExtensionDocs]{@tutorial ExtensionDocs} for
an example and information).

See their [JSDocs API]{@link module:svgcanvas.PrivateMethods}.

## Canvas events

See [Events]{@tutorial Events} (under "Canvas events").
