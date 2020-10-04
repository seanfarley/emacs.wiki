```shell
lldb nextstep/Emacs.app/Contents/MacOS/Emacs
(lldb) target create "nextstep/Emacs.app/Contents/MacOS/Emacs"
Current executable set to 'nextstep/Emacs.app/Contents/MacOS/Emacs' (x86_64).
(lldb) env CG_CONTEXT_SHOW_BACKTRACE=1
(lldb) r
Process 21015 launched: '/Users/sean/projects/emacs/nextstep/Emacs.app/Contents/MacOS/Emacs' (x86_64)
2020-10-04 13:22:43.470977-0700 Emacs[21015:701243] MessageTracer: Falling back to default whitelist
2020-10-04 13:22:43.632600-0700 Emacs[21015:701243] SecTaskLoadEntitlements failed error=22 cs_flags=20, pid=21015
2020-10-04 13:22:43.632691-0700 Emacs[21015:701243] SecTaskCopyDebugDescription: Emacs[21015]/0#-1 LF=0
Process 21015 stopped
* thread #1, queue = 'com.apple.main-thread', stop reason = EXC_BAD_ACCESS (code=1, address=0xc0)
    frame #0: 0x000000010044c508 Emacs`ns_clear_under_internal_border(f=0x000000014c088a00) at nsterm.m:3052:33
   3049	        face = FRAME_DEFAULT_FACE (f);
   3050	
   3051	      ns_focus (f, &frame_rect, 1);
-> 3052	      [ns_lookup_indexed_color (NS_FACE_BACKGROUND (face), f) set];
   3053	      for (int i = 0; i < 4 ; i++)
   3054	        {
   3055	          NSDivideRect (frame_rect, &edge_rect, &frame_rect, border_width, edge[i]);
Target 0: (Emacs) stopped.
(lldb) 
```