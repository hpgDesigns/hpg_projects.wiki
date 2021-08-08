## Syntax

`{{Languages|PageName}}`

  - **PageName** (optional) - the name of the page to display language
    links for. If omitted then the English version of the current page
    is used. This parameter can normally be omitted, as it is only
    required if you want to link to a page other than the one you place
    the template on, which is very uncommon. If this parameter is used
    on a sub-page make sure you supply the root name, not the full page
    name (e.g. on [MediaWiki/fr](MediaWiki/fr "wikilink") you would need
    to use `{{Languages|MediaWiki}}` and not
    `{{Languages|MediaWiki/fr}}`).

## Usage

The template should only be placed on pages that exist in more than one
language, and it should be placed in the same location on each
translation of the page.

The English version of a page is always the main version, with all other
languages as sub-pages, named using the appropriate language code (see
below).

For example, on the Main Page you would include the text
`{{Languages}}`, both on [Main Page](Main_Page "wikilink") itself, and
on each of its language sub-pages. The template automatically creates
links to any language sub-pages that exist, e.g. <tt>Main Page/ja<tt>,
`Main Page/fr`, and ignores non-existant languages.

See [Project:Language policy](Project:Language_policy "wikilink") for
further details about translating pages.

## Supported languages

This shows you the name of each language's sub-page (using *Main Page*
as an example). Other languages may be added easily as necessary. Please
use the appropriate [prefix, as used on
Wikipedia](meta:List_of_Wikipedias "wikilink") when adding a new
language. Please do *not* add languages for which no pages exist yet, as
this will increase the time needed to include the template without
adding any benefit (languages are only displayed to the user when the
relevant page exists).

The link on the language names goes to the Wikipedia in that language.
**If no Wikipedia in your language exists, do not add pages in that
language to MediaWiki.org\!** This wiki is not the place for language
advocacy - please go through the correct channels, and once your
language has a Wikipedia then please return to add content
here.

| Page name             | Language                                                    |
| --------------------- | ----------------------------------------------------------- |
| Main Page             | [English](:en: "wikilink")                                  |
| Main Page**/af**      | [Afrikaans](:af: "wikilink")                                |
| Main Page**/ar**      | [Arabic](:ar: "wikilink")                                   |
| Main Page**/az**      | [Azerbaijani](:az: "wikilink")                              |
| Main Page**/bcc**     | Southern Balochi                                            |
| Main Page**/bg**      | [Bulgarian](:bg: "wikilink")                                |
| Main Page**/br**      | [Breton](:br: "wikilink")                                   |
| Main Page**/ca**      | [Catalan](:ca: "wikilink")                                  |
| Main Page**/ce**      | [Chechen](:ce: "wikilink")                                  |
| Main Page**/cs**      | [Czech](:cs: "wikilink")                                    |
| Main Page**/da**      | [Danish](:da: "wikilink")                                   |
| Main Page**/de**      | [German](:de: "wikilink")                                   |
| Main Page**/diq**     | [Zazaki](:diq: "wikilink")                                  |
| Main Page**/el**      | [Greek](:el: "wikilink")                                    |
| Main Page**/eo**      | [Esperanto](:eo: "wikilink")                                |
| Main Page**/es**      | [Spanish](:es: "wikilink")                                  |
| Main Page**/fa**      | [Persian](:fa: "wikilink")                                  |
| Main Page**/fi**      | [Finnish](:fi: "wikilink")                                  |
| Main Page**/fr**      | [French](:fr: "wikilink")                                   |
| Main Page**/gl**      | [Galician](:gl: "wikilink")                                 |
| Main Page**/gu**      | [Gujarati](:gu: "wikilink")                                 |
| Main Page**/he**      | [Hebrew](:he: "wikilink")                                   |
| Main Page**/hu**      | [Hungarian](:hu: "wikilink")                                |
| Main Page**/hy**      | [Armenian](:hy: "wikilink")                                 |
| Main Page**/id**      | [Indonesian](:id: "wikilink")                               |
| Main Page**/io**      | [Ido](:io: "wikilink")                                      |
| Main Page**/it**      | [Italian](:it: "wikilink")                                  |
| Main Page**/ja**      | [Japanese](:ja: "wikilink")                                 |
| Main Page**/ka**      | [Georgian](:ka: "wikilink")                                 |
| Main Page**/km**      | [Khmer](:km: "wikilink")                                    |
| Main Page**/ko**      | [Korean](:ko: "wikilink")                                   |
| Main Page**/ksh**     | [Kölsch](:ksh: "wikilink")                                  |
| Main Page**/ku**      | [Kurdish](:ku: "wikilink")                                  |
| Main Page**/mk**      | [Macedonian](:mk: "wikilink")                               |
| Main Page**/ml**      | [Malayalam](:ml: "wikilink")                                |
| Main Page**/mr**      | [Marathi](:mr: "wikilink")                                  |
| Main Page**/ms**      | [Malay](:ms: "wikilink")                                    |
| Main Page**/nl**      | [Dutch](:nl: "wikilink")                                    |
| Main Page**/no**      | [Norwegian](:no: "wikilink")                                |
| Main Page**/oc**      | [Occitan](:oc: "wikilink")                                  |
| Main Page**/af**      | [Pashto](:pl: "wikilink")                                   |
| Main Page**/pl**      | [Polish](:pl: "wikilink")                                   |
| Main Page**/pt**      | [Portuguese](:pt: "wikilink")                               |
| Main Page**/pt-br**   | [Brazilian Portuguese](:pt:Português_brasileiro "wikilink") |
| Main Page**/ro**      | [Romanian](:ro: "wikilink")                                 |
| Main Page**/ru**      | [Russian](:ru: "wikilink")                                  |
| Main Page**/si**      | [Sinhalese](:si: "wikilink")                                |
| Main Page**/sl**      | [Slovene](:sl: "wikilink")                                  |
| Main Page**/sk**      | [Slovak](:sk: "wikilink")                                   |
| Main Page**/sq**      | [Albanian](:sq: "wikilink")                                 |
| Main Page**/sr**      | [Serbian](:sr: "wikilink")                                  |
| Main Page**/sv**      | [Swedish](:sv: "wikilink")                                  |
| Main Page**/ta**      | [Tamil](:ta: "wikilink")                                    |
| Main Page**/th**      | [Thai](:th: "wikilink")                                     |
| Main Page**/tr**      | [Turkish](:tr: "wikilink")                                  |
| Main Page**/uk**      | [Ukrainian](:uk: "wikilink")                                |
| Main Page**/vi**      | [Vietnamese](:vi: "wikilink")                               |
| Main Page**/yue**     | [Cantonese](:zh-yue: "wikilink")                            |
| Main Page**/zh**      | [Chinese](:zh: "wikilink")                                  |
| Main Page**/zh-hans** | Chinese (simplified)                                        |
| Main Page**/zh-hant** | Chinese (traditional)                                       |
| Main Page**/zh-tw**   | Chinese (Taiwan)                                            |

## Example

Here is how the language bar looks on the [Main
Page](Main_Page "wikilink") page:

[Category:Language templates](Category:Language_templates "wikilink")