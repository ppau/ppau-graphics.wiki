# Alternate backends

`rsvg` is quick and dirty by intention. However, that doesn't necessarily match our needs; in a proper deployment context, most of these files need only be rendered once a year or so. 

As such, an alternate render backend such as Inkscape might be more appropriate

# Just auto-rendering every configuration

Currently, a single file (of whatever format) is rendered regardless of tag settings. 

In this alternate universe, running render.py with no arguments would automatically render every output format and every configuration of tags (none, no print, all). 

# Ability to render a single file with specified settings

There's potential for refactoring here.