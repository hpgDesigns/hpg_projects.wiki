<div id="template-documentation" class="template-documentation iezoomfix">

{{\#ifeq:  | |
|

<div style="padding-bottom: 3px; border-bottom: 1px solid #aaa; margin-bottom: 1ex;">

{{

` #if: `
` | `
` | `
`   `<span class="editsection plainlinks" id="doc_editlinks">`{{`
`   #if: `
`   | `[`/doc}}}`]({{fullurl:{{{docpage "wikilink")` [``] `
`   | `
`     [[`` }} }} create]]`
`   }}`</span>
` }} `<span style="{{#if: {{{heading-style|}}}
  | {{{heading-style|}}}
  | {{#ifeq: {{SUBJECTSPACE}} | {{ns:Template}}
    | font-weight: bold; font-size: 125%
    | font-size: 150%
    }}
  }}">`{{#switch: `
` | ¬ =   `
`   `
`   {{#switch: `` `
`   | `` = `![`Template-info.svg`](Template-info.svg
"Template-info.svg")` Template documentation`
`   | `` = Summary`
`   | #default = Documentation`
`   }}`
` | #default = `
`   `
`   `
` }}`</span>

</div>

}}<noinclude>

</div>

</noinclude>