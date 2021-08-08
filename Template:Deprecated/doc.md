The simplest form contains no arguments, and also should be avoided:

`{{deprecated}}`

As you can see, it wants a suggested replacement. See
[deprecated](deprecated "wikilink") for more information on this
reasoning.

However, first, let's introduce a reason for the deprecation. Do this
with the first argument:

`{{deprecated|reason}}`

Then we can introduce the suggested replacement:

`{{deprecated|reason|replacement}}`

Or we can be cryptic and only offer a replacement:

`{{deprecated||replacement}}`

Sometimes, "This" is not descriptive enough. We also support the "what"
argument to specify what exactly is deprecated.

`{{deprecated|what=Living|It is inefficient|Upgrade to digital}}`