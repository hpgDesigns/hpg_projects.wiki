This template creates a radial gradient background. This currently works
in Firefox (3.6 and up), Opera (12.0 and up), Safari (5.1 and up),
Google Chrome (10 and up) and Internet Explorer (10 and up).

## Usage

Use within a CSS style tag. The template uses the `background-image`
property.

`<div style="{{radial-gradient | position | shape [size] | #color
[stop], #color [stop][, #color [stop], ...] }}">Lorem ipsum...</div>`

1.  `position` – Mandatrory. Specify the X and Y position of the center
    of the gradient. This can be any valid CSS position value.
2.  `shape` – Mandatory. Specify the shape of the gradient using
    keywords or CSS size values. Valid keywords are:
      - `ellipse`
      - `circle`
3.  `size` – Optional. Specify the size of the radial using keywords or
    CSS size values.<sup>[note 1](#note1 "wikilink")</sup> Valid
    keywords are:
      - `farthest-corner` (or `cover`); Extends the radial to the
        farthest element corner, ensuring the gradient covers the entire
        element. This is the default.
      - `closest-corner`; Extends the radial to the closest corner.
      - `farthest-side`; Extends the radial to the farthest edge.
      - `closest-side` (or `contain`); Extends the radial to the closest
        edge, ensuring the gradient does not extend beyond the element's
        borders.
4.  `color` – The first two colors are mandatory. You can define any
    number of additional colors, separated with commas.
5.  `stop` – Optional. You can specify a stop position for each color
    using a percentage (e.g. 45%) or pixels (e.g. 60px).

<span id="note1">[***^note 1***](#ref1 "wikilink")</span>: Firefox does
*not* yet support explicit size values, only keywords.

## Technical notes

The template does not assign a default background-color, and therefor
does not provide an automatic fallback for browsers that do not support
gradients. To provide a fallback, always specify a background color in
front of the template.

This template uses the new CSS3 properties for radial gradients:
`-moz-radial-gradient`, `-o-radial-gradient`, `-webkit-radial-gradient`
and `radial-gradient`.

## Examples

  - `<div style="{{radial-gradient|100px center|ellipse cover|#ffdddd,
    #ddddff}}">Lorem ipsum...</div>` will
produce

<div style="width: 480px; {{radial-gradient|100px center|ellipse cover|#ffdddd, #ddddff}}">

Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod
tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim
veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea
commodo consequat. Duis aute irure dolor in reprehenderit in voluptate
velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint
occaecat cupidatat non proident, sunt in culpa qui officia deserunt
mollit anim id est laborum.

</div>

  - `<div style="{{radial-gradient|center|ellipse contain|#ffdddd,
    #ddffdd 50%, #ddddff}}">Lorem ipsum...</div>` will
produce

<div style="width: 480px; {{radial-gradient|center|ellipse contain|#ffdddd, #ddffdd 50%, #ddddff}}">

Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod
tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim
veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea
commodo consequat. Duis aute irure dolor in reprehenderit in voluptate
velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint
occaecat cupidatat non proident, sunt in culpa qui officia deserunt
mollit anim id est laborum.

</div>

  - `<div style="{{radial-gradient|top|circle|#ffdddd, #ddddff}}">Lorem
    ipsum...</div>` will
produce

<div style="width: 480px; {{radial-gradient|top|circle|#ffdddd, #ddddff}}">

Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod
tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim
veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea
commodo consequat. Duis aute irure dolor in reprehenderit in voluptate
velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint
occaecat cupidatat non proident, sunt in culpa qui officia deserunt
mollit anim id est laborum.

</div>

## Considerations

Above examples use contrasting colors to show the effect more clearly.
It is best to use subtle differences in color to enhance the appearance,
rather than radically change it. This also minimizes the effects between
browsers that do and do not support gradients.

## See also

  -
  -
  -
<includeonly>

</includeonly>

[Category:Cross-browser compatibility
templates](Category:Cross-browser_compatibility_templates "wikilink")