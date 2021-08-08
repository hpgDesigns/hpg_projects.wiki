## Warning

**This template should not be used in main article space, as it renders
any content obscured within the template unprintable. This is especially
true with text content, such as citations, according to a [June 2007
discussion](Wikipedia:Templates_for_deletion/Log/2007_June_11#Template:Scrollref "wikilink").**

Please, if you see a scroll box in article space, remove it and put a
hidden warning.

## Description

This [scrolling list](Help:Scrolling_list "wikilink") template creates a
scroll-box within a page that allows for large content to be limited to
a given number of pixels on the page.

  - Examples:

<!-- end list -->

  - Photo gallery: [La
    Spezia](:it:La_Spezia#Galleria_fotografica "wikilink") (on it.wiki)
  - Photo gallery:
    [Pertini](:it:Pertini#Galleria_fotografica "wikilink") (same as
    above)

<!-- end list -->

  -
    <small>To edit the size of captions, you may use the following
    code:</small>
    <small>`<div style="clear:both; text-align:center;
    font-size:90%">`<sup>`........`</sup>`</div>`</small>

## Usage

<div style="border: 1px #ccc solid; padding:1em;">

****

</div>

The colored text should be properly replaced as here described:

<span style="color:blue">width</span>

  -
    The width of the box, expressed in pixel or in percent.
    (**default=100%**)

<span style="color:blue">height</span>

  -
    The height of the box, you should express this value exclusively in
    pixel. (**default=230px**)

<span style="color:green">contents</span>

  -
    The text that should be displayed inside this frame. Note that the
    scroll bar will appear only if the text is long enough to overflow
    the given height. (**required field**, no default value)

## Examples

### Example 1 (Simple)

#### Code

    <nowiki>
    {{scroll box|
    * Example 01
    * Example 02
    * Example 03
    * Example 04
    * Example 05
    * Example 06
    * Example 07
    * Example 08
    * Example 09
    * Example 10
    * Example 11
    * Example 12
    * Example 13
    * Example 14
    * Example 15
    }}
    </nowiki>

#### Result

Some text:

### Example 2 (With 1 param)

#### Code

    <nowiki>
    {{scroll box|text=
    * Example 01
    * Example 02
    * Example 03
    * Example 04
    * Example 05
    * Example 06
    * Example 07
    * Example 08
    * Example 09
    * Example 10
    * Example 11
    * Example 12
    * Example 13
    * Example 14
    * Example 15
    }}
    </nowiki>

#### Result

### Example 3 (width)

#### Code

    <nowiki>
    {{scroll box|width=75%|text=
    * Example 01
    * Example 02
    * Example 03
    * Example 04
    * Example 05
    * Example 06
    * Example 07
    * Example 08
    * Example 09
    * Example 10
    * Example 11
    * Example 12
    * Example 13
    * Example 14
    * Example 15
    }}
    </nowiki>

#### Result

### Example 4 (width and height)

#### Code

    <nowiki>
    {{scroll box|width=150px|height=100px|text=
    * Example 01
    * Example 02
    * Example 03
    * Example 04
    * Example 05
    * Example 06
    * Example 07
    * Example 08
    * Example 09
    * Example 10
    * Example 11
    * Example 12
    * Example 13
    * Example 14
    * Example 15
    }}
    </nowiki>

#### Result

## See also

  - [Help:Scrolling list](Help:Scrolling_list "wikilink")

<includeonly>

[ar:قالب:صندوق درج](ar:قالب:صندوق_درج "wikilink")
[dsb:Pśedłoga:Kulanje](dsb:Pśedłoga:Kulanje "wikilink")
[eo:Ŝablono:Scroll](eo:Ŝablono:Scroll "wikilink")
[hsb:Předłoha:Kulenje](hsb:Předłoha:Kulenje "wikilink")
[it:Template:Scroll box](it:Template:Scroll_box "wikilink")
</includeonly>

[Scroll
box](Category:Wikipedia_formatting_and_function_templates "wikilink")
[Scroll box](Category:Archival_templates "wikilink")