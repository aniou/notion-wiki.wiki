# Table of Contents
- [Panels](#panels)
    - [mod_statusbar](#mod_statusbar)
    - [fbpanel](#fbpanel)
    - [GNOME Panel](#gnome-panel)
        - [Under GNOME 2](#under-gnome-2)
        - [Under GNOME 3](#under-gnome-3)
    - [xmobar](#xmobar)
    - [dzen2](#dzen2)
- [system trays](#system-trays)
    - [stalonetray](#stalonetray)
- [GIMP](#gimp)
- [MyPaint](#mypaint)
- [Flash/YouTube Fullscreen](#flashyoutube-fullscreen)
- [sudo](#sudo)

This page contains tips that improve the interaction of Notion with some
specific programs. If you are aware of other programs that require a little
tweak to work as desired, please let us know and we will add a corresponding
section.

# Panels
Panels are generally loaded into the 'dock', so you need to load mod_dock.

By default, docked applications will 'overlap' your actual client windows. To
make them claim their space, set the dock mode to 'embedded' in the
`mod_dock.create` parameters, usually found in `cfg_dock.lua`. 

Some panels also contain a systray, some do not.

## mod_statusbar
Basically mod_statusbar is a kind of 'built-in' panel. Instead of using an
embedded mod_dock, use mod_statusbar instead.

Includes a tray.

## fbpanel
fbpanel needs a patch from
<https://sourceforge.net/tracker/?func#detail&aid=3043941&group_id=66031&atid=513125>
to work (otherwise it briefly flashes and then becomes invisible).

Includes a tray.

## GNOME Panel
As far as I know (though I might be wrong), mod_dock only allows one dock. By
default, GNOME Panel introduces 2 panels (one at the top and one at the bottom
of the page).

Includes a tray.

### Under GNOME 2
The top panel can be disabled through gconf-editor. I think it was a matter of
removing it from `/apps/panel/general/toplevel_id_list`, though I don't quite
remember for sure.

### Under GNOME 3
alt-rightclick on the panel and select 'remove this panel'

## xmobar
Works when using the patched version available at <https://github.com/raboof/xmobar> and the '-d' option

## dzen2
<http://sites.google.com/site/gotmor/dzen>

Seems to work well. To make it enter the dock, use '-dock'. Not available in
older versions (e.g. 0.8.5 from Debian)

You can pipe in plain text to just show that, but you can do *much* more,
including colour, graphics, interaction etc.

Does not include a tray

# system trays 
There are a couple of apps that provide only a system tray, which is useful if
you're using a panel that doesn't support systray (or no panel at all).

There's a couple of alternatives to stalonetray (trayion, wmsystray), but those
seem to be mostly dormant.

## stalonetray
You can use stalonetray either with mod_dock or with mod_statusbar. With
mod_dock it should mostly work out-of-the-box.

With mod_statusbar, you may use

```lua
defwinprop{
  class = "stalonetray",
  statusbar = "systray",
}
template = "[ %date || load: %load_1min ] %filler%systray"
```

and start stalonetray with `stalonetray --geometry 10x1+0-0' --icon-gravity SE --background black`

# GIMP
Some people experience problems with the GIMP closing/opening windows, which
makes them change frames. The 'acrobatic' winprop appears to help:

```lua
defwinprop{ 
  class = "Gimp",
  acrobatic = true,
}
```

# MyPaint
MyPaint has some windows marked as 'transient' that should show up as separate windows:

```lua
defwinprop{
  class = "MyPaint",
  transient_mode = "off",
  ignore_net_active_window = true,
}
```

# Flash/YouTube Fullscreen
Older versions of Flash/YouTube used to have all kinds of trouble with
fullscreen. Most of those should be fixed by now. An ugly workaround that was
devised for these problems (see
<http://permalink.gmane.org/gmane.comp.window-managers.ion.general/9106> and
<http://bugs.debian.org/cgi-bin/bugreport.cgi?bug#462690> and the history of this
page) should no longer be needed.

# sudo 
Modern versions of 'sudo' can be configured to require a tty to be run. This is
a security feature. 

When you want to run 'sudo' from a Run: query, either:

- prepend ':' to run the command in a tty (xterm), or
- disable the 'requiretty' option in the sudo configuration

