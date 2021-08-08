This template is a shortcut for producing shadows. It generates the CSS
for various browsers. Supported browsers are the current versions of
Opera, Firefox, Safari, Chrome and Internet Explorer 9.

### Usage

Insert this template within a style tag of any element:

`{{box-shadow | X-offset | Y-offset | blur radius | #color}}`

  - `X-offset` and `Y-offset` – Specify the offset of the shadow to the
    right and below the element. Use negative values for a shadow to the
    left and above. Default is 4px.
  - `blur radius` – Specifies the width of blurring added to the shadow
    border. Default is 4px.
  - `color` – Specifies the color of the shadow. Default is
    `#CCC;`.

### Example

  - <tt>
    <div style="background-color: #FFFFDD; border: 1px solid #808000; padding: 5px; '''<nowiki>{{box-shadow}}</nowiki>'''">
    Lorem ipsum...
    </div>
    </tt> will produce a box with the default border
shadow:

<div style="background-color: #FFFFDD; border: 1px solid #808000; padding: 5px; {{box-shadow}}">

Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod
tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim
veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea
commodo consequat. Duis aute irure dolor in reprehenderit in voluptate
velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint
occaecat cupidatat non proident, sunt in culpa qui officia deserunt
mollit anim id est
    laborum.

</div>

  - <tt>
    <div style="background-color: #FFFFDD; border: 1px solid #808000; padding: 5px; '''<nowiki>{{box-shadow|4px|4px|8px|#A0A080}}</nowiki>'''">
    Lorem ipsum...
    </div>
    </tt> will produce a more pronounced and colored
shadow:

<div style="background-color: #FFFFDD; border: 1px solid #808000; padding: 5px; {{box-shadow|4px|4px|8px|#A0A080}}">

Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod
tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim
veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea
commodo consequat. Duis aute irure dolor in reprehenderit in voluptate
velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint
occaecat cupidatat non proident, sunt in culpa qui officia deserunt
mollit anim id est laborum.

</div>

### Compatibility

  - See
    [box-shadow](https://developer.mozilla.org/en-US/docs/CSS/box-shadow#Browser_compatibility)
    on the Mozilla Developer Network for all broswer compatibility
    details.

### See also

  -
  -
  -
<includeonly>

[bs:Šablon:Box-shadow](bs:Šablon:Box-shadow "wikilink")
[dsb:Pśedłoga:Seń kašćika](dsb:Pśedłoga:Seń_kašćika "wikilink")
[eo:Ŝablono:Kesta ombro](eo:Ŝablono:Kesta_ombro "wikilink")
[fa:الگو:Box-shadow](fa:الگو:Box-shadow "wikilink")
[ja:Template:Box-shadow](ja:Template:Box-shadow "wikilink")
[pl:Szablon:Cień ramki](pl:Szablon:Cień_ramki "wikilink")
[ru:Шаблон:Box-shadow](ru:Шаблон:Box-shadow "wikilink")
[sk:Šablóna:Tieň](sk:Šablóna:Tieň "wikilink")
[sq:Stampa:Hija](sq:Stampa:Hija "wikilink")
[th:แม่แบบ:Box-shadow](th:แม่แบบ:Box-shadow "wikilink")
[uk:Шаблон:Box-shadow](uk:Шаблон:Box-shadow "wikilink")
[zh:Template:Box-shadow](zh:Template:Box-shadow "wikilink")
</includeonly>

[Category:Cross-browser compatibility
templates](Category:Cross-browser_compatibility_templates "wikilink")