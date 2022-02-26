> So the configuration is entirely nested within a directory within the typical lua directory now, why?

The thought here has been two things, the first is that were anyone else to use this configuration, it simplifies the process of overriding my defaults by simply including their configurations below my single import statement in `init.lua` (the top level most `init.lua`) which I hope streamlines anyone else adopting this configuration that doesn't like things exactly like I do but has no taste for diving into my code and working it out from the bottom up. This is intended to make that easier without turning it into a module or locked in paradigm like the venerable but hard to work with repos listed at the bottom of the README.

It also makes for a neat top-most `init.lua`, which I think is a much better way to organize things in Lua code, keeping the most important code from being a hideous mess makes it mentally less straining to work with. There is a reason I don't work with emacs and the lisp monsteriousity under its hood.

> Why Use Lua?

For me personally, because I know a bit of Lua already from AwesomeWM configuration. Not its biggest fan but like it more than vimscript for instance.

For NeoVim as software, Lua was designed to extend applications, exposing C functionality while retaining the top-to-bottom readability of the scripting languages. Which is cool, too bad its an ugly language that is practically useless everywhere else...

**But really** it makes my NeoVim configuration scream compared to the sluggish vim configuration I was using prior and suffers from none the the issues with structuring paradigms that are archiac and inaccessible that vim configurations typically suffered from (which you can still use but there is little point when you can use packer to achieve the same thing and keep your configuration organized in such a way as to make the most sense to you).

