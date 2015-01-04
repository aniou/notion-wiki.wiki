# Table of Contents
- [Themes](#themes)
- [Lua scripting](#lua-scripting)
    - [Debugging](#debugging)
    - [Finding windows id's and X properties](#finding-windows-id-s-and-x-properties)
    - [Snippets](#snippets)
- [Examples](#examples)
    - [Removing keybindings](#removing-keybindings)
    - [Mouse behavior](#mouse-behavior)
        - [Disable 'sloppy focus' (focus-follows-mouse)](#disable-sloppy-focus-focus-follows-mouse)
        - [Disable 'warping'](#disable-warping)

# Themes 
You can switch themes from the `F12` menu. When changing the theme it will ask
you whether you want to persist this. 

If you want to do this manually, add `dopath("themename")` to your
`~/.notion/default-session--0/look.lua`

# Lua scripting 
The notion configuration files are Lua scripts.

## Debugging 
When you 'print' something in a lua script, it will typically be written to
`~/.xsession-errors`. To get your debugging lines to show up immediately
instead of being buffered, do an `io.flush()` after printing.

## Finding windows id's and X properties 
Get a list of all windows with id's: `xwininfo -root -children`

Get the X properties of some window: `xprop -id <id>` or just `xprop` to choose
the window with the mouse

## Snippets 
Snippets of lua code for inspiration and future reference:

Get the first WScreen and resize it:

```lua
screen = notioncore.find_screen_id(0)
mod_xinerama.update_screen(screen, {x=0,y=0,w=1800,h=1000})
```

# Examples 
## Removing keybindings 
You can remove a keybinding with

```lua
kpress("F3", nil)
```

## Mouse behavior 
### Disable 'sloppy focus' (focus-follows-mouse) 
By default, the window under the mouse automatically receives the focus. To
disable this:

```lua
notioncore.set({mousefocus="disabled"})
```

### Disable 'warping' 
By default, when switching the focs to another window through a keybinding, the
mouse pointer is warped to that window.

There's 2 ways to disable this: either simply turn it off:

```lua
notioncore.set{
  warp=false
}
```

Or override the `region_do_warp_alt` hook with an implementation that does
nothing except returning `true`:

```lua
function do_warp(region)
  return true
end
 
notioncore.get_hook('region_do_warp_alt'):add(do_warp)
```

