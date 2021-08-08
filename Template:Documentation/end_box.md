<noinclude>

<div>

</noinclude>

<div style="clear: both;">

</div>

</div>

{{\#if:

` {{#ifeq: `` | off`
` |`
` | ``{{`
`   #switch: `
`   | `
`   | `` = yes`
`   }}`
` }}`

|  {{\#switch:

`     | `
`     | `` = `
`       Editors can experiment in this template's {{`
`       #ifexist: `
`       | `[`/sandbox``
``}}}`]({{{sandbox "wikilink")` `<small style="font-style: normal">`([`` edit] {{!}} [``&newpage=``}} diff])`</small>` `
`       | sandbox `<small style="font-style: normal">`([`` create])`</small>` `
`       }} and {{`
`       #ifexist: `
`       | `[`/testcases``
``}}}`]({{{testcases "wikilink")` `<small style="font-style: normal">`([`` edit])`</small>
`       | testcases `<small style="font-style: normal">`([`` create])`</small>
`       }} pages. `
`      }}
{{#if: `` `
`     | `
`     | Please add categories and interwikis to the `[`/doc}}}`]({{{docpage "wikilink")` subpage.`
`     }}
{{#switch: `
`     | `` =   `
`     | `` =  `[`}}}/`](Special:PrefixIndex/{{{template_page "wikilink")`.`
`     | #default =  `[`}}}/`](Special:PrefixIndex/{{{template_page "wikilink")`.`
`     }}`
`   }}{{#ifexist:``/Print`
`    |`</br>
`   }}`
` }}`

}} {{\#if:

` {{#switch: `
` | doc`
` | testcases = strange`
` }}`
`  `

|
<includeonly>\[\[Category:Wikipedia_pages_with_strange_((documentation))_usage|<noinclude>
 </noinclude>