# Table of Contents
- [Building](#building)
    - [Compiling with Sun Studio instead of GCC](#compiling-with-sun-studio-instead-of-gcc)
    - [Setting Notion as the default window manager](#setting-notion-as-the-default-window-manager)
        - [GDM (OpenSolaris, OpenIndiana and Solaris 11)](#gdm-opensolaris-openindiana-and-solaris-11)
        - [Solaris 10 and older](#solaris-10-and-older)

# Building
Basically, build as documented on the main [[Development|Building]] page, but
bear in mind:

- use 'gmake' instead of 'make'
- configure in libtu system.mk:
  - HAS_SYSTEM_ASPRINTF=0
- uncomment in notion system.mk:
  - XOPEN_SOURCE=-D__EXTENSIONS__
  - C99_SOURCE=-std=c99 -DCF_HAS_VA_COPY
  - DEFINES += -DCF_SUN_F1X_REMAP
  - PRELOAD_MODULES=1
- If you do not have xmessage installed, either 
  - install it 
  - or edit `config.h` and set 'CF_XMESSAGE' to the alternative you wish to
    use, such as 'dtpad'

## Compiling with Sun Studio instead of GCC 

- configure notion system.mk:
  - CC=/opt/SUNWspro/sunstudio12.1/bin/cc
  - WARN=
- configure various Makefiles:
  - remove "-Wall"
- add to libtu/Makefile:
  - CFLAGS += $(XOPEN_SOURCE) $(C99_SOURCE)

## Setting Notion as the default window manager 

### GDM (OpenSolaris, OpenIndiana and Solaris 11)
To add a gdm entry, you want to make this file:

```
$ cat /usr/share/xsessions/notion.desktop
[Desktop Entry]
Encoding=UTF-8
Name=notion
Comment=This session logs you into Notion
Exec=notion
TryExec=notion
Icon=
Type=Application
```

### Solaris 10 and older
Add the following two lines to .dtprofile in your home directory:

```
SESSIONTYPE=xdm; export SESSIONTYPE
PATH=:/usr/contrib/bin/X11:$PATH:.; export PATH
```

This tells CDE to go looking for an `.xinitrc/.xsession` instead of using the default environment.

Your `.xsession/.xinitrc` should look something like this:

```
#!/bin/sh
 
<some other init stuff that you want/need>
 
# xterm lives here
PATH=$PATH:/usr/X/bin ; export PATH
 
exec /home/you/local/bin/notion
```

Make your `.xsession/.xinitrc` executable:

```
chmod a+x .xsession
```

More info: <http://windowmaker.org/faq.php?chapter=2#44>

