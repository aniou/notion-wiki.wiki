This site is for tracking the progress of getting the script collection into
better shape.

|Script                     |Status        |Comment                                           |
|---------------------------|--------------|--------------------------------------------------|
|adapt_menus                |Broken        |Uses at least the outdated ioncore.clientwin_list.|
|alt_resize                 |Broken        |Uses old functions that are no longer available.  |
|app                        |**Working**   |Haven't tested the emacs functionality though.    |
|autoprop                   |Untested      ||
|bindsearch                 |Broken        |The cmd field, which is the really interesting one, is missing.|
|bookmarks                  |**Working**   ||
|cfg_dock2                  |Untested      ||
|closeorkill                |Broken        |At least uses functions that no longer exist.|
|collapse                   |**Working**   ||
|ctrl_statusbar             |Partly broken |After startup, the statusbar only displays "?"s until the first refresh. Also the mouse menu behaves somewhat strangely.|
|cwin_sp                    |Broken        |Creates extra-workspace with weirdly behaving scratchpad.|
|document_menus             |Broken        |At least the call to "pairs" fails.|
|enumerate                  |Broken        |Uses removed ioncore.clientwin_list and failing calls to "ioncore.x_get_atom_name".|
|environment_placement_hook |Broken        |Specifying ION_USE_WS doesn't seem to have any effect.  Furthermore the script considerably slows down the start of applications.|
|exec_show                  |**Working**   ||
|float-sb                   |**Working**   ||
|frame_client_menu          |Partly broken |The popup menu works, the query menu doesn't.|
|go_frame_or_desk           |Broken        |Superseded by wrap_workspace_or_screen.|
|goto_by_tag                |**Working**   ||
|goto_multihead             |Broken        |Should be superseded by wrap_workspace_or_screen.|
|heuristics                 |Broken        |Refers to long removed "ionws_placement_method".|
|histcompl                  |Broken        |At least the call to "set_completions" fails.|
|lock_frame                 |**Working**   ||
|min_tabs                   |**Working**   ||
|move_current               |**Working**   ||
|mpd                        |**Working**   ||
|mp                         |??            |What is this supposed to do?|
|named_floating_groupws     |Broken        |The workspace appears in the list of workspaces, but I don't seem to be able to access it in any way. So even if this script happens to work somehow it needs better documentation.|
|named_scratchpad           |**Working**   |Why is the scratchpad created as a WFrame?|
|nest_ws                    |Broken        |Used outdated classes such as WIonWS.|
|net_client_list            |**Working**   ||
|nextact                    |Broken        |Uses at least the outdated ioncore.clientwin_list. Note that the whole script can be replaced by a trivial "notioncore.activity_first():goto()".|
|notifybox                  |Broken        |Doesn't seem to have any effect.|
|nowarp_scratchpad          |**Working**   ||
|panel                      |Untested      ||
|query_url                  |Untested      ||
|rotate_statusbar           |Partly broken |After switching workspaces, the statusbar only displays "?"s until the next rotation.|
|rss_feed_hh                |**Working**   |But would anyone really want to use this?|
|rss_feed                   |**Working**   |Seems to be superseded by rss_feed_hh though.|
|schedule                   |Untested      ||
|send_to_ws                 |**Working**   ||
|show_submap                |**Working**   ||
|simple_bindings            |**Working**   |The setfenv code will need to be fixed in order to work with Lua 5.2 though.|
|stock                      |Untested      ||
|switch_bindings            |**Working**   ||
|tabmenu                    |**Working**   ||
|weather                    |Untested      ||
|wrap_workspace_or_screen   |**Working**   ||
|xinerama_switcher          |Broken        |Superseded by wrap_workspace_or_screen.|
|xkbion                     |Untested      ||
|zoom                       |**Working**   ||


|Script                     |Status        |Comment                                           |
|---------------------------|--------------|--------------------------------------------------|
|statusbar_act              |**Working**   ||
|statusbar_external         |Untested      |Apparently superseded by statusd_exec.||
|statusbar_fname            |**Working**   ||
|statusbar_workspace        |Partly broken |The "workspace_frame" template produces wrong information. Also the reference to "WIonWS" and such in the script indicates that it is outdated.|
|statusbar_wsname           |**Working**   ||


|Script                     |Status        |Comment                                           |
|---------------------------|--------------|--------------------------------------------------|
|statusd_amarok             |Untested      ||
|statusd_apm                |Broken        |Uses old APM technology.|
|statusd_apm2               |Broken        |Uses old APM technology.|
|statusd_batt               |Broken        |Uses old APM technology.|
|statusd_binclock           |**Working**   ||
|statusd_bitcoin            |Untested      ||
|statusd_bsdbatt            |Untested      ||
|statusd_cpufreq            |**Working**   ||
|statusd_cpuspeed           |**Working**   |Subset of statusd_laptopstatus.|
|statusd_cpustat            |**Working**   |I guess ...|
|statusd_df                 |**Working**   ||
|statusd_dgs                |Untested      ||
|statusd_drives             |**Working**   ||
|statusd_exec               |**Working**   ||
|statusd_flashing           |Untested      ||
|statusd_fortune            |**Working**   ||
|statusd_iface              |Partly broken |The implementation has its weaknesses.|
|statusd_inetaddr           |Partly broken |The implementation has its weaknesses.|
|statusd_info               |Broken        |Complains about 'info_CPU_user' being nil. Probably another inconsistency in the output of top.|
|statusd_iwinfo             |Partly broken |The implementation has its weaknesses.|
|statusd_laptopstatus       |**Working**   ||
|statusd_linuxbatt          |Broken        |Uses old /proc/acpi interface.|
|statusd_maildir            |**Working**   ||
|statusd_mcpu               |Broken        |Get "-nan%" as the only output.|
|statusd_meminfo            |**Working**   ||
|statusd_mem                |**Working**   ||
|statusd_moc                |Untested      ||
|statusd_mocmon             |Untested      ||
|statusd_mocp               |Untested      ||
|statusd_mpd                |Untested      ||
|statusd_mpd-socket         |Untested      ||
|statusd_netmon             |**Working**   ||
|statusd_nginfo             |Untested      ||
|statusd_nmaild             |**Working**   |But seems to cause a lot of events in powertop ...|
|statusd_orpheus            |Untested      ||
|statusd_pytone             |Untested      ||
|statusd_sysmon             |Broken        |Causes 100 % CPU load.|
|statusd_ticker             |**Working**   |I think ...|
|statusd_uname              |**Working**   ||
|statusd_uptime             |**Working**   ||
|statusd_volume2            |Broken        |Complains about 'master_level' being nil.|
|statusd_volume             |**Working**   ||
|statusd_weather            |**Working**   |Takes a few seconds after restart to display the information, but seems to work then.|
|statusd_xmms2              |Untested      ||
|statusd_xmmsip             |Untested      ||
|statusd_xmms               |Untested      ||

