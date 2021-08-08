This template is a shortcut for producing rounded corners. It generates
the CSS for various browsers. Supported browsers are the current
versions of Opera, Firefox, Safari, Chrome and Internet Explorer 9.

### Usage

Insert this template within a style tag of any block-style element:

`{{border-radius | radius1 [radius2 radius3 radius4]}}`

  - If one value is set, this radius applies to all 4 corners.
  - If four values are set, they apply to the top-left, top-right,
    bottom-right, bottom-left corner in that order.

Do not use two or three values, as this results in different rendering
between various
    browsers.

### Example

  - <tt>
    <div style="background-color: #FFFFDD; border: 1px solid #808000; padding: 5px; '''<nowiki>{{border-radius|16px 8px 16px 8px}}</nowiki>'''">
    Lorem ipsum...
    </div>
    </tt> will
produce:

<div style="background-color: #FFFFDD; border: 1px solid #808000; padding: 5px; {{border-radius|16px 8px 16px 8px}}">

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
    [border-radius](https://developer.mozilla.org/en-US/docs/CSS/border-radius#Browser_compatibility)
    on the Mozilla Developer Network for all broswer compatibility
    details.

### See also

  -
  -
  -
<includeonly>

[az:Şablon:Border-radius](az:Şablon:Border-radius "wikilink")
[bs:Šablon:Border-radius](bs:Šablon:Border-radius "wikilink")
[dsb:Pśedłoga:Border-radius](dsb:Pśedłoga:Border-radius "wikilink")
[eo:Ŝablono:Bordera radiuso](eo:Ŝablono:Bordera_radiuso "wikilink")
[fa:الگو:Border-radius](fa:الگو:Border-radius "wikilink")
[hsb:Předłoha:Border-radius](hsb:Předłoha:Border-radius "wikilink")
[it:Template:Border-radius](it:Template:Border-radius "wikilink")
[ja:Template:Border-radius](ja:Template:Border-radius "wikilink")
[ko:틀:Border-radius](ko:틀:Border-radius "wikilink")
[pl:Szablon:Promień ramki](pl:Szablon:Promień_ramki "wikilink")
[ru:Шаблон:Border-radius](ru:Шаблон:Border-radius "wikilink")
[sl:Predloga:Border-radius](sl:Predloga:Border-radius "wikilink")
[uk:Шаблон:Border-radius](uk:Шаблон:Border-radius "wikilink")
[tr:Template:Border-radius](tr:Template:Border-radius "wikilink")
[zh:Template:Border-radius](zh:Template:Border-radius "wikilink")
</includeonly>

[Category:Cross-browser compatibility
templates](Category:Cross-browser_compatibility_templates "wikilink")