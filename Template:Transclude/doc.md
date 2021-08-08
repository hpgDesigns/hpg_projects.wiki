This template resolves page names as they would be handled by
MediaWiki's template-transclusion process. It thereby removes ambiguity
when doing *other* things with template pagenames, e.g. linking.

Key usage is in [navboxes'](Template:Navbox "wikilink") view, discuss,
edit (v,d,e) menu.

### Usage

  - `{{transclude| Template:Foo }}` → ****
  - `{{transclude| Category:Foo }}` → ****
  - `{{transclude| Foo }}` → ****
  - `{{transclude| :Foo }}` → ****
  - `{{transclude| :File:Foo }}` → ****