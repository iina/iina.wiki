Process:               IINA [1842]
Path:                  /Applications/IINA.app/Contents/MacOS/IINA
Identifier:            com.colliderli.iina
Version:               0.0.14.1 (55)
Code Type:             X86-64 (Native)
Parent Process:        ??? [1]
Responsible:           IINA [1842]
User ID:               501

Date/Time:             2018-10-09 23:36:05.331 -0400
OS Version:            Mac OS X 10.14 (18A391)
Report Version:        12
Bridge OS Version:     3.0 (14Y667)
Anonymous UUID:        B00BD0C2-611D-5F3D-FC23-7A2FF4B70DEB


Time Awake Since Boot: 550 seconds

System Integrity Protection: enabled

Crashed Thread:        0  Dispatch queue: com.apple.main-thread

Exception Type:        EXC_CRASH (SIGABRT)
Exception Codes:       0x0000000000000000, 0x0000000000000000
Exception Note:        EXC_CORPSE_NOTIFY

Application Specific Information:
Assertion failed: (self->_mk_tap_port != nil), function -[EventsResponder startMediaKeys]_block_invoke, file ../osdep/macosx_events.m, line 407.
 

Thread 0 Crashed:: Dispatch queue: com.apple.main-thread
0   libsystem_kernel.dylib        	0x00007fff6fedbb86 __pthread_kill + 10
1   libsystem_pthread.dylib       	0x00007fff6ff91c50 pthread_kill + 285
2   libsystem_c.dylib             	0x00007fff6fe451c9 abort + 127
3   libsystem_c.dylib             	0x00007fff6fe0d868 __assert_rtn + 320
4   libmpv.1.25.0.dylib           	0x0000000108b8484b __33-[EventsResponder startMediaKeys]_block_invoke + 155
5   libdispatch.dylib             	0x00007fff6fd4dd4f _dispatch_call_block_and_release + 12
6   libdispatch.dylib             	0x00007fff6fd4edcb _dispatch_client_callout + 8
7   libdispatch.dylib             	0x00007fff6fd59f5f _dispatch_main_queue_callback_4CF + 1125
8   com.apple.CoreFoundation      	0x00007fff42d09147 __CFRUNLOOP_IS_SERVICING_THE_MAIN_DISPATCH_QUEUE__ + 9
9   com.apple.CoreFoundation      	0x00007fff42d08856 __CFRunLoopRun + 2335
10  com.apple.CoreFoundation      	0x00007fff42d07ce4 CFRunLoopRunSpecific + 463
11  com.apple.HIToolbox           	0x00007fff41fa1895 RunCurrentEventLoopInMode + 293
12  com.apple.HIToolbox           	0x00007fff41fa15cb ReceiveNextEventCommon + 618
13  com.apple.HIToolbox           	0x00007fff41fa1348 _BlockUntilNextEventMatchingListInModeWithFilter + 64
14  com.apple.AppKit              	0x00007fff4025e95b _DPSNextEvent + 997
15  com.apple.AppKit              	0x00007fff4025d6fa -[NSApplication(NSEvent) _nextEventMatchingEventMask:untilDate:inMode:dequeue:] + 1362
16  com.apple.AppKit              	0x00007fff4025775d -[NSApplication run] + 699
17  com.apple.AppKit              	0x00007fff40246e97 NSApplicationMain + 780
18  com.colliderli.iina           	0x0000000106cd8299 main + 9
19  libdyld.dylib                 	0x00007fff6fd9d085 start + 1

Thread 1:: Dispatch queue: IINAPlayerCoreTask
0   libsystem_kernel.dylib        	0x00007fff6fed8b7a getattrlistbulk + 10
1   com.apple.CoreServicesInternal	0x00007fff5775ad8e NextEntryFromParent + 86
2   com.apple.CoreServicesInternal	0x00007fff5775ac6e DirEnumRead + 504
3   com.apple.CoreServicesInternal	0x00007fff5775aa13 _GetDirectoryURLs(_CFURLEnumerator*) + 1356
4   com.apple.CoreServicesInternal	0x00007fff5775926f _URLEnumeratorGetNextURL + 170
5   com.apple.Foundation          	0x00007fff450918ac -[NSFileManager contentsOfDirectoryAtURL:includingPropertiesForKeys:options:error:] + 328
6   com.colliderli.iina           	0x0000000106d3cefb AutoFileMatcher.getAllPossibleSubs() + 3419
7   com.colliderli.iina           	0x0000000106d44911 AutoFileMatcher.startMatching() + 481
8   com.colliderli.iina           	0x0000000106e3126d specialized closure #1 in PlayerCore.fileStarted() + 109
9   com.colliderli.iina           	0x0000000106e331c0 partial apply for closure #1 in PlayerCore.fileStarted() + 96
10  com.colliderli.iina           	0x0000000106e3c470 thunk for @callee_owned () -> () + 32
11  libdispatch.dylib             	0x00007fff6fd4dd4f _dispatch_call_block_and_release + 12
12  libdispatch.dylib             	0x00007fff6fd4edcb _dispatch_client_callout + 8
13  libdispatch.dylib             	0x00007fff6fd55120 _dispatch_lane_serial_drain + 618
14  libdispatch.dylib             	0x00007fff6fd55bd8 _dispatch_lane_invoke + 388
15  libdispatch.dylib             	0x00007fff6fd5e084 _dispatch_workloop_worker_thread + 603
16  libsystem_pthread.dylib       	0x00007fff6ff8e61c _pthread_wqthread + 409
17  libsystem_pthread.dylib       	0x00007fff6ff8e415 start_wqthread + 13

Thread 2:
0   libsystem_pthread.dylib       	0x00007fff6ff8e408 start_wqthread + 0
1   ???                           	0x0000000054485244 0 + 1414025796

Thread 3:
0   libsystem_pthread.dylib       	0x00007fff6ff8e408 start_wqthread + 0
1   ???                           	0x0000000054485244 0 + 1414025796

Thread 4:
0   libsystem_pthread.dylib       	0x00007fff6ff8e408 start_wqthread + 0
1   ???                           	0x0000000054485244 0 + 1414025796

Thread 5:
0   libsystem_pthread.dylib       	0x00007fff6ff8e408 start_wqthread + 0
1   ???                           	0x0000000054485244 0 + 1414025796

Thread 6:
0   libsystem_pthread.dylib       	0x00007fff6ff8e408 start_wqthread + 0
1   ???                           	0x0000000054485244 0 + 1414025796

Thread 7:
0   libsystem_pthread.dylib       	0x00007fff6ff8e408 start_wqthread + 0
1   ???                           	0x0000000054485244 0 + 1414025796

Thread 8:
0   libsystem_pthread.dylib       	0x00007fff6ff8e408 start_wqthread + 0
1   ???                           	0x0000000054485244 0 + 1414025796

Thread 9:
0   libsystem_pthread.dylib       	0x00007fff6ff8e408 start_wqthread + 0
1   ???                           	0x0000000054485244 0 + 1414025796

Thread 10:
0   libsystem_pthread.dylib       	0x00007fff6ff8e408 start_wqthread + 0
1   ???                           	0x0000000054485244 0 + 1414025796

Thread 11:
0   libsystem_pthread.dylib       	0x00007fff6ff8e408 start_wqthread + 0
1   ???                           	0x000000da000186a0 0 + 936302970528

Thread 12:
0   libsystem_pthread.dylib       	0x00007fff6ff8e408 start_wqthread + 0
1   ???                           	0x0000000054485244 0 + 1414025796

Thread 13:
0   libsystem_pthread.dylib       	0x00007fff6ff8e408 start_wqthread + 0
1   ???                           	0x0000000054485244 0 + 1414025796

Thread 14:
0   libsystem_pthread.dylib       	0x00007fff6ff8e408 start_wqthread + 0
1   ???                           	0x0001000500010004 0 + 281496451612676

Thread 15:
0   libsystem_pthread.dylib       	0x00007fff6ff8e408 start_wqthread + 0
1   ???                           	0x0000000000001403 0 + 5123

Thread 16:: com.apple.NSEventThread
0   libsystem_kernel.dylib        	0x00007fff6fed5c2a mach_msg_trap + 10
1   libsystem_kernel.dylib        	0x00007fff6fed6174 mach_msg + 60
2   com.apple.CoreFoundation      	0x00007fff42d0905e __CFRunLoopServiceMachPort + 337
3   com.apple.CoreFoundation      	0x00007fff42d085ad __CFRunLoopRun + 1654
4   com.apple.CoreFoundation      	0x00007fff42d07ce4 CFRunLoopRunSpecific + 463
5   com.apple.AppKit              	0x00007fff40267581 _NSEventThread + 160
6   libsystem_pthread.dylib       	0x00007fff6ff8f33d _pthread_body + 126
7   libsystem_pthread.dylib       	0x00007fff6ff922a7 _pthread_start + 70
8   libsystem_pthread.dylib       	0x00007fff6ff8e425 thread_start + 13

Thread 17:: mpv/mpv core
0   libsystem_kernel.dylib        	0x00007fff6fed91b2 __psynch_cvwait + 10
1   libsystem_pthread.dylib       	0x00007fff6ff925cb _pthread_cond_wait + 724
2   libmpv.1.25.0.dylib           	0x0000000108aecd0f mp_dispatch_queue_process + 511
3   libmpv.1.25.0.dylib           	0x0000000108b212f6 mp_wait_events + 70
4   libmpv.1.25.0.dylib           	0x0000000108b23b86 mp_idle + 86
5   libmpv.1.25.0.dylib           	0x0000000108b17138 mp_play_files + 1496
6   libmpv.1.25.0.dylib           	0x0000000108b02480 core_thread + 144
7   libsystem_pthread.dylib       	0x00007fff6ff8f33d _pthread_body + 126
8   libsystem_pthread.dylib       	0x00007fff6ff922a7 _pthread_start + 70
9   libsystem_pthread.dylib       	0x00007fff6ff8e425 thread_start + 13

Thread 18:: mpv/lua script (ytdl_hook)
0   libsystem_kernel.dylib        	0x00007fff6fed91b2 __psynch_cvwait + 10
1   libsystem_pthread.dylib       	0x00007fff6ff925cb _pthread_cond_wait + 724
2   libmpv.1.25.0.dylib           	0x0000000108b01f4f wait_wakeup + 95
3   libmpv.1.25.0.dylib           	0x0000000108b026bd mpv_wait_event + 461
4   libmpv.1.25.0.dylib           	0x0000000108b1cc76 script_wait_event + 102
5   liblua.5.2.dylib              	0x0000000109a216bd luaD_precall + 634
6   liblua.5.2.dylib              	0x0000000109a2caf2 luaV_execute + 4758
7   liblua.5.2.dylib              	0x0000000109a218bc luaD_call + 71
8   liblua.5.2.dylib              	0x0000000109a1e25d lua_callk + 75
9   libmpv.1.25.0.dylib           	0x0000000108b1c89a load_scripts + 298
10  liblua.5.2.dylib              	0x0000000109a216bd luaD_precall + 634
11  liblua.5.2.dylib              	0x0000000109a218b0 luaD_call + 59
12  liblua.5.2.dylib              	0x0000000109a21166 luaD_rawrunprotected + 85
13  liblua.5.2.dylib              	0x0000000109a21cb3 luaD_pcall + 51
14  liblua.5.2.dylib              	0x0000000109a1e2f4 lua_pcallk + 122
15  libmpv.1.25.0.dylib           	0x0000000108b1c37e run_lua + 1582
16  liblua.5.2.dylib              	0x0000000109a216bd luaD_precall + 634
17  liblua.5.2.dylib              	0x0000000109a218b0 luaD_call + 59
18  liblua.5.2.dylib              	0x0000000109a21166 luaD_rawrunprotected + 85
19  liblua.5.2.dylib              	0x0000000109a21cb3 luaD_pcall + 51
20  liblua.5.2.dylib              	0x0000000109a1e2f4 lua_pcallk + 122
21  libmpv.1.25.0.dylib           	0x0000000108b1bcb4 load_lua + 180
22  libmpv.1.25.0.dylib           	0x0000000108b2509d script_thread + 125
23  libsystem_pthread.dylib       	0x00007fff6ff8f33d _pthread_body + 126
24  libsystem_pthread.dylib       	0x00007fff6ff922a7 _pthread_start + 70
25  libsystem_pthread.dylib       	0x00007fff6ff8e425 thread_start + 13

Thread 19:
0   libsystem_kernel.dylib        	0x00007fff6fed78a6 read + 10
1   libmpv.1.25.0.dylib           	0x0000000108b32af4 fill_buffer + 148
2   libmpv.1.25.0.dylib           	0x0000000108b2c629 stream_read_unbuffered + 73
3   libmpv.1.25.0.dylib           	0x0000000108b2c92a stream_peek + 154
4   libmpv.1.25.0.dylib           	0x0000000108acd5e6 open_given_type + 1366
5   libmpv.1.25.0.dylib           	0x0000000108acd001 demux_open + 529
6   libmpv.1.25.0.dylib           	0x0000000108acd9be demux_open_url + 110
7   libmpv.1.25.0.dylib           	0x0000000108b1875f open_demux_thread + 143
8   libsystem_pthread.dylib       	0x00007fff6ff8f33d _pthread_body + 126
9   libsystem_pthread.dylib       	0x00007fff6ff922a7 _pthread_start + 70
10  libsystem_pthread.dylib       	0x00007fff6ff8e425 thread_start + 13

Thread 0 crashed with X86 Thread State (64-bit):
  rax: 0x0000000000000000  rbx: 0x00000001103b05c0  rcx: 0x00007ffee8f2c3e8  rdx: 0x0000000000000000
  rdi: 0x0000000000000307  rsi: 0x0000000000000006  rbp: 0x00007ffee8f2c420  rsp: 0x00007ffee8f2c3e8
   r8: 0x0000000000000197   r9: 0xcccccccccccccccd  r10: 0x0000000000000000  r11: 0x0000000000000206
  r12: 0x0000000000000307  r13: 0x000000011087f000  r14: 0x0000000000000006  r15: 0x000000000000002d
  rip: 0x00007fff6fedbb86  rfl: 0x0000000000000206  cr2: 0x00007f90c5afdc08
  
Logical CPU:     0
Error Code:      0x020001cd
Trap Number:     133


Binary Images:
       0x106cd2000 -        0x106eabfff +com.colliderli.iina (0.0.14.1 - 55) <A3AD8DE0-1462-3F33-9996-3D87EE3208AC> /Applications/IINA.app/Contents/MacOS/IINA
       0x107107000 -        0x107119fff +org.cocoapods.AEXML (4.1.0 - 1) <9B752A63-A927-35B2-B194-7CD09D52F6AC> /Applications/IINA.app/Contents/Frameworks/AEXML.framework/Versions/A/AEXML
       0x10713a000 -        0x107144fff +org.cocoapods.Gzip (4.0.0 - 1) <C506CEC4-F129-3B98-ACBC-D0D35F6013C7> /Applications/IINA.app/Contents/Frameworks/Gzip.framework/Versions/A/Gzip
       0x10715b000 -        0x107194fff +org.cocoapods.Just (0.6.0 - 1) <4D4E4A99-E30F-3C91-A854-66351891DFC2> /Applications/IINA.app/Contents/Frameworks/Just.framework/Versions/A/Just
       0x1071e3000 -        0x1071ebfff +org.cocoapods.MASPreferences (1.3.0 - 1) <1F7D3217-66D5-3305-BFDF-81DA6179ED30> /Applications/IINA.app/Contents/Frameworks/MASPreferences.framework/Versions/A/MASPreferences
       0x1071ff000 -        0x107282ff7 +org.cocoapods.Mustache (2.0.0 - 1) <E70EE996-187F-36D7-93B9-9A7A7E63BFFB> /Applications/IINA.app/Contents/Frameworks/Mustache.framework/Versions/A/Mustache
       0x1072f2000 -        0x10734ffff +org.cocoapods.PromiseKit (4.4.0 - 1) <C537071E-2084-3300-8E6F-AE00355E49D3> /Applications/IINA.app/Contents/Frameworks/PromiseKit.framework/Versions/A/PromiseKit
       0x1073e0000 -        0x107422fff +org.sparkle-project.Sparkle (1.18.1 21-g558cfd21 - 1.18.1) <495F83DE-8BE7-3CB9-B2D3-4447FDAC2033> /Applications/IINA.app/Contents/Frameworks/Sparkle.framework/Versions/A/Sparkle
       0x107465000 -        0x107f8fff7 +libavcodec.57.107.100.dylib (0) <DFBAD5B3-0AA9-32AB-9C71-16D505194FB7> /Applications/IINA.app/Contents/Frameworks/libavcodec.57.107.100.dylib
       0x108647000 -        0x108655fff +libavdevice.57.10.100.dylib (0) <870BD675-D522-36F3-B226-6B2A9B1196D6> /Applications/IINA.app/Contents/Frameworks/libavdevice.57.10.100.dylib
       0x108660000 -        0x1087d0fef +libavfilter.6.107.100.dylib (0) <07F46894-80CD-3B87-BA19-26B86E0D7048> /Applications/IINA.app/Contents/Frameworks/libavfilter.6.107.100.dylib
       0x108848000 -        0x1089bbfff +libavformat.57.83.100.dylib (0) <B60987C7-4697-3437-B51B-5FFE13142B5B> /Applications/IINA.app/Contents/Frameworks/libavformat.57.83.100.dylib
       0x108a08000 -        0x108a25fff +libavresample.3.7.0.dylib (0) <270A5E9E-1A2F-3428-9667-1A7A0C962E43> /Applications/IINA.app/Contents/Frameworks/libavresample.3.7.0.dylib
       0x108a2c000 -        0x108a71fff +libavutil.55.78.100.dylib (0) <725415C2-65A4-31E1-A8A5-E89FF7884E66> /Applications/IINA.app/Contents/Frameworks/libavutil.55.78.100.dylib
       0x108a9e000 -        0x108d49ff3 +libmpv.1.25.0.dylib (0) <BDE49E7F-968A-3582-9F9E-133383705CCD> /Applications/IINA.app/Contents/Frameworks/libmpv.1.25.0.dylib
       0x108e0e000 -        0x108e28fef +libswresample.2.9.100.dylib (0) <FD595B61-6DBA-310F-BDA0-51158F62B76F> /Applications/IINA.app/Contents/Frameworks/libswresample.2.9.100.dylib
       0x108e30000 -        0x108ea1fff +libswscale.4.8.100.dylib (0) <62D25293-EC2E-3772-8AB4-A0B2BADFE3DA> /Applications/IINA.app/Contents/Frameworks/libswscale.4.8.100.dylib
       0x108eb9000 -        0x108ec9ff7 +libswiftAppKit.dylib (4.0 - 900.0.65.2) <B5421088-4379-359D-B951-28A8A94F2CE9> /Applications/IINA.app/Contents/Frameworks/libswiftAppKit.dylib
       0x108ee1000 -        0x1092a2ff7 +libswiftCore.dylib (4.0 - 900.0.65.2) <71F681C6-2F90-35B4-848E-A2773EDB39EA> /Applications/IINA.app/Contents/Frameworks/libswiftCore.dylib
       0x1095d8000 -        0x1095e2ff7 +libswiftCoreData.dylib (4.0 - 900.0.65.2) <566D7BE5-195F-3257-9BED-90B87596E810> /Applications/IINA.app/Contents/Frameworks/libswiftCoreData.dylib
       0x1095f5000 -        0x1095f8ff7 +libswiftCoreFoundation.dylib (4.0 - 900.0.65.2) <AC7DDBFA-B727-307D-AE9F-4B7E1B37210B> /Applications/IINA.app/Contents/Frameworks/libswiftCoreFoundation.dylib
       0x1095fe000 -        0x10960eff7 +libswiftCoreGraphics.dylib (4.0 - 900.0.65.2) <80FC4D05-3C6B-367C-A7A7-E4CA5B0DAE19> /Applications/IINA.app/Contents/Frameworks/libswiftCoreGraphics.dylib
       0x109627000 -        0x10962cffe +libswiftCoreImage.dylib (4.0 - 900.0.65.2) <A3BC4B59-F440-3DEC-9915-F947791C2139> /Applications/IINA.app/Contents/Frameworks/libswiftCoreImage.dylib
       0x109638000 -        0x10963efff +libswiftDarwin.dylib (4.0 - 900.0.65.2) <DDE1D11D-30BE-3783-A5E6-6217E392CC7B> /Applications/IINA.app/Contents/Frameworks/libswiftDarwin.dylib
       0x10964d000 -        0x109668ff7 +libswiftDispatch.dylib (4.0 - 900.0.65.2) <AED3AB7A-BBDF-3F65-BD0B-E5C33027F2BE> /Applications/IINA.app/Contents/Frameworks/libswiftDispatch.dylib
       0x10969d000 -        0x109812ff7 +libswiftFoundation.dylib (4.0 - 900.0.65.2) <DD5BBA36-9FC4-3EAE-8F67-75DF60590C39> /Applications/IINA.app/Contents/Frameworks/libswiftFoundation.dylib
       0x109954000 -        0x109957ff7 +libswiftIOKit.dylib (4.0 - 900.0.65.2) <0A6A0CCE-A8EA-3BA3-95BA-5B5AFD940902> /Applications/IINA.app/Contents/Frameworks/libswiftIOKit.dylib
       0x10995f000 -        0x109967fff +libswiftMetal.dylib (4.0 - 900.0.65.2) <29940CA5-B761-366A-B24E-8452AFD85CD6> /Applications/IINA.app/Contents/Frameworks/libswiftMetal.dylib
       0x109976000 -        0x10997cfff +libswiftObjectiveC.dylib (4.0 - 900.0.65.2) <03BA872C-82DC-3C81-964D-A3B13B0ED8A2> /Applications/IINA.app/Contents/Frameworks/libswiftObjectiveC.dylib
       0x109986000 -        0x10998dfff +libswiftQuartzCore.dylib (4.0 - 900.0.65.2) <6A2756C3-014F-375B-80BE-7A83B9885BC6> /Applications/IINA.app/Contents/Frameworks/libswiftQuartzCore.dylib
       0x109999000 -        0x10999cfff +libswiftXPC.dylib (4.0 - 900.0.65.2) <71AE07A5-2D46-3846-9CA2-243E5019E571> /Applications/IINA.app/Contents/Frameworks/libswiftXPC.dylib
       0x1099a8000 -        0x1099adff7 +libswiftos.dylib (4.0 - 900.0.65.2) <10876F6C-3290-3B78-BB19-D79621E32631> /Applications/IINA.app/Contents/Frameworks/libswiftos.dylib
       0x1099b7000 -        0x1099d6ff7 +libpostproc.54.7.100.dylib (0) <A2EB0E60-3A12-3172-A70B-E8A5DEB820CB> /Applications/IINA.app/Contents/Frameworks/libpostproc.54.7.100.dylib
       0x1099df000 -        0x109a06fff +libass.9.dylib (0) <7436EA0F-E4AF-324F-8BBB-6DB365FCB0CA> /Applications/IINA.app/Contents/Frameworks/libass.9.dylib
       0x109a1c000 -        0x109a39fff +liblua.5.2.dylib (0) <998DEC05-E9C0-3944-B570-06BABFA0CB85> /Applications/IINA.app/Contents/Frameworks/liblua.5.2.dylib
       0x109a4a000 -        0x109a80ffb +liblcms2.2.dylib (0) <AE187114-D0B1-30A5-9C36-8FA1D3CC59BA> /Applications/IINA.app/Contents/Frameworks/liblcms2.2.dylib
       0x109a9a000 -        0x109ad0ff7 +libbluray.2.dylib (0) <DFEC0B3C-6E7F-3BC0-B822-6E6238E6D96A> /Applications/IINA.app/Contents/Frameworks/libbluray.2.dylib
       0x109ade000 -        0x109b0afff +libjpeg.9.dylib (0) <D147B93B-E3DB-3188-80CC-FC25BB8EFE93> /Applications/IINA.app/Contents/Frameworks/libjpeg.9.dylib
       0x109b15000 -        0x109b22ff7 +libdvdnav.4.dylib (0) <B9049C0C-98AC-327D-93EB-BEC43BF5926C> /Applications/IINA.app/Contents/Frameworks/libdvdnav.4.dylib
       0x109b2a000 -        0x109b40ff3 +libdvdread.4.dylib (0) <8E6B3BF6-17F5-3562-BC46-27DAB28F456E> /Applications/IINA.app/Contents/Frameworks/libdvdread.4.dylib
       0x109b4b000 -        0x109b67ff3 +libuchardet.0.dylib (0) <A0736BFF-730C-328A-93E0-45476743BDAE> /Applications/IINA.app/Contents/Frameworks/libuchardet.0.dylib
       0x109b72000 -        0x109b86ff3 +libfribidi.0.dylib (0) <3986B067-3CCB-360A-9AC0-4A71AC11BA45> /Applications/IINA.app/Contents/Frameworks/libfribidi.0.dylib
       0x109b8c000 -        0x109c55ff3 +libglib-2.0.0.dylib (0) <85344FD8-5AD6-35DB-A5B7-09DBE35F43C6> /Applications/IINA.app/Contents/Frameworks/libglib-2.0.0.dylib
       0x109c83000 -        0x109c8bff7 +libintl.8.dylib (0) <73C4B107-0885-3852-9523-25EB7692971D> /Applications/IINA.app/Contents/Frameworks/libintl.8.dylib
       0x109c98000 -        0x109cc6ffb +libfontconfig.1.dylib (0) <C8B5231E-D3D4-3190-9F61-C161DEAE9956> /Applications/IINA.app/Contents/Frameworks/libfontconfig.1.dylib
       0x109cdf000 -        0x109d57ffb +libfreetype.6.dylib (0) <E175D5A9-C311-3C64-A78A-BF7F92B07DB0> /Applications/IINA.app/Contents/Frameworks/libfreetype.6.dylib
       0x109d7a000 -        0x109e04ffb +libharfbuzz.0.dylib (0) <EFA0D6AC-0BF9-3026-ADD3-BF95DA8C0CD2> /Applications/IINA.app/Contents/Frameworks/libharfbuzz.0.dylib
       0x109e24000 -        0x109e86ffb +libpcre.1.dylib (0) <EF382292-BA73-3D40-AEAD-4433EE588E34> /Applications/IINA.app/Contents/Frameworks/libpcre.1.dylib
       0x109e93000 -        0x109eb6ffb +libpng16.16.dylib (0) <C6F3B3EF-B044-38D4-B975-13935E13347F> /Applications/IINA.app/Contents/Frameworks/libpng16.16.dylib
       0x109ec8000 -        0x109ee3fff +libgraphite2.3.dylib (0) <762D0E6C-9448-367E-9900-C0BC97CBBA91> /Applications/IINA.app/Contents/Frameworks/libgraphite2.3.dylib
       0x109ef2000 -        0x109ef8ff3 +libdvdcss.2.dylib (0) <96215B25-2023-39F8-A510-2D031CD35FF9> /Applications/IINA.app/Contents/Frameworks/libdvdcss.2.dylib
       0x10df55000 -        0x10df58047  libobjc-trampolines.dylib (750) <B81473FA-927B-3852-BC34-66E66AAE24F4> /usr/lib/libobjc-trampolines.dylib
       0x10f575000 -        0x10f63eff7  com.apple.AMDRadeonX4000GLDriver (2.0.36 - 2.0.0) <0A445D3B-E2FC-3808-AB69-0AF62ED70D14> /System/Library/Extensions/AMDRadeonX4000GLDriver.bundle/Contents/MacOS/AMDRadeonX4000GLDriver
       0x1102fa000 -        0x1103786a7  dyld (625.13) <D6387150-2FB8-3066-868D-72E1B1C43982> /usr/lib/dyld
    0x7fff37e88000 -     0x7fff37fd3ff7  com.apple.AMDMTLBronzeDriver (2.0.36 - 2.0.0) <39929A89-44C7-3534-B6A4-AA31B027414A> /System/Library/Extensions/AMDMTLBronzeDriver.bundle/Contents/MacOS/AMDMTLBronzeDriver
    0x7fff37fd4000 -     0x7fff3874bff7  ATIRadeonX4000SCLib.dylib (2.0.36) <C19893B6-EE0A-3A4D-BF3F-5B1221942109> /System/Library/Extensions/AMDRadeonX4000GLDriver.bundle/Contents/MacOS/ATIRadeonX4000SCLib.dylib
    0x7fff3b4d4000 -     0x7fff3c2b4fff  com.apple.driver.AppleIntelSKLGraphicsGLDriver (12.0.34 - 12.0.0) <67A0E7B7-1212-3BF3-9FF5-CF11221FD6A6> /System/Library/Extensions/AppleIntelSKLGraphicsGLDriver.bundle/Contents/MacOS/AppleIntelSKLGraphicsGLDriver
    0x7fff3c2b5000 -     0x7fff3c53dff7  com.apple.driver.AppleIntelSKLGraphicsMTLDriver (12.0.34 - 12.0.0) <89DD88F0-9AA4-3A37-88FB-E542BB56B417> /System/Library/Extensions/AppleIntelSKLGraphicsMTLDriver.bundle/Contents/MacOS/AppleIntelSKLGraphicsMTLDriver
    0x7fff3ec34000 -     0x7fff3ee22ff3  com.apple.avfoundation (2.0 - 1540.118.2) <1EE74E35-F16B-3034-AEA5-723198E519F8> /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
    0x7fff3ee23000 -     0x7fff3eef1ff7  com.apple.audio.AVFAudio (1.0 - ???) <727A6D92-D1F2-3179-80D3-51F1481F5A87> /System/Library/Frameworks/AVFoundation.framework/Versions/A/Frameworks/AVFAudio.framework/Versions/A/AVFAudio
    0x7fff3efff000 -     0x7fff3effffff  com.apple.Accelerate (1.11 - Accelerate 1.11) <2C602CED-72CA-37C2-BDF5-31697FC9100B> /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate
    0x7fff3f000000 -     0x7fff3f016fe3  libCGInterfaces.dylib (506.19) <6455899E-BAC7-34D1-802B-FFE19A2337E2> /System/Library/Frameworks/Accelerate.framework/Versions/A/Frameworks/vImage.framework/Versions/A/Libraries/libCGInterfaces.dylib
    0x7fff3f017000 -     0x7fff3f6b7fe3  com.apple.vImage (8.1 - ???) <65912AFB-D4C1-3494-AE97-DDFDAF3BE1EB> /System/Library/Frameworks/Accelerate.framework/Versions/A/Frameworks/vImage.framework/Versions/A/vImage
    0x7fff3f6b8000 -     0x7fff3f92ffd7  libBLAS.dylib (1243.200.4) <76710990-AE2B-300E-88BB-797ABAD74956> /System/Library/Frameworks/Accelerate.framework/Versions/A/Frameworks/vecLib.framework/Versions/A/libBLAS.dylib
    0x7fff3f930000 -     0x7fff3f9a2fe7  libBNNS.dylib (38.200.5) <5F3A4021-8FF8-30E8-B84A-AA2BD70F4151> /System/Library/Frameworks/Accelerate.framework/Versions/A/Frameworks/vecLib.framework/Versions/A/libBNNS.dylib
    0x7fff3f9a3000 -     0x7fff3fd49fff  libLAPACK.dylib (1243.200.4) <45722A8A-5788-3C4C-ADD9-1812763FA635> /System/Library/Frameworks/Accelerate.framework/Versions/A/Frameworks/vecLib.framework/Versions/A/libLAPACK.dylib
    0x7fff3fd4a000 -     0x7fff3fd5fffb  libLinearAlgebra.dylib (1243.200.4) <E923DA33-B142-3A73-A80A-642878D19099> /System/Library/Frameworks/Accelerate.framework/Versions/A/Frameworks/vecLib.framework/Versions/A/libLinearAlgebra.dylib
    0x7fff3fd60000 -     0x7fff3fd65ff3  libQuadrature.dylib (3.200.2) <6FFAC142-415D-3AF0-BC09-336302F11934> /System/Library/Frameworks/Accelerate.framework/Versions/A/Frameworks/vecLib.framework/Versions/A/libQuadrature.dylib
    0x7fff3fd66000 -     0x7fff3fde3ffb  libSparse.dylib (79.200.5) <0D7E71A4-10D2-3979-B386-D2426ADAF6D7> /System/Library/Frameworks/Accelerate.framework/Versions/A/Frameworks/vecLib.framework/Versions/A/libSparse.dylib
    0x7fff3fde4000 -     0x7fff3fdf7ffb  libSparseBLAS.dylib (1243.200.4) <00D6FC17-B739-3259-90A4-92AC8BBE03D6> /System/Library/Frameworks/Accelerate.framework/Versions/A/Frameworks/vecLib.framework/Versions/A/libSparseBLAS.dylib
    0x7fff3fdf8000 -     0x7fff3ffdcff3  libvDSP.dylib (671.201.1) <716585BD-04D7-30A9-B315-689184275E38> /System/Library/Frameworks/Accelerate.framework/Versions/A/Frameworks/vecLib.framework/Versions/A/libvDSP.dylib
    0x7fff3ffdd000 -     0x7fff40092ff3  libvMisc.dylib (671.201.1) <EDA66C06-A11F-3EE5-96D5-B20893448899> /System/Library/Frameworks/Accelerate.framework/Versions/A/Frameworks/vecLib.framework/Versions/A/libvMisc.dylib
    0x7fff40093000 -     0x7fff40093fff  com.apple.Accelerate.vecLib (3.11 - vecLib 3.11) <DADD83A2-550F-3570-8D71-16614C6A4CE0> /System/Library/Frameworks/Accelerate.framework/Versions/A/Frameworks/vecLib.framework/Versions/A/vecLib
    0x7fff40244000 -     0x7fff41063ff3  com.apple.AppKit (6.9 - 1671) <E1B2CAF1-9231-3B3D-BD9E-B770FE87F407> /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
    0x7fff410b5000 -     0x7fff410b5fff  com.apple.ApplicationServices (50.1 - 50.1) <1B71604B-9AC5-3A2F-8CB7-0EFA34A20F12> /System/Library/Frameworks/ApplicationServices.framework/Versions/A/ApplicationServices
    0x7fff410b6000 -     0x7fff41121ff7  com.apple.ApplicationServices.ATS (377 - 453.11) <7599E619-EE21-3EB7-875B-AE3B8D3E13BB> /System/Library/Frameworks/ApplicationServices.framework/Versions/A/Frameworks/ATS.framework/Versions/A/ATS
    0x7fff411ba000 -     0x7fff412d9fff  libFontParser.dylib (228.6) <E800074F-62CF-340A-A5A7-B8BE5B560045> /System/Library/Frameworks/ApplicationServices.framework/Versions/A/Frameworks/ATS.framework/Versions/A/Resources/libFontParser.dylib
    0x7fff412da000 -     0x7fff41325fff  libFontRegistry.dylib (228.12) <480D472D-C8FB-321D-86EC-2EA6927A97AD> /System/Library/Frameworks/ApplicationServices.framework/Versions/A/Frameworks/ATS.framework/Versions/A/Resources/libFontRegistry.dylib
    0x7fff41384000 -     0x7fff413b7ff7  libTrueTypeScaler.dylib (228.6) <D23BFDE4-8664-335A-B43B-A13A8EF29E40> /System/Library/Frameworks/ApplicationServices.framework/Versions/A/Frameworks/ATS.framework/Versions/A/Resources/libTrueTypeScaler.dylib
    0x7fff41421000 -     0x7fff41425ff3  com.apple.ColorSyncLegacy (4.13.0 - 1) <90641B6B-D07B-3577-B594-965825544B60> /System/Library/Frameworks/ApplicationServices.framework/Versions/A/Frameworks/ColorSyncLegacy.framework/Versions/A/ColorSyncLegacy
    0x7fff414c2000 -     0x7fff41514ff3  com.apple.HIServices (1.22 - 627.14.2) <01F309D6-32E7-3C4F-A38B-8206EE3076CC> /System/Library/Frameworks/ApplicationServices.framework/Versions/A/Frameworks/HIServices.framework/Versions/A/HIServices
    0x7fff41515000 -     0x7fff41523ff3  com.apple.LangAnalysis (1.7.0 - 1.7.0) <67BC5855-B7A3-39E6-B5DD-52B287EB1532> /System/Library/Frameworks/ApplicationServices.framework/Versions/A/Frameworks/LangAnalysis.framework/Versions/A/LangAnalysis
    0x7fff41524000 -     0x7fff41570fff  com.apple.print.framework.PrintCore (14.0 - 503.7) <C13BC56A-65F4-35B1-9E33-51FE6F3B06FD> /System/Library/Frameworks/ApplicationServices.framework/Versions/A/Frameworks/PrintCore.framework/Versions/A/PrintCore
    0x7fff41571000 -     0x7fff415acff7  com.apple.QD (3.12 - 407.2) <94A30038-C545-327A-B1C0-E19C79D62BAB> /System/Library/Frameworks/ApplicationServices.framework/Versions/A/Frameworks/QD.framework/Versions/A/QD
    0x7fff415ad000 -     0x7fff415b9ff7  com.apple.speech.synthesis.framework (8.0.15 - 8.0.15) <A96C744B-B1AD-32E3-BA72-7A221684BE3F> /System/Library/Frameworks/ApplicationServices.framework/Versions/A/Frameworks/SpeechSynthesis.framework/Versions/A/SpeechSynthesis
    0x7fff415ba000 -     0x7fff41856ff7  com.apple.audio.toolbox.AudioToolbox (1.14 - 1.14) <89D2529D-CF36-3081-A700-70892F888718> /System/Library/Frameworks/AudioToolbox.framework/Versions/A/AudioToolbox
    0x7fff41858000 -     0x7fff41858fff  com.apple.audio.units.AudioUnit (1.14 - 1.14) <8B9A5ADB-E62C-3838-BB5E-AF20CAE449CC> /System/Library/Frameworks/AudioUnit.framework/Versions/A/AudioUnit
    0x7fff41bbc000 -     0x7fff41f7dff7  com.apple.CFNetwork (974.1 - 974.1) <ACC604FA-5D40-34CE-9206-8091010306B7> /System/Library/Frameworks/CFNetwork.framework/Versions/A/CFNetwork
    0x7fff41f92000 -     0x7fff41f92fff  com.apple.Carbon (158 - 158) <DAF95685-B793-34EB-96EA-3E292A9E3378> /System/Library/Frameworks/Carbon.framework/Versions/A/Carbon
    0x7fff41f93000 -     0x7fff41f96ffb  com.apple.CommonPanels (1.2.6 - 98) <F1E1C47B-FD1A-30A4-B41B-87BD8B178B56> /System/Library/Frameworks/Carbon.framework/Versions/A/Frameworks/CommonPanels.framework/Versions/A/CommonPanels
    0x7fff41f97000 -     0x7fff4229eff7  com.apple.HIToolbox (2.1.1 - 916.32) <B2ED8B1C-FC3E-3FA0-8F6D-E7A448E6FAA7> /System/Library/Frameworks/Carbon.framework/Versions/A/Frameworks/HIToolbox.framework/Versions/A/HIToolbox
    0x7fff4229f000 -     0x7fff422a2ffb  com.apple.help (1.3.8 - 66) <4392A63F-9B58-3248-BF73-B46AD3744E6E> /System/Library/Frameworks/Carbon.framework/Versions/A/Frameworks/Help.framework/Versions/A/Help
    0x7fff422a3000 -     0x7fff422a8ff7  com.apple.ImageCapture (9.0 - 1529.7) <364EDC6B-6374-31A7-A637-0044B73F8DBF> /System/Library/Frameworks/Carbon.framework/Versions/A/Frameworks/ImageCapture.framework/Versions/A/ImageCapture
    0x7fff422a9000 -     0x7fff4233dff3  com.apple.ink.framework (10.9 - 225) <D6503F37-7EBC-32C1-95CC-A35EFC54E7ED> /System/Library/Frameworks/Carbon.framework/Versions/A/Frameworks/Ink.framework/Versions/A/Ink
    0x7fff4233e000 -     0x7fff42358fff  com.apple.openscripting (1.7 - 178) <D4A4D130-9C7B-3656-9D58-50F9D09C276E> /System/Library/Frameworks/Carbon.framework/Versions/A/Frameworks/OpenScripting.framework/Versions/A/OpenScripting
    0x7fff42379000 -     0x7fff4237afff  com.apple.print.framework.Print (14.0 - 267.3) <5CD250DF-98AD-30B8-A5D5-47634FF9E74D> /System/Library/Frameworks/Carbon.framework/Versions/A/Frameworks/Print.framework/Versions/A/Print
    0x7fff4237b000 -     0x7fff4237dff7  com.apple.securityhi (9.0 - 55006) <C5308CBC-6736-31A7-905B-C635C6D43FDE> /System/Library/Frameworks/Carbon.framework/Versions/A/Frameworks/SecurityHI.framework/Versions/A/SecurityHI
    0x7fff4237e000 -     0x7fff42384ff7  com.apple.speech.recognition.framework (6.0.3 - 6.0.3) <1C38B9CB-DD45-3A7B-9D4C-631855A4EE32> /System/Library/Frameworks/Carbon.framework/Versions/A/Frameworks/SpeechRecognition.framework/Versions/A/SpeechRecognition
    0x7fff424ab000 -     0x7fff424abfff  com.apple.Cocoa (6.11 - 23) <A520D2A3-032B-3C06-81E1-EFDD97C47ACE> /System/Library/Frameworks/Cocoa.framework/Versions/A/Cocoa
    0x7fff424b9000 -     0x7fff42585fff  com.apple.ColorSync (4.13.0 - 3340) <0618DA46-5A5E-339D-BB2F-ED66A2BFCCF9> /System/Library/Frameworks/ColorSync.framework/Versions/A/ColorSync
    0x7fff42720000 -     0x7fff427b0fff  com.apple.audio.CoreAudio (4.3.0 - 4.3.0) <5845D43B-BBB5-343B-A164-6F9E2C53CFA3> /System/Library/Frameworks/CoreAudio.framework/Versions/A/CoreAudio
    0x7fff42816000 -     0x7fff42841ff7  com.apple.CoreBluetooth (1.0 - 1) <D2F48E3D-79FC-32D7-B281-658EAD2CC50B> /System/Library/Frameworks/CoreBluetooth.framework/Versions/A/CoreBluetooth
    0x7fff42842000 -     0x7fff42be2feb  com.apple.CoreData (120 - 865.2) <90A5058F-A5AF-311A-81CC-B20C2AC9E85E> /System/Library/Frameworks/CoreData.framework/Versions/A/CoreData
    0x7fff42be3000 -     0x7fff42cccfff  com.apple.CoreDisplay (101.3 - 101.17.6) <4AE5C221-B8E1-3A4F-91E0-96ED5926E82B> /System/Library/Frameworks/CoreDisplay.framework/Versions/A/CoreDisplay
    0x7fff42ccd000 -     0x7fff4311cfff  com.apple.CoreFoundation (6.9 - 1555.10) <4A4C87BC-4C8E-392A-ABEE-824D4074C485> /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
    0x7fff4311e000 -     0x7fff437abfff  com.apple.CoreGraphics (2.0 - 1245.8.4.8) <FFFFEAF0-14DD-38A3-BD68-AA9AB2C672C1> /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics
    0x7fff437ad000 -     0x7fff43ad2ff7  com.apple.CoreImage (14.0.0 - 700.2.220) <E9E7B27C-C4FD-3AD6-923E-DF7EAE36D1FF> /System/Library/Frameworks/CoreImage.framework/Versions/A/CoreImage
    0x7fff43bb4000 -     0x7fff43e23ff7  com.apple.CoreML (1.0 - 1) <E5919684-B63E-3B64-80E2-B73908B99D0F> /System/Library/Frameworks/CoreML.framework/Versions/A/CoreML
    0x7fff43e24000 -     0x7fff43f25ff3  com.apple.CoreMedia (1.0 - 2280.133.4) <5E733D6B-B683-3931-9D02-82300A43378D> /System/Library/Frameworks/CoreMedia.framework/Versions/A/CoreMedia
    0x7fff43f26000 -     0x7fff43f88fff  com.apple.CoreMediaIO (900.0 - 5025) <BFB3978A-FDBB-352B-A96D-E8761FC51370> /System/Library/Frameworks/CoreMediaIO.framework/Versions/A/CoreMediaIO
    0x7fff43f89000 -     0x7fff43f89fff  com.apple.CoreServices (933 - 933) <B79C910E-93B9-3686-8E72-E0B63083AAE5> /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
    0x7fff43f8a000 -     0x7fff44008ffb  com.apple.AE (768 - 768) <E795749D-CE50-3B8C-91A7-8C2618887288> /System/Library/Frameworks/CoreServices.framework/Versions/A/Frameworks/AE.framework/Versions/A/AE
    0x7fff44009000 -     0x7fff442e1ff7  com.apple.CoreServices.CarbonCore (1178.11 - 1178.11) <9FBE7BFB-3A81-37AC-8E15-E6F7932BBDC0> /System/Library/Frameworks/CoreServices.framework/Versions/A/Frameworks/CarbonCore.framework/Versions/A/CarbonCore
    0x7fff442e2000 -     0x7fff4432cff7  com.apple.DictionaryServices (1.2 - 284.16.3) <D9388630-E7F2-321E-81FF-EBD5F3B47A52> /System/Library/Frameworks/CoreServices.framework/Versions/A/Frameworks/DictionaryServices.framework/Versions/A/DictionaryServices
    0x7fff4432d000 -     0x7fff44335ffb  com.apple.CoreServices.FSEvents (1239.200.12 - 1239.200.12) <E40A3C4A-79C7-37D8-999B-D1169A06870B> /System/Library/Frameworks/CoreServices.framework/Versions/A/Frameworks/FSEvents.framework/Versions/A/FSEvents
    0x7fff44336000 -     0x7fff44501ff7  com.apple.LaunchServices (933 - 933) <4614A4B4-C358-3460-9FA7-DF8D6C466806> /System/Library/Frameworks/CoreServices.framework/Versions/A/Frameworks/LaunchServices.framework/Versions/A/LaunchServices
    0x7fff44502000 -     0x7fff445a4ffb  com.apple.Metadata (10.7.0 - 1191.51) <6B9CCA98-6F68-3908-A7A9-96D3E2AE5968> /System/Library/Frameworks/CoreServices.framework/Versions/A/Frameworks/Metadata.framework/Versions/A/Metadata
    0x7fff445a5000 -     0x7fff445f0ff7  com.apple.CoreServices.OSServices (933 - 933) <A92C846F-872D-3534-B60E-6CD445A9BAEE> /System/Library/Frameworks/CoreServices.framework/Versions/A/Frameworks/OSServices.framework/Versions/A/OSServices
    0x7fff445f1000 -     0x7fff4465fff7  com.apple.SearchKit (1.4.0 - 1.4.0) <C6A34D09-9707-3F28-838F-63B59B8A12D5> /System/Library/Frameworks/CoreServices.framework/Versions/A/Frameworks/SearchKit.framework/Versions/A/SearchKit
    0x7fff44660000 -     0x7fff44684ffb  com.apple.coreservices.SharedFileList (71.27 - 71.27) <B46A15E0-4C10-3616-BE49-58E07EC463FE> /System/Library/Frameworks/CoreServices.framework/Versions/A/Frameworks/SharedFileList.framework/Versions/A/SharedFileList
    0x7fff449c7000 -     0x7fff44b2cfff  com.apple.CoreText (352.0 - 584.24) <5B55B533-F4DE-32CE-8739-16FFFA1A64F8> /System/Library/Frameworks/CoreText.framework/Versions/A/CoreText
    0x7fff44b2d000 -     0x7fff44b6afff  com.apple.CoreVideo (1.8 - 0.0) <C7BB7D0F-3AF2-3046-A387-A802BCA52A3A> /System/Library/Frameworks/CoreVideo.framework/Versions/A/CoreVideo
    0x7fff44b6b000 -     0x7fff44c01ffb  com.apple.framework.CoreWLAN (13.0 - 1370.8) <19E41424-B956-34DF-AE02-9822308FA3DC> /System/Library/Frameworks/CoreWLAN.framework/Versions/A/CoreWLAN
    0x7fff44d9d000 -     0x7fff44e57ff7  com.apple.DiscRecording (9.0.3 - 9030.4.5) <55E40DE0-500B-3AC4-81BA-4A54BC04740C> /System/Library/Frameworks/DiscRecording.framework/Versions/A/DiscRecording
    0x7fff44e7e000 -     0x7fff44e83fff  com.apple.DiskArbitration (2.7 - 2.7) <C53C1905-9BCF-3AE8-8BB3-C8A2C7DB7D25> /System/Library/Frameworks/DiskArbitration.framework/Versions/A/DiskArbitration
    0x7fff4504c000 -     0x7fff4541afff  com.apple.Foundation (6.9 - 1555.10) <0CCAF9AF-F7AF-3174-98D4-6C188B1079CC> /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
    0x7fff4548b000 -     0x7fff454bbff3  com.apple.GSS (4.0 - 2.0) <74ACB1A1-A5A4-3180-AC00-688C94AA4434> /System/Library/Frameworks/GSS.framework/Versions/A/GSS
    0x7fff455d4000 -     0x7fff456ddff3  com.apple.Bluetooth (6.0.8 - 6.0.8f6) <6CB8A08E-1154-3333-83CC-2A939AC94562> /System/Library/Frameworks/IOBluetooth.framework/Versions/A/IOBluetooth
    0x7fff4573f000 -     0x7fff457d0fff  com.apple.framework.IOKit (2.0.2 - 1483.201.1) <DA4ED91F-2CC9-3CFD-9200-9D5D31EEE4F3> /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
    0x7fff457d2000 -     0x7fff457dcff7  com.apple.IOSurface (255.1 - 255.1) <538F0257-A408-36AF-AB1E-1D7037D6359E> /System/Library/Frameworks/IOSurface.framework/Versions/A/IOSurface
    0x7fff457dd000 -     0x7fff45832ff7  com.apple.ImageCaptureCore (1.0 - 1529.7) <3A387CA8-BC6E-3554-91FB-42C074EECDA7> /System/Library/Frameworks/ImageCaptureCore.framework/Versions/A/ImageCaptureCore
    0x7fff45833000 -     0x7fff459c7ff7  com.apple.ImageIO.framework (3.3.0 - 1796.5.4.1) <9D078F50-BB75-3D04-8636-3FDDAB9C95DA> /System/Library/Frameworks/ImageIO.framework/Versions/A/ImageIO
    0x7fff459c8000 -     0x7fff459ccffb  libGIF.dylib (1796.5.4.1) <93AD6FB9-03BA-350E-AF98-D371A2BFD58F> /System/Library/Frameworks/ImageIO.framework/Versions/A/Resources/libGIF.dylib
    0x7fff459cd000 -     0x7fff45ab2fef  libJP2.dylib (1796.5.4.1) <3780EB9B-5219-385D-9472-17B0397697A5> /System/Library/Frameworks/ImageIO.framework/Versions/A/Resources/libJP2.dylib
    0x7fff45ab3000 -     0x7fff45ad8ff7  libJPEG.dylib (1796.5.4.1) <83CA8BEB-34BD-3B58-A704-C6A875984FAD> /System/Library/Frameworks/ImageIO.framework/Versions/A/Resources/libJPEG.dylib
    0x7fff45dab000 -     0x7fff45dd1fe7  libPng.dylib (1796.5.4.1) <9F30FA63-8AB2-3646-A6A8-FCE9F8436C35> /System/Library/Frameworks/ImageIO.framework/Versions/A/Resources/libPng.dylib
    0x7fff45dd2000 -     0x7fff45dd4ff7  libRadiance.dylib (1796.5.4.1) <2C07887C-0584-3538-A9EC-3988AA5B234B> /System/Library/Frameworks/ImageIO.framework/Versions/A/Resources/libRadiance.dylib
    0x7fff45dd5000 -     0x7fff45e23fff  libTIFF.dylib (1796.5.4.1) <F420B0DC-D0F7-3DD5-9E17-00462441635C> /System/Library/Frameworks/ImageIO.framework/Versions/A/Resources/libTIFF.dylib
    0x7fff4611f000 -     0x7fff46ea1ff7  com.apple.JavaScriptCore (14606 - 14606.1.36.1.9) <7FF80E53-3D6B-33BF-9538-A263513475EC> /System/Library/Frameworks/JavaScriptCore.framework/Versions/A/JavaScriptCore
    0x7fff46eb9000 -     0x7fff46ed2fff  com.apple.Kerberos (3.0 - 1) <8BE3D524-257D-3663-A937-F1AC76BDF4D9> /System/Library/Frameworks/Kerberos.framework/Versions/A/Kerberos
    0x7fff4718f000 -     0x7fff47199fff  com.apple.MediaAccessibility (1.0 - 114.4) <29D89F2B-6254-3D0D-BD0C-8472FCA373F4> /System/Library/Frameworks/MediaAccessibility.framework/Versions/A/MediaAccessibility
    0x7fff47253000 -     0x7fff478efff7  com.apple.MediaToolbox (1.0 - 2280.133.4) <FB1C3DD9-A91B-3952-A892-9F009B854F8F> /System/Library/Frameworks/MediaToolbox.framework/Versions/A/MediaToolbox
    0x7fff478f1000 -     0x7fff47984fff  com.apple.Metal (157.55 - 157.55) <49CD402F-20CB-3930-B997-BBDC495ABF64> /System/Library/Frameworks/Metal.framework/Versions/A/Metal
    0x7fff47986000 -     0x7fff479a0ff3  com.apple.MetalKit (1.0 - 113) <8949A0FA-337E-3C28-94D1-35853D69761B> /System/Library/Frameworks/MetalKit.framework/Versions/A/MetalKit
    0x7fff479a1000 -     0x7fff479c1ff7  com.apple.MetalPerformanceShaders.MPSCore (1.0 - 1) <9A841A76-43BC-3220-A4DA-99137C42A0BC> /System/Library/Frameworks/MetalPerformanceShaders.framework/Frameworks/MPSCore.framework/Versions/A/MPSCore
    0x7fff479c2000 -     0x7fff47a3ffef  com.apple.MetalPerformanceShaders.MPSImage (1.0 - 1) <C469D1E5-F621-3E56-87AC-1BD889664FA3> /System/Library/Frameworks/MetalPerformanceShaders.framework/Frameworks/MPSImage.framework/Versions/A/MPSImage
    0x7fff47a40000 -     0x7fff47a68fff  com.apple.MetalPerformanceShaders.MPSMatrix (1.0 - 1) <8C57A3A2-8EBB-3401-87FC-368D1BE6DAAC> /System/Library/Frameworks/MetalPerformanceShaders.framework/Frameworks/MPSMatrix.framework/Versions/A/MPSMatrix
    0x7fff47a69000 -     0x7fff47b90ff7  com.apple.MetalPerformanceShaders.MPSNeuralNetwork (1.0 - 1) <CE3201A3-4ACE-3E79-990B-8987C576B31B> /System/Library/Frameworks/MetalPerformanceShaders.framework/Frameworks/MPSNeuralNetwork.framework/Versions/A/MPSNeuralNetwork
    0x7fff47b91000 -     0x7fff47bacff7  com.apple.MetalPerformanceShaders.MPSRayIntersector (1.0 - 1) <8F02CFCA-41E1-3194-915F-3106E8B48B32> /System/Library/Frameworks/MetalPerformanceShaders.framework/Frameworks/MPSRayIntersector.framework/Versions/A/MPSRayIntersector
    0x7fff47bad000 -     0x7fff47badff7  com.apple.MetalPerformanceShaders.MetalPerformanceShaders (1.0 - 1) <8B715D78-8357-38F4-A03C-926EE967CE71> /System/Library/Frameworks/MetalPerformanceShaders.framework/Versions/A/MetalPerformanceShaders
    0x7fff48dac000 -     0x7fff48db8ffb  com.apple.NetFS (6.0 - 4.0) <529E29A9-5E77-3A8C-A982-CF55F949FE5D> /System/Library/Frameworks/NetFS.framework/Versions/A/NetFS
    0x7fff4b86f000 -     0x7fff4b877fe7  libcldcpuengine.dylib (2.9.6) <48AB98D8-1098-3B1D-8AFD-17B40F7A2F5D> /System/Library/Frameworks/OpenCL.framework/Versions/A/Libraries/libcldcpuengine.dylib
    0x7fff4b878000 -     0x7fff4b8d1ff7  com.apple.opencl (2.12.1 - 2.12.1) <3EAE5BC8-E948-3926-9319-9DAC2A8B5484> /System/Library/Frameworks/OpenCL.framework/Versions/A/OpenCL
    0x7fff4b8d2000 -     0x7fff4b8eeff7  com.apple.CFOpenDirectory (10.14 - 207.200.4) <7E4EFF02-2596-31E6-88DE-29C89E2837E4> /System/Library/Frameworks/OpenDirectory.framework/Versions/A/Frameworks/CFOpenDirectory.framework/Versions/A/CFOpenDirectory
    0x7fff4b8ef000 -     0x7fff4b8fbffb  com.apple.OpenDirectory (10.14 - 207.200.4) <52A3918E-0F7A-33FD-87EE-21A37B37D13B> /System/Library/Frameworks/OpenDirectory.framework/Versions/A/OpenDirectory
    0x7fff4c25e000 -     0x7fff4c260fff  libCVMSPluginSupport.dylib (17.0.37) <38A18A32-BBF2-3A0F-AE37-51734B6CA91A> /System/Library/Frameworks/OpenGL.framework/Versions/A/Libraries/libCVMSPluginSupport.dylib
    0x7fff4c261000 -     0x7fff4c266ff3  libCoreFSCache.dylib (163.20) <BF8F04DD-C1A1-3D2A-BF3F-639FE907E28D> /System/Library/Frameworks/OpenGL.framework/Versions/A/Libraries/libCoreFSCache.dylib
    0x7fff4c267000 -     0x7fff4c26bfff  libCoreVMClient.dylib (163.20) <45A2C724-F3D1-316A-9A41-CAB8E2A390EC> /System/Library/Frameworks/OpenGL.framework/Versions/A/Libraries/libCoreVMClient.dylib
    0x7fff4c26c000 -     0x7fff4c274ffb  libGFXShared.dylib (17.0.37) <267B40DF-2939-3D76-89FA-E8DBDEE96D92> /System/Library/Frameworks/OpenGL.framework/Versions/A/Libraries/libGFXShared.dylib
    0x7fff4c275000 -     0x7fff4c280fff  libGL.dylib (17.0.37) <2E25A83B-B560-34A1-B474-3027C8B75BA4> /System/Library/Frameworks/OpenGL.framework/Versions/A/Libraries/libGL.dylib
    0x7fff4c281000 -     0x7fff4c2bbfef  libGLImage.dylib (17.0.37) <49C5F799-66E5-3A81-AF88-948DD0E583FA> /System/Library/Frameworks/OpenGL.framework/Versions/A/Libraries/libGLImage.dylib
    0x7fff4c2bc000 -     0x7fff4c42eff3  libGLProgrammability.dylib (17.0.37) <8A5E29FF-04DA-33D4-9F5F-B896CC967386> /System/Library/Frameworks/OpenGL.framework/Versions/A/Libraries/libGLProgrammability.dylib
    0x7fff4c42f000 -     0x7fff4c46cfff  libGLU.dylib (17.0.37) <79555E42-B816-3106-8FA0-FC14A54AE8B3> /System/Library/Frameworks/OpenGL.framework/Versions/A/Libraries/libGLU.dylib
    0x7fff4ce1c000 -     0x7fff4ce2bff3  com.apple.opengl (17.0.37 - 17.0.37) <FA76EAA6-D035-3444-87F5-DD95446D651D> /System/Library/Frameworks/OpenGL.framework/Versions/A/OpenGL
    0x7fff4ce2c000 -     0x7fff4cfc2ff7  GLEngine (17.0.37) <0A43977A-AA0D-3B05-AC7E-C7A8BFB3B449> /System/Library/Frameworks/OpenGL.framework/Versions/A/Resources/GLEngine.bundle/GLEngine
    0x7fff4cfc3000 -     0x7fff4cfebff7  GLRendererFloat (17.0.37) <F7461A91-0F80-336E-9CC5-9A777A454D28> /System/Library/Frameworks/OpenGL.framework/Versions/A/Resources/GLRendererFloat.bundle/GLRendererFloat
    0x7fff4d1ad000 -     0x7fff4d2f7fff  com.apple.QTKit (7.7.3 - 3034) <D612DC6C-0AA8-3D41-9E17-E8219984FC65> /System/Library/Frameworks/QTKit.framework/Versions/A/QTKit
    0x7fff4d2f8000 -     0x7fff4d553fff  com.apple.imageKit (3.0 - 1067) <A43B90AB-8FCB-35BF-996A-CEB28B67EEB5> /System/Library/Frameworks/Quartz.framework/Versions/A/Frameworks/ImageKit.framework/Versions/A/ImageKit
    0x7fff4d554000 -     0x7fff4d640fff  com.apple.PDFKit (1.0 - 737.3) <F6981903-7259-3D89-B70E-855F970D84E7> /System/Library/Frameworks/Quartz.framework/Versions/A/Frameworks/PDFKit.framework/Versions/A/PDFKit
    0x7fff4d641000 -     0x7fff4db57ff7  com.apple.QuartzComposer (5.1 - 370) <AA2ED670-1970-3888-B7DB-D11192EBF6BB> /System/Library/Frameworks/Quartz.framework/Versions/A/Frameworks/QuartzComposer.framework/Versions/A/QuartzComposer
    0x7fff4db58000 -     0x7fff4db7eff3  com.apple.quartzfilters (1.10.0 - 83) <06F25528-5474-39BF-BCD4-DD6B3203EA3C> /System/Library/Frameworks/Quartz.framework/Versions/A/Frameworks/QuartzFilters.framework/Versions/A/QuartzFilters
    0x7fff4db7f000 -     0x7fff4dc85ff7  com.apple.QuickLookUIFramework (5.0 - 775) <41F1FDD0-C99A-36D3-AC3A-A5E604D77F63> /System/Library/Frameworks/Quartz.framework/Versions/A/Frameworks/QuickLookUI.framework/Versions/A/QuickLookUI
    0x7fff4dc86000 -     0x7fff4dc86fff  com.apple.quartzframework (1.5 - 23) <103A742C-50F3-3A4A-B787-FDD35F36B6F1> /System/Library/Frameworks/Quartz.framework/Versions/A/Quartz
    0x7fff4dc87000 -     0x7fff4deddfff  com.apple.QuartzCore (1.11 - 693.16.4.2) <2C9E3279-3F97-3440-B937-E5FE888232E2> /System/Library/Frameworks/QuartzCore.framework/Versions/A/QuartzCore
    0x7fff4dede000 -     0x7fff4df37ff7  com.apple.QuickLookFramework (5.0 - 775) <A4CA709A-2828-3F04-8786-7FAC8A95B98B> /System/Library/Frameworks/QuickLook.framework/Versions/A/QuickLook
    0x7fff4e0fe000 -     0x7fff4e116ffb  com.apple.SafariServices.framework (14606 - 14606.1.36.1.9) <99E7035E-6B88-3F4D-A042-A24BEDCB0666> /System/Library/Frameworks/SafariServices.framework/Versions/A/SafariServices
    0x7fff4e72b000 -     0x7fff4ea51fff  com.apple.security (7.0 - 58286.200.222) <AEB638D9-BFE9-319E-A70B-557ACF41117A> /System/Library/Frameworks/Security.framework/Versions/A/Security
    0x7fff4ea52000 -     0x7fff4eae1fff  com.apple.securityfoundation (6.0 - 55185.200.14) <770D67D1-3DA6-3FD3-8531-376712BA4F60> /System/Library/Frameworks/SecurityFoundation.framework/Versions/A/SecurityFoundation
    0x7fff4eb13000 -     0x7fff4eb17ff3  com.apple.xpc.ServiceManagement (1.0 - 1) <20DB899D-3BAF-36FD-86A6-F66A82074607> /System/Library/Frameworks/ServiceManagement.framework/Versions/A/ServiceManagement
    0x7fff4eed4000 -     0x7fff4ef44ff3  com.apple.SystemConfiguration (1.17 - 1.17) <EED5BC9B-CE8D-343C-BCDC-04A79F704828> /System/Library/Frameworks/SystemConfiguration.framework/Versions/A/SystemConfiguration
    0x7fff4f12c000 -     0x7fff4f12cfff  com.apple.VideoDecodeAcceleration (1.1 - 11) <0A4E81E6-4F3F-300D-8D42-A687D21BBD9F> /System/Library/Frameworks/VideoDecodeAcceleration.framework/Versions/A/VideoDecodeAcceleration
    0x7fff4f1a5000 -     0x7fff4f507ff7  com.apple.VideoToolbox (1.0 - 2280.133.4) <468A9F6D-33AB-31D3-A8A3-A6A432033C9E> /System/Library/Frameworks/VideoToolbox.framework/Versions/A/VideoToolbox
    0x7fff4f815000 -     0x7fff4fda3ff7  libwebrtc.dylib (7606.1.36.1.9) <9D8EADA7-921A-377C-8B0F-5A1D42AC43A7> /System/Library/Frameworks/WebKit.framework/Versions/A/Frameworks/WebCore.framework/Versions/A/Frameworks/libwebrtc.dylib
    0x7fff4fda4000 -     0x7fff51624ff7  com.apple.WebCore (14606 - 14606.1.36.1.9) <099B8FA5-D49D-3C7E-B40A-613CA6E7B769> /System/Library/Frameworks/WebKit.framework/Versions/A/Frameworks/WebCore.framework/Versions/A/WebCore
    0x7fff51625000 -     0x7fff51814ffb  com.apple.WebKitLegacy (14606 - 14606.1.36.1.9) <60C1D461-49C9-3B8B-9BD4-B95F1D18335F> /System/Library/Frameworks/WebKit.framework/Versions/A/Frameworks/WebKitLegacy.framework/Versions/A/WebKitLegacy
    0x7fff51815000 -     0x7fff51d12fff  com.apple.WebKit (14606 - 14606.1.36.1.9) <5E4AF277-D207-3647-9D5C-A6F1543A2D4D> /System/Library/Frameworks/WebKit.framework/Versions/A/WebKit
    0x7fff521a9000 -     0x7fff5224eff7  com.apple.APFS (1.0 - 1) <CBE5EE83-7A5F-3C10-93FF-F6DA84DFB875> /System/Library/PrivateFrameworks/APFS.framework/Versions/A/APFS
    0x7fff527d7000 -     0x7fff527ddff3  com.apple.accessibility.AXCoreUtilities (1.0 - 1) <A10AB2DC-7C65-3FC0-8416-246003D158A6> /System/Library/PrivateFrameworks/AXCoreUtilities.framework/Versions/A/AXCoreUtilities
    0x7fff52c8a000 -     0x7fff52c8bff3  com.apple.AggregateDictionary (1.0 - 1) <1DEBBE36-8945-3AD8-BD48-2850AD845711> /System/Library/PrivateFrameworks/AggregateDictionary.framework/Versions/A/AggregateDictionary
    0x7fff53037000 -     0x7fff53180ff3  com.apple.AnnotationKit (1.0 - 232.3.27) <2F217C3B-CF60-355B-97B4-AF7CB62CA822> /System/Library/PrivateFrameworks/AnnotationKit.framework/Versions/A/AnnotationKit
    0x7fff53286000 -     0x7fff532b2ff7  com.apple.framework.Apple80211 (13.0 - 1375.14) <79EBF155-EAB2-37EE-BF8C-57BC453217B1> /System/Library/PrivateFrameworks/Apple80211.framework/Versions/A/Apple80211
    0x7fff5358e000 -     0x7fff5359dfcf  com.apple.AppleFSCompression (96.200.3 - 1.0) <E093776E-C367-3CCF-BFD5-623476A89E9A> /System/Library/PrivateFrameworks/AppleFSCompression.framework/Versions/A/AppleFSCompression
    0x7fff5369b000 -     0x7fff536a6fff  com.apple.AppleIDAuthSupport (1.0 - 1) <5362D9AD-A2AE-3436-97CE-C353124504E5> /System/Library/PrivateFrameworks/AppleIDAuthSupport.framework/Versions/A/AppleIDAuthSupport
    0x7fff536e7000 -     0x7fff53730ff3  com.apple.AppleJPEG (1.0 - 1) <9A690E6E-F987-3660-BED6-B1A4D1906B6C> /System/Library/PrivateFrameworks/AppleJPEG.framework/Versions/A/AppleJPEG
    0x7fff53980000 -     0x7fff539a8ff7  com.apple.applesauce (1.0 - ???) <60BB16D6-DE7E-356A-B9DE-F73EE179934A> /System/Library/PrivateFrameworks/AppleSauce.framework/Versions/A/AppleSauce
    0x7fff53a6f000 -     0x7fff53a72ff7  com.apple.AppleSystemInfo (3.1.5 - 3.1.5) <2449197F-DF0D-32BB-B0B1-D78855528692> /System/Library/PrivateFrameworks/AppleSystemInfo.framework/Versions/A/AppleSystemInfo
    0x7fff53a73000 -     0x7fff53ac3fff  com.apple.AppleVAFramework (5.0.44 - 5.0.44) <F7B8CD3A-8671-3B2C-B67C-CE39C1442207> /System/Library/PrivateFrameworks/AppleVA.framework/Versions/A/AppleVA
    0x7fff53b0e000 -     0x7fff53b24ffb  com.apple.AssertionServices (1.0 - 1) <8FB0D908-6C46-3399-92D6-4E7D4B5F4F19> /System/Library/PrivateFrameworks/AssertionServices.framework/Versions/A/AssertionServices
    0x7fff53e54000 -     0x7fff540f7ffb  com.apple.AuthKit (1.0 - 1) <ED375339-69F6-34AE-825D-F16BF0618E3E> /System/Library/PrivateFrameworks/AuthKit.framework/Versions/A/AuthKit
    0x7fff542c8000 -     0x7fff542d1ff3  com.apple.coreservices.BackgroundTaskManagement (1.0 - 57.1) <972F41B3-7DF7-3BF1-ACCA-A093A4328ADF> /System/Library/PrivateFrameworks/BackgroundTaskManagement.framework/Versions/A/BackgroundTaskManagement
    0x7fff542d2000 -     0x7fff54374ff7  com.apple.backup.framework (1.10 - ???) <46534B04-DD0E-357B-9CB5-F88AAC6AF4ED> /System/Library/PrivateFrameworks/Backup.framework/Versions/A/Backup
    0x7fff54375000 -     0x7fff543e6ffb  com.apple.BaseBoard (360.18.4 - 360.18.4) <709EF03C-5BCE-3F47-BD58-A48C1F9378A5> /System/Library/PrivateFrameworks/BaseBoard.framework/Versions/A/BaseBoard
    0x7fff543ef000 -     0x7fff543f5ff3  com.apple.BezelServicesFW (317 - 317) <44601C3E-4808-38A4-A554-71F36000B003> /System/Library/PrivateFrameworks/BezelServices.framework/Versions/A/BezelServices
    0x7fff55288000 -     0x7fff552d5fff  com.apple.ChunkingLibrary (194 - 194) <13F1F769-E8E7-372A-8F0B-2BB4B7753248> /System/Library/PrivateFrameworks/ChunkingLibrary.framework/Versions/A/ChunkingLibrary
    0x7fff5537d000 -     0x7fff5540cffb  com.apple.CloudDocs (1.0 - 575.120) <94232936-1B40-3EAF-B731-883A4872BCE4> /System/Library/PrivateFrameworks/CloudDocs.framework/Versions/A/CloudDocs
    0x7fff55f95000 -     0x7fff55f9efff  com.apple.CommonAuth (4.0 - 2.0) <7105F266-35C3-3582-9383-A2A9D7184A7B> /System/Library/PrivateFrameworks/CommonAuth.framework/Versions/A/CommonAuth
    0x7fff5644e000 -     0x7fff56825fef  com.apple.CoreAUC (273.0.0 - 273.0.0) <288EC7ED-A86A-30D0-ADE2-56C33CD93AA8> /System/Library/PrivateFrameworks/CoreAUC.framework/Versions/A/CoreAUC
    0x7fff56826000 -     0x7fff56857fff  com.apple.CoreAVCHD (6.0.0 - 6000.4.1) <507AC58B-4527-353B-99CB-67FF183BD4D5> /System/Library/PrivateFrameworks/CoreAVCHD.framework/Versions/A/CoreAVCHD
    0x7fff56874000 -     0x7fff56896fff  com.apple.CoreAnalytics.CoreAnalytics (1.0 - 1) <698E1B63-B193-3431-A1C7-9B8D2D62088C> /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
    0x7fff568ee000 -     0x7fff56940ffb  com.apple.corebrightness (1.0 - 1) <84B0814D-7DE5-3518-9BA3-2DA235E0EA35> /System/Library/PrivateFrameworks/CoreBrightness.framework/Versions/A/CoreBrightness
    0x7fff56c9b000 -     0x7fff56caefff  com.apple.CoreEmoji (1.0 - 69.15.9) <011E7853-BDD6-3197-BA8D-D6B977EF56EB> /System/Library/PrivateFrameworks/CoreEmoji.framework/Versions/A/CoreEmoji
    0x7fff56e74000 -     0x7fff56f68ff7  com.apple.CoreHandwriting (161 - 1.2) <0BD558D9-387B-34BA-8FAA-F1F75F1F9F01> /System/Library/PrivateFrameworks/CoreHandwriting.framework/Versions/A/CoreHandwriting
    0x7fff5712b000 -     0x7fff57141ffb  com.apple.CoreMediaAuthoring (2.2 - 958) <FD761818-0B54-3DA6-B41C-20263BC2EDAE> /System/Library/PrivateFrameworks/CoreMediaAuthoring.framework/Versions/A/CoreMediaAuthoring
    0x7fff57284000 -     0x7fff572f6ff7  com.apple.CoreNLP (1.0 - 130.15.22) <401F5284-A984-32A1-A547-CC8156381070> /System/Library/PrivateFrameworks/CoreNLP.framework/Versions/A/CoreNLP
    0x7fff57479000 -     0x7fff5747dff7  com.apple.CoreOptimization (1.0 - 1) <AEF88F43-C928-3DCB-95D6-C6706B565422> /System/Library/PrivateFrameworks/CoreOptimization.framework/Versions/A/CoreOptimization
    0x7fff5747e000 -     0x7fff5750bff7  com.apple.CorePDF (4.0 - 414) <28DEBFFB-BABE-3493-8230-12CE3E5EC1E3> /System/Library/PrivateFrameworks/CorePDF.framework/Versions/A/CorePDF
    0x7fff575b1000 -     0x7fff575b9ffb  com.apple.CorePhoneNumbers (1.0 - 1) <F47CA56F-6760-3282-BFD8-C8C8D2C33ECF> /System/Library/PrivateFrameworks/CorePhoneNumbers.framework/Versions/A/CorePhoneNumbers
    0x7fff575ba000 -     0x7fff57616fff  com.apple.CorePrediction (1.0 - 1) <BD34AB8C-8899-3BB1-95A2-0A2A1C901ADC> /System/Library/PrivateFrameworks/CorePrediction.framework/Versions/A/CorePrediction
    0x7fff57748000 -     0x7fff57779fff  com.apple.CoreServicesInternal (357 - 357) <2D012EB3-83BF-3E51-A2BE-41AF26F2DDF0> /System/Library/PrivateFrameworks/CoreServicesInternal.framework/Versions/A/CoreServicesInternal
    0x7fff57b3e000 -     0x7fff57bccff7  com.apple.CoreSymbolication (10.0 - 64235.3.1) <912C63C0-473B-3352-A255-60F7CA3FE3F2> /System/Library/PrivateFrameworks/CoreSymbolication.framework/Versions/A/CoreSymbolication
    0x7fff57c5c000 -     0x7fff57d88fff  com.apple.coreui (2.1 - 498.46) <05F9736C-5A62-33B3-9607-551A332AEF28> /System/Library/PrivateFrameworks/CoreUI.framework/Versions/A/CoreUI
    0x7fff57d89000 -     0x7fff57f08ffb  com.apple.CoreUtils (5.7 - 570.70) <2554BA12-16A2-399F-A13A-E5C8EB4FC1EC> /System/Library/PrivateFrameworks/CoreUtils.framework/Versions/A/CoreUtils
    0x7fff57f5f000 -     0x7fff57fc2ffb  com.apple.framework.CoreWiFi (13.0 - 1370.8) <5C6ACF32-14D3-35FD-8A4A-629521090F41> /System/Library/PrivateFrameworks/CoreWiFi.framework/Versions/A/CoreWiFi
    0x7fff57fc3000 -     0x7fff57fd4ffb  com.apple.CrashReporterSupport (10.13 - 938.23) <36754BB2-680F-36AE-A5DE-548B4F41F0AE> /System/Library/PrivateFrameworks/CrashReporterSupport.framework/Versions/A/CrashReporterSupport
    0x7fff58057000 -     0x7fff58066ff3  com.apple.framework.DFRFoundation (1.0 - 210) <61EF0583-E946-3201-932D-7D117BC62CB2> /System/Library/PrivateFrameworks/DFRFoundation.framework/Versions/A/DFRFoundation
    0x7fff58067000 -     0x7fff5806bff7  com.apple.DSExternalDisplay (3.1 - 380) <B6B26BB3-2DC9-34D0-817E-EB612432EC96> /System/Library/PrivateFrameworks/DSExternalDisplay.framework/Versions/A/DSExternalDisplay
    0x7fff580ee000 -     0x7fff58165ffb  com.apple.datadetectorscore (7.0 - 590.24) <2D4CFF51-BCD4-3D08-AE73-AB2B8BEC8659> /System/Library/PrivateFrameworks/DataDetectorsCore.framework/Versions/A/DataDetectorsCore
    0x7fff581b3000 -     0x7fff581f4fff  com.apple.DebugSymbols (185 - 185) <01F561DA-4724-32FD-B2C7-6436F4CEB980> /System/Library/PrivateFrameworks/DebugSymbols.framework/Versions/A/DebugSymbols
    0x7fff581f5000 -     0x7fff5834eff7  com.apple.desktopservices (1.13 - ???) <053D3A96-9263-3242-8625-101DDB9350DE> /System/Library/PrivateFrameworks/DesktopServicesPriv.framework/Versions/A/DesktopServicesPriv
    0x7fff58553000 -     0x7fff58617fff  com.apple.DiskManagement (12.0 - 1530) <F844A618-613A-3609-9C31-621D92FB75DD> /System/Library/PrivateFrameworks/DiskManagement.framework/Versions/A/DiskManagement
    0x7fff58618000 -     0x7fff5861cff7  com.apple.DisplayServicesFW (3.1 - 380) <EE27909F-7790-3438-ACA4-3993233A67B8> /System/Library/PrivateFrameworks/DisplayServices.framework/Versions/A/DisplayServices
    0x7fff586bd000 -     0x7fff586c0fff  com.apple.EFILogin (2.0 - 2) <8FCA68D2-CEA5-39F6-B222-AC31FCF79D1D> /System/Library/PrivateFrameworks/EFILogin.framework/Versions/A/EFILogin
    0x7fff58ea5000 -     0x7fff591d7fff  com.apple.vision.EspressoFramework (1.0 - 120) <673D7C7E-62BC-3B81-8A32-B9AC3FD13A92> /System/Library/PrivateFrameworks/Espresso.framework/Versions/A/Espresso
    0x7fff59392000 -     0x7fff597bafff  com.apple.vision.FaceCore (3.3.4 - 3.3.4) <CCBC466A-1AD4-3B0B-80B2-D6CFCBB37FC0> /System/Library/PrivateFrameworks/FaceCore.framework/Versions/A/FaceCore
    0x7fff597ed000 -     0x7fff59879ff7  com.apple.FileProvider (125.129 - 125.129) <31642A56-F183-3DA3-8713-745358CAE55D> /System/Library/PrivateFrameworks/FileProvider.framework/Versions/A/FileProvider
    0x7fff5d0dc000 -     0x7fff5d0ddfff  libmetal_timestamp.dylib (902.1.49) <F0C95234-16BA-3F0B-A11E-087ABDC8DD6C> /System/Library/PrivateFrameworks/GPUCompiler.framework/Versions/3902/Libraries/libmetal_timestamp.dylib
    0x7fff5e776000 -     0x7fff5e781ff7  libGPUSupportMercury.dylib (17.0.37) <E8A195F4-E2E4-3EB5-AF21-856EBA145436> /System/Library/PrivateFrameworks/GPUSupport.framework/Versions/A/Libraries/libGPUSupportMercury.dylib
    0x7fff5e782000 -     0x7fff5e787ff7  com.apple.GPUWrangler (3.22.9 - 3.22.9) <A7FF28DC-3576-3E53-AFAF-0E29CB45E9AE> /System/Library/PrivateFrameworks/GPUWrangler.framework/Versions/A/GPUWrangler
    0x7fff5eb37000 -     0x7fff5eb5cff7  com.apple.GenerationalStorage (2.0 - 285.101) <089301DF-60C9-3BED-9357-2F91336C1579> /System/Library/PrivateFrameworks/GenerationalStorage.framework/Versions/A/GenerationalStorage
    0x7fff5f5e6000 -     0x7fff5f5f5fff  com.apple.GraphVisualizer (1.0 - 5) <C7040CD7-6CAB-3878-B29E-21F1665341D0> /System/Library/PrivateFrameworks/GraphVisualizer.framework/Versions/A/GraphVisualizer
    0x7fff5f5f6000 -     0x7fff5f603fff  com.apple.GraphicsServices (1.0 - 1.0) <F099E6ED-E08D-3F37-B381-0DF3109B27AA> /System/Library/PrivateFrameworks/GraphicsServices.framework/Versions/A/GraphicsServices
    0x7fff5f6dc000 -     0x7fff5f750fff  com.apple.Heimdal (4.0 - 2.0) <793E1D31-6166-37F2-A989-F98FE1706E5D> /System/Library/PrivateFrameworks/Heimdal.framework/Versions/A/Heimdal
    0x7fff60b22000 -     0x7fff60b2bfff  com.apple.IOAccelMemoryInfo (1.0 - 1) <A2E867B2-615D-393C-A2C7-D2B83B56756D> /System/Library/PrivateFrameworks/IOAccelMemoryInfo.framework/Versions/A/IOAccelMemoryInfo
    0x7fff60b2c000 -     0x7fff60b33ffb  com.apple.IOAccelerator (400.24 - 400.24) <01551ED8-6AE1-307D-A3F0-DCA85FAA5210> /System/Library/PrivateFrameworks/IOAccelerator.framework/Versions/A/IOAccelerator
    0x7fff60b37000 -     0x7fff60b50ff7  com.apple.IOPresentment (1.0 - 37) <751130A1-8639-3BDA-BF8F-A3BE54427E43> /System/Library/PrivateFrameworks/IOPresentment.framework/Versions/A/IOPresentment
    0x7fff60f63000 -     0x7fff60f92ff7  com.apple.IconServices (379 - 379) <BE9E71B4-C00E-317D-9093-6E637C905A09> /System/Library/PrivateFrameworks/IconServices.framework/Versions/A/IconServices
    0x7fff610bd000 -     0x7fff610c1fff  com.apple.InternationalSupport (1.0 - 10.15.6) <F0E300AD-1E67-3D57-B179-C2212F7CD00C> /System/Library/PrivateFrameworks/InternationalSupport.framework/Versions/A/InternationalSupport
    0x7fff61231000 -     0x7fff61244fff  com.apple.security.KeychainCircle.KeychainCircle (1.0 - 1) <10A17A9D-564E-3841-A433-D6D7401ED733> /System/Library/PrivateFrameworks/KeychainCircle.framework/Versions/A/KeychainCircle
    0x7fff6125f000 -     0x7fff61356fff  com.apple.LanguageModeling (1.0 - 159.15.15) <E524CC46-42C7-3046-AD6C-5D5D768EA478> /System/Library/PrivateFrameworks/LanguageModeling.framework/Versions/A/LanguageModeling
    0x7fff61357000 -     0x7fff61398ff7  com.apple.Lexicon-framework (1.0 - 33.15.10) <90C1CFE1-9935-3F4F-8A9B-1DD697F2FF3D> /System/Library/PrivateFrameworks/Lexicon.framework/Versions/A/Lexicon
    0x7fff6139f000 -     0x7fff613a5ff7  com.apple.LinguisticData (1.0 - 238.15.29) <D27B30BA-3F5D-3AF2-895C-3B64569EEA1B> /System/Library/PrivateFrameworks/LinguisticData.framework/Versions/A/LinguisticData
    0x7fff61c02000 -     0x7fff61c05fff  com.apple.Mangrove (1.0 - 25) <8744DBF9-3375-392C-8EE6-24373E0D19E8> /System/Library/PrivateFrameworks/Mangrove.framework/Versions/A/Mangrove
    0x7fff61c93000 -     0x7fff61cbaffb  com.apple.MarkupUI (1.0 - 232.3.27) <1A5E88CA-36C3-30A8-9D39-71CC6923D009> /System/Library/PrivateFrameworks/MarkupUI.framework/Versions/A/MarkupUI
    0x7fff61d23000 -     0x7fff61d56ff3  com.apple.MediaKit (16 - 906) <15D4EDA2-AAAC-3CF3-BB2B-3A92AECC932D> /System/Library/PrivateFrameworks/MediaKit.framework/Versions/A/MediaKit
    0x7fff620ff000 -     0x7fff62127ffb  com.apple.spotlight.metadata.utilities (1.0 - 1191.51) <7CD28A81-F0D6-3575-8F83-3D45D53F72BB> /System/Library/PrivateFrameworks/MetadataUtilities.framework/Versions/A/MetadataUtilities
    0x7fff62128000 -     0x7fff621bafff  com.apple.gpusw.MetalTools (1.0 - 1) <60BE7793-D8DE-3DF1-94D7-503301EC1E72> /System/Library/PrivateFrameworks/MetalTools.framework/Versions/A/MetalTools
    0x7fff62364000 -     0x7fff6237ffff  com.apple.MobileKeyBag (2.0 - 1.0) <E9F2FF73-22D0-35B5-BD2C-9DD8FDB12BCC> /System/Library/PrivateFrameworks/MobileKeyBag.framework/Versions/A/MobileKeyBag
    0x7fff62390000 -     0x7fff6240cff7  com.apple.Montreal (1.0 - 42.15.8) <F7AAEEC2-B981-30C4-995F-4D98FB808984> /System/Library/PrivateFrameworks/Montreal.framework/Versions/A/Montreal
    0x7fff6240d000 -     0x7fff62437ff7  com.apple.MultitouchSupport.framework (2400.15 - 2400.15) <A2BB198C-0B1A-3988-8611-9A9BCCE650B5> /System/Library/PrivateFrameworks/MultitouchSupport.framework/Versions/A/MultitouchSupport
    0x7fff626a9000 -     0x7fff626b3fff  com.apple.NetAuth (6.2 - 6.2) <55DC741A-A01A-380C-B2D3-244241DA1F2C> /System/Library/PrivateFrameworks/NetAuth.framework/Versions/A/NetAuth
    0x7fff62f7e000 -     0x7fff62fd4fff  com.apple.OTSVG (1.0 - ???) <A0E0FC0B-B48F-3639-9C50-BAECC72988D5> /System/Library/PrivateFrameworks/OTSVG.framework/Versions/A/OTSVG
    0x7fff637a6000 -     0x7fff637abff3  com.apple.PIP (1.0 - 93) <09275433-CB08-3005-9842-454AE2B6DBEA> /System/Library/PrivateFrameworks/PIP.framework/Versions/A/PIP
    0x7fff64030000 -     0x7fff64136fff  com.apple.PencilKit (1.0 - 1) <30261DA0-5099-3ECE-8DF6-E2D15BFA2B5C> /System/Library/PrivateFrameworks/PencilKit.framework/Versions/A/PencilKit
    0x7fff64137000 -     0x7fff64146ff3  com.apple.PerformanceAnalysis (1.217 - 217) <8560F263-31F4-3CCA-84B1-30C296DC1A7D> /System/Library/PrivateFrameworks/PerformanceAnalysis.framework/Versions/A/PerformanceAnalysis
    0x7fff65cae000 -     0x7fff65cc0ff3  com.apple.PowerLog (1.0 - 1) <F921C10F-11EC-3D68-91FD-CA836F1B26CE> /System/Library/PrivateFrameworks/PowerLog.framework/Versions/A/PowerLog
    0x7fff660a7000 -     0x7fff660fefff  com.apple.ProtectedCloudStorage (1.0 - 1) <737DEC8B-342E-3BB2-AF69-D4428D467E4E> /System/Library/PrivateFrameworks/ProtectedCloudStorage.framework/Versions/A/ProtectedCloudStorage
    0x7fff660ff000 -     0x7fff6611dff7  com.apple.ProtocolBuffer (1 - 263) <C5AC21FB-74AD-3FC2-B231-B1376751BBAE> /System/Library/PrivateFrameworks/ProtocolBuffer.framework/Versions/A/ProtocolBuffer
    0x7fff662b1000 -     0x7fff662b4ff3  com.apple.QuickLookNonBaseSystem (1.0 - 1) <941AB8E3-BA18-326D-AA59-BA30FFC4C6AC> /System/Library/PrivateFrameworks/QuickLookNonBaseSystem.framework/Versions/A/QuickLookNonBaseSystem
    0x7fff662b5000 -     0x7fff662cbff3  com.apple.QuickLookThumbnailing (1.0 - 1) <AAF7A93C-5553-3476-B2F2-B8B1DA2BEF54> /System/Library/PrivateFrameworks/QuickLookThumbnailing.framework/Versions/A/QuickLookThumbnailing
    0x7fff662cc000 -     0x7fff66324f0f  com.apple.ROCKit (24 - 24) <5437F6F7-453F-3D75-9E87-D2A090D82D25> /System/Library/PrivateFrameworks/ROCKit.framework/Versions/A/ROCKit
    0x7fff663e5000 -     0x7fff663f1ff3  com.apple.xpc.RemoteServiceDiscovery (1.0 - 1336.201.2) <FB030135-1633-378F-A7A6-B1A81AD068A2> /System/Library/PrivateFrameworks/RemoteServiceDiscovery.framework/Versions/A/RemoteServiceDiscovery
    0x7fff66404000 -     0x7fff66427ffb  com.apple.RemoteViewServices (2.0 - 128) <68530B4D-B2C0-3271-941B-D9EA62095727> /System/Library/PrivateFrameworks/RemoteViewServices.framework/Versions/A/RemoteViewServices
    0x7fff66428000 -     0x7fff6643cfff  com.apple.xpc.RemoteXPC (1.0 - 1336.201.2) <1E00A78B-1934-39A0-8F35-48CBEB93D04C> /System/Library/PrivateFrameworks/RemoteXPC.framework/Versions/A/RemoteXPC
    0x7fff67293000 -     0x7fff672ddff7  com.apple.Safari.SafeBrowsing (606 - 606.1.36.1.9) <5ABFF535-18D9-395C-877F-66013774824D> /System/Library/PrivateFrameworks/SafariSafeBrowsing.framework/Versions/A/SafariSafeBrowsing
    0x7fff67d95000 -     0x7fff67eb4fff  com.apple.Sharing (1176.11 - 1176.11) <9881AEAD-5410-33F7-A852-770C7FE677C9> /System/Library/PrivateFrameworks/Sharing.framework/Versions/A/Sharing
    0x7fff68c66000 -     0x7fff68f16ff7  com.apple.SkyLight (1.600.0 - 336.80.6) <5F7D2312-0003-354C-82BC-DC346B1A98E6> /System/Library/PrivateFrameworks/SkyLight.framework/Versions/A/SkyLight
    0x7fff696e5000 -     0x7fff696f2fff  com.apple.SpeechRecognitionCore (5.0.21 - 5.0.21) <816EC315-3E76-37B7-A495-B4AE031DA439> /System/Library/PrivateFrameworks/SpeechRecognitionCore.framework/Versions/A/SpeechRecognitionCore
    0x7fff697af000 -     0x7fff69a17ffb  com.apple.spotlight.index (10.7.0 - 1191.51) <583CD37E-9C0E-3842-B2C8-B809F0A6DD6D> /System/Library/PrivateFrameworks/SpotlightIndex.framework/Versions/A/SpotlightIndex
    0x7fff6a553000 -     0x7fff6a5e0ff7  com.apple.Symbolication (10.0 - 64254.5) <7D5FB79E-1121-3DB0-9CBE-C023835ACE60> /System/Library/PrivateFrameworks/Symbolication.framework/Versions/A/Symbolication
    0x7fff6a5e1000 -     0x7fff6a5eaffb  com.apple.SymptomDiagnosticReporter (1.0 - 820.207.88) <0D7B57B7-8563-3B6D-9084-AA5A1340CAA8> /System/Library/PrivateFrameworks/SymptomDiagnosticReporter.framework/Versions/A/SymptomDiagnosticReporter
    0x7fff6aae9000 -     0x7fff6aaf6ff3  com.apple.TCC (1.0 - 1) <55C045F7-D8AB-3BE6-970B-9457FA78E7E3> /System/Library/PrivateFrameworks/TCC.framework/Versions/A/TCC
    0x7fff6ad65000 -     0x7fff6ae2cff7  com.apple.TextureIO (3.8.4 - 3.8.1) <F9D5F55D-9A33-326E-8B2F-B533CC91DD64> /System/Library/PrivateFrameworks/TextureIO.framework/Versions/A/TextureIO
    0x7fff6aee6000 -     0x7fff6aee7fff  com.apple.TrustEvaluationAgent (2.0 - 31.200.1) <BD0BE410-E172-3585-82B2-869A1FE43092> /System/Library/PrivateFrameworks/TrustEvaluationAgent.framework/Versions/A/TrustEvaluationAgent
    0x7fff6aeed000 -     0x7fff6b0a7fff  com.apple.UIFoundation (1.0 - 550.35) <1CAAA3AC-1477-3E24-B55C-07A704D7CA03> /System/Library/PrivateFrameworks/UIFoundation.framework/Versions/A/UIFoundation
    0x7fff6b0f6000 -     0x7fff6b0fcfff  com.apple.URLFormatting (59 - 59.34) <D104A904-5B18-368E-8290-35212094D9F5> /System/Library/PrivateFrameworks/URLFormatting.framework/Versions/A/URLFormatting
    0x7fff6bd95000 -     0x7fff6be7efff  com.apple.ViewBridge (400.1 - 400.1) <0BCCA232-710B-3F84-8341-A30F77B3A4E9> /System/Library/PrivateFrameworks/ViewBridge.framework/Versions/A/ViewBridge
    0x7fff6c2fe000 -     0x7fff6c56affb  libAWDSupportFramework.dylib (865) <054B6F72-B75B-3AFC-9E9C-9929C9634200> /System/Library/PrivateFrameworks/WirelessDiagnostics.framework/Versions/A/Libraries/libAWDSupportFramework.dylib
    0x7fff6c56b000 -     0x7fff6c57cfff  libprotobuf-lite.dylib (865) <B69A744C-4920-3587-A987-A0D349437F4B> /System/Library/PrivateFrameworks/WirelessDiagnostics.framework/Versions/A/Libraries/libprotobuf-lite.dylib
    0x7fff6c57d000 -     0x7fff6c5dfff7  libprotobuf.dylib (865) <7867D62B-1FDC-3F06-B234-4B6CE5D10602> /System/Library/PrivateFrameworks/WirelessDiagnostics.framework/Versions/A/Libraries/libprotobuf.dylib
    0x7fff6c5e0000 -     0x7fff6c626fff  com.apple.awd (1.0 - 930.11) <534B230C-8453-3F01-B6B8-4C1226D3F1E8> /System/Library/PrivateFrameworks/WirelessDiagnostics.framework/Versions/A/WirelessDiagnostics
    0x7fff6c699000 -     0x7fff6c69cfff  com.apple.dt.XCTTargetBootstrap (1.0 - 1) <63A533F6-988D-3FED-A1C7-20BC725A0D4B> /System/Library/PrivateFrameworks/XCTTargetBootstrap.framework/Versions/A/XCTTargetBootstrap
    0x7fff6cacd000 -     0x7fff6cacfff3  com.apple.loginsupport (1.0 - 1) <5F1E000D-0674-3413-AB3E-83F7974666FB> /System/Library/PrivateFrameworks/login.framework/Versions/A/Frameworks/loginsupport.framework/Versions/A/loginsupport
    0x7fff6ccf5000 -     0x7fff6cd08ffb  libAccessibility.dylib (2402.6.10.3) <3044BCB8-1470-3054-9FB6-3D88AA57115B> /usr/lib/libAccessibility.dylib
    0x7fff6cd89000 -     0x7fff6cdc1fff  libCRFSuite.dylib (41.15.4) <62EDD39F-6D1B-334B-A9A2-5800714255BB> /usr/lib/libCRFSuite.dylib
    0x7fff6cdc4000 -     0x7fff6cdcfff7  libChineseTokenizer.dylib (28.15.3) <8CD1C213-7F62-3F02-BFB1-D0A5EFF92AB0> /usr/lib/libChineseTokenizer.dylib
    0x7fff6cdd0000 -     0x7fff6ce5cff7  libCoreStorage.dylib (546.50.1) <F56AD958-416C-38EA-9829-DEAAB1F0C155> /usr/lib/libCoreStorage.dylib
    0x7fff6ce60000 -     0x7fff6ce61ff7  libDiagnosticMessagesClient.dylib (107) <C542CB3C-AA44-3D7F-B88C-79CC31B481AB> /usr/lib/libDiagnosticMessagesClient.dylib
    0x7fff6ce98000 -     0x7fff6d05bff7  libFosl_dynamic.dylib (18.3.2) <6EF1CB2A-2BDA-3458-B631-F794D72660FD> /usr/lib/libFosl_dynamic.dylib
    0x7fff6d0b1000 -     0x7fff6d0d0ffb  libMobileGestalt.dylib (645.200.76) <A2C32318-0E35-3963-B9B7-E1E92AD33BA6> /usr/lib/libMobileGestalt.dylib
    0x7fff6d0d1000 -     0x7fff6d0d1fff  libOpenScriptingUtil.dylib (178) <2EEBF84D-9E00-3570-AC0C-C49C8D25A8BF> /usr/lib/libOpenScriptingUtil.dylib
    0x7fff6d212000 -     0x7fff6d213ffb  libSystem.B.dylib (1252.200.5) <D5133811-9D66-3DEB-9521-0A67347C9A54> /usr/lib/libSystem.B.dylib
    0x7fff6d214000 -     0x7fff6d29cff7  libTelephonyUtilDynamic.dylib (3608) <05694AE8-9065-36CD-A03B-15D23D09414E> /usr/lib/libTelephonyUtilDynamic.dylib
    0x7fff6d29d000 -     0x7fff6d29efff  libThaiTokenizer.dylib (2.15.1) <A8235B04-F541-3856-BE2E-B58EE0483AD9> /usr/lib/libThaiTokenizer.dylib
    0x7fff6d2b1000 -     0x7fff6d2c7ffb  libapple_nghttp2.dylib (1.24.1) <B8D45114-3868-3154-BC35-22597E3E7D8A> /usr/lib/libapple_nghttp2.dylib
    0x7fff6d2c8000 -     0x7fff6d2f1ffb  libarchive.2.dylib (54.200.3) <B47C54A0-3A30-374A-BD99-2304B9B0EC82> /usr/lib/libarchive.2.dylib
    0x7fff6d2f2000 -     0x7fff6d371fef  libate.dylib (1.13.8) <C647A80F-6F80-3FDA-A9B4-92800999F963> /usr/lib/libate.dylib
    0x7fff6d375000 -     0x7fff6d375ff3  libauto.dylib (187) <01824E49-F2EF-3FC1-ABF3-782EFDF6CA17> /usr/lib/libauto.dylib
    0x7fff6d44d000 -     0x7fff6d45dff3  libbsm.0.dylib (39.200.18) <5E5098D0-F7B2-32A1-8038-E709F6718D4E> /usr/lib/libbsm.0.dylib
    0x7fff6d45e000 -     0x7fff6d46cfff  libbz2.1.0.dylib (38.200.3) <4EE3C5E8-BEF3-3910-A231-B1AE2B437E01> /usr/lib/libbz2.1.0.dylib
    0x7fff6d46d000 -     0x7fff6d4c4ff7  libc++.1.dylib (400.9.4) <D4AB366F-48A9-3C7D-91BD-41198F69DD57> /usr/lib/libc++.1.dylib
    0x7fff6d4c5000 -     0x7fff6d4dafff  libc++abi.dylib (400.17) <BA948A32-9024-3E55-98D4-18E31F6AED25> /usr/lib/libc++abi.dylib
    0x7fff6d4db000 -     0x7fff6d4dbff3  libcharset.1.dylib (51.200.6) <D998A58B-E4A8-3685-9A6A-43AFC28100EB> /usr/lib/libcharset.1.dylib
    0x7fff6d4dc000 -     0x7fff6d4ecffb  libcmph.dylib (6.15.1) <5D776FF6-DF7F-3EDD-B920-C07ED76C672B> /usr/lib/libcmph.dylib
    0x7fff6d4ed000 -     0x7fff6d505ffb  libcompression.dylib (52.200.13) <EA767836-CBDC-318D-AC14-963C90D6CC67> /usr/lib/libcompression.dylib
    0x7fff6d7b0000 -     0x7fff6d7c6fff  libcoretls.dylib (155.200.6) <6E68F922-752C-311F-B56D-EE391E6AE1F7> /usr/lib/libcoretls.dylib
    0x7fff6d7c7000 -     0x7fff6d7c8ff3  libcoretls_cfhelpers.dylib (155.200.6) <7300BA76-39D2-349E-9FB8-EBE5947A708A> /usr/lib/libcoretls_cfhelpers.dylib
    0x7fff6d967000 -     0x7fff6daf7ff3  libcrypto.35.dylib (22.200.4) <B4F83304-FB35-3CA5-8949-DE7D75B8A9D9> /usr/lib/libcrypto.35.dylib
    0x7fff6de2b000 -     0x7fff6de36ff7  libcsfde.dylib (546.50.1) <65E8F1F1-665A-381E-8932-D7CBA451991B> /usr/lib/libcsfde.dylib
    0x7fff6de3f000 -     0x7fff6de95ffb  libcups.2.dylib (462.9) <51E06E95-891F-3B88-A8C3-35B514C57239> /usr/lib/libcups.2.dylib
    0x7fff6dfcd000 -     0x7fff6dfcdfff  libenergytrace.dylib (17.200.1) <D62ED169-B91C-3CCB-ADF5-E66AE4007B51> /usr/lib/libenergytrace.dylib
    0x7fff6dfce000 -     0x7fff6dfe7ffb  libexpat.1.dylib (16.1.1) <D91D81FF-D190-36A7-B440-F4AEB4220C80> /usr/lib/libexpat.1.dylib
    0x7fff6dfff000 -     0x7fff6e004ff7  libgermantok.dylib (17.15.2) <9CBF0658-E83B-32E6-B674-3EE72D22C041> /usr/lib/libgermantok.dylib
    0x7fff6e005000 -     0x7fff6e00aff7  libheimdal-asn1.dylib (520.200.17) <58971629-3850-3905-A9A1-09FCF7A32815> /usr/lib/libheimdal-asn1.dylib
    0x7fff6e036000 -     0x7fff6e127ff7  libiconv.2.dylib (51.200.6) <3240A278-F537-3EC8-BE0C-983797520A50> /usr/lib/libiconv.2.dylib
    0x7fff6e128000 -     0x7fff6e38bffb  libicucore.A.dylib (62107.0.1) <EAE6FC43-3AD2-3A53-9F7A-4E5E5F66D006> /usr/lib/libicucore.A.dylib
    0x7fff6e3d8000 -     0x7fff6e3d9fff  liblangid.dylib (128.15.1) <F79B6250-C0B1-3E8E-851F-6CA33B4311A3> /usr/lib/liblangid.dylib
    0x7fff6e3da000 -     0x7fff6e3f2fff  liblzma.5.dylib (10.200.3) <3ADDFA63-F37A-3C9C-91E4-58EE3113B9A1> /usr/lib/liblzma.5.dylib
    0x7fff6e40a000 -     0x7fff6e4bafff  libmecab.1.0.0.dylib (779.15.23) <6A38FCDA-17CE-30C3-AB66-A714CF645384> /usr/lib/libmecab.1.0.0.dylib
    0x7fff6e4bb000 -     0x7fff6e6f8fff  libmecabra.dylib (779.15.23) <30E102AA-F3D3-3572-A1AE-1F2287DEF696> /usr/lib/libmecabra.dylib
    0x7fff6e8d0000 -     0x7fff6ec28fff  libnetwork.dylib (1229.200.109) <AD59D28C-CCB2-3B34-B904-8CCCEB2CF320> /usr/lib/libnetwork.dylib
    0x7fff6ecb9000 -     0x7fff6f43ffe7  libobjc.A.dylib (750) <2E868147-8818-359E-8CD7-A8B80665928F> /usr/lib/libobjc.A.dylib
    0x7fff6f452000 -     0x7fff6f456ffb  libpam.2.dylib (22.200.1) <8C419238-675A-3C41-B8D4-95E391CA630F> /usr/lib/libpam.2.dylib
    0x7fff6f459000 -     0x7fff6f48fff7  libpcap.A.dylib (79.200.4) <5939AB23-B2A9-3C03-B6C1-4F0E5A21D9FC> /usr/lib/libpcap.A.dylib
    0x7fff6f5a9000 -     0x7fff6f5c1ffb  libresolv.9.dylib (65.200.2) <0FEAEB01-B926-37FA-AB47-99BAC481C10B> /usr/lib/libresolv.9.dylib
    0x7fff6f613000 -     0x7fff6f614ffb  libspindump.dylib (266) <0E60D709-0A48-3905-ACD1-9DDE6FD8B476> /usr/lib/libspindump.dylib
    0x7fff6f615000 -     0x7fff6f7ecfe7  libsqlite3.dylib (274.20) <4434B695-BC65-30D6-AFED-1B6488DB3D2E> /usr/lib/libsqlite3.dylib
    0x7fff6fa79000 -     0x7fff6fa7cffb  libutil.dylib (51.200.4) <91EE9BF4-FB06-3260-B502-7EFDAD5AF59B> /usr/lib/libutil.dylib
    0x7fff6fa7d000 -     0x7fff6fa8afff  libxar.1.dylib (404) <4B4D0206-0B62-3E89-AD07-E7BB9E4DFA68> /usr/lib/libxar.1.dylib
    0x7fff6fa8f000 -     0x7fff6fb72fff  libxml2.2.dylib (32.6) <BFF70F01-6755-36B9-B7AA-724743E63503> /usr/lib/libxml2.2.dylib
    0x7fff6fb73000 -     0x7fff6fb9bff3  libxslt.1.dylib (16.1) <F191E8B9-7530-30CA-873B-2FA2BF2D6374> /usr/lib/libxslt.1.dylib
    0x7fff6fb9c000 -     0x7fff6fbaeffb  libz.1.dylib (70.200.4) <99A3D725-8388-38B4-B66C-5E9006E6F072> /usr/lib/libz.1.dylib
    0x7fff6fc1f000 -     0x7fff6fc23ff3  libcache.dylib (81) <FE21A7E9-DBEB-33AC-836B-785AD036ACF4> /usr/lib/system/libcache.dylib
    0x7fff6fc24000 -     0x7fff6fc2eff3  libcommonCrypto.dylib (60118.200.6) <78093D4F-91DB-35C8-981A-13375778B2E7> /usr/lib/system/libcommonCrypto.dylib
    0x7fff6fc2f000 -     0x7fff6fc36fff  libcompiler_rt.dylib (63.4) <A4D9CF37-D076-3CE9-95F1-DA89DA1601B6> /usr/lib/system/libcompiler_rt.dylib
    0x7fff6fc37000 -     0x7fff6fc40ff3  libcopyfile.dylib (146.200.3) <4BCDADBF-79F5-3829-B47D-64DA0D44BCBF> /usr/lib/system/libcopyfile.dylib
    0x7fff6fc41000 -     0x7fff6fcc5fff  libcorecrypto.dylib (602.200.50) <7AEC5B72-0B92-37E8-808B-6732DB714139> /usr/lib/system/libcorecrypto.dylib
    0x7fff6fd4b000 -     0x7fff6fd85ff7  libdispatch.dylib (1008.200.78) <B8962879-AD55-3CF0-9B0A-5F1D57D1E14B> /usr/lib/system/libdispatch.dylib
    0x7fff6fd86000 -     0x7fff6fdb5fff  libdyld.dylib (625.13) <4B16C209-83D4-3817-9B62-C2F7FFB23755> /usr/lib/system/libdyld.dylib
    0x7fff6fdb6000 -     0x7fff6fdb6ffb  libkeymgr.dylib (30) <A73AA788-C35C-3284-BFCA-95B1BBDF0CF3> /usr/lib/system/libkeymgr.dylib
    0x7fff6fdb7000 -     0x7fff6fdc3ff7  libkxld.dylib (4903.201.2) <EAF1CF8D-3843-33BE-8126-30994685B8F0> /usr/lib/system/libkxld.dylib
    0x7fff6fdc4000 -     0x7fff6fdc4ff7  liblaunch.dylib (1336.201.2) <43E6698E-155E-3EAE-BAFF-CA5FCB35325C> /usr/lib/system/liblaunch.dylib
    0x7fff6fdc5000 -     0x7fff6fdcafff  libmacho.dylib (917) <17BF7038-9C70-3EE1-9E96-3AE10D49669E> /usr/lib/system/libmacho.dylib
    0x7fff6fdcb000 -     0x7fff6fdcdff3  libquarantine.dylib (86.200.11) <C70DA995-0D6E-302C-A15E-F7F03A3857B4> /usr/lib/system/libquarantine.dylib
    0x7fff6fdce000 -     0x7fff6fdcfff3  libremovefile.dylib (45.200.2) <D74A307B-3DC7-3992-B16C-DACB8207BE13> /usr/lib/system/libremovefile.dylib
    0x7fff6fdd0000 -     0x7fff6fde7ff3  libsystem_asl.dylib (356.200.4) <EC9D8AD4-E5CB-3765-804A-9E1E9DC045D2> /usr/lib/system/libsystem_asl.dylib
    0x7fff6fde8000 -     0x7fff6fde8fff  libsystem_blocks.dylib (73) <26419398-C30C-30F1-B656-A92AFA9560F6> /usr/lib/system/libsystem_blocks.dylib
    0x7fff6fde9000 -     0x7fff6fe71fff  libsystem_c.dylib (1272.200.26) <3DEEE96E-6DF6-35AD-8654-D69AC26B907B> /usr/lib/system/libsystem_c.dylib
    0x7fff6fe72000 -     0x7fff6fe75ff7  libsystem_configuration.dylib (963.200.27) <02CC3996-B34E-333C-8806-AE2699D34424> /usr/lib/system/libsystem_configuration.dylib
    0x7fff6fe76000 -     0x7fff6fe79ff7  libsystem_coreservices.dylib (66) <254B6849-2C8F-302C-8616-B8324A11AB30> /usr/lib/system/libsystem_coreservices.dylib
    0x7fff6fe7a000 -     0x7fff6fe80ffb  libsystem_darwin.dylib (1272.200.26) <974E9EF7-DE72-34B7-B056-0A81C10DF8EB> /usr/lib/system/libsystem_darwin.dylib
    0x7fff6fe81000 -     0x7fff6fe87ff7  libsystem_dnssd.dylib (878.200.35) <FFC665AA-B257-35AD-BD8B-32FD42C2EEC1> /usr/lib/system/libsystem_dnssd.dylib
    0x7fff6fe88000 -     0x7fff6fed4ff3  libsystem_info.dylib (517.200.9) <0707C387-D7DE-372E-8FF1-3DE5C91932D6> /usr/lib/system/libsystem_info.dylib
    0x7fff6fed5000 -     0x7fff6fefcff7  libsystem_kernel.dylib (4903.201.2) <45FAA4C0-D553-34FD-ADF8-884886AE0D2A> /usr/lib/system/libsystem_kernel.dylib
    0x7fff6fefd000 -     0x7fff6ff48ff7  libsystem_m.dylib (3158.200.7) <43D1796B-954F-37D6-B1AC-9D80DF0655A2> /usr/lib/system/libsystem_m.dylib
    0x7fff6ff49000 -     0x7fff6ff6dff7  libsystem_malloc.dylib (166.200.60) <846F6898-117C-3427-A8FB-3772FFC2410B> /usr/lib/system/libsystem_malloc.dylib
    0x7fff6ff6e000 -     0x7fff6ff79ffb  libsystem_networkextension.dylib (767.200.40) <F84D5474-4DC1-3E1A-AE00-8CE9593278B4> /usr/lib/system/libsystem_networkextension.dylib
    0x7fff6ff7a000 -     0x7fff6ff81fff  libsystem_notify.dylib (172.200.21) <BCCB222F-DC64-3954-A836-DCCE6659CA5A> /usr/lib/system/libsystem_notify.dylib
    0x7fff6ff82000 -     0x7fff6ff8bfef  libsystem_platform.dylib (177.200.16) <B75B04AD-69FE-3ADE-84D2-C17972FC8F49> /usr/lib/system/libsystem_platform.dylib
    0x7fff6ff8c000 -     0x7fff6ff96fff  libsystem_pthread.dylib (330.201.1) <87A6B136-E423-3B6D-A58A-137F392D7D9D> /usr/lib/system/libsystem_pthread.dylib
    0x7fff6ff97000 -     0x7fff6ff9aff7  libsystem_sandbox.dylib (851.201.1) <FBA7E09B-F10F-3424-90EA-B4999B7FB461> /usr/lib/system/libsystem_sandbox.dylib
    0x7fff6ff9b000 -     0x7fff6ff9dff7  libsystem_secinit.dylib (30.200.13) <CBEAB62B-F0A0-342F-9878-CADC14A3CB0D> /usr/lib/system/libsystem_secinit.dylib
    0x7fff6ff9e000 -     0x7fff6ffa5ff7  libsystem_symptoms.dylib (820.207.88) <B6E22FA8-0F7B-36FD-9D99-284056D3CB47> /usr/lib/system/libsystem_symptoms.dylib
    0x7fff6ffa6000 -     0x7fff6ffbbff7  libsystem_trace.dylib (906.200.86) <7983ED77-18B5-39A5-BE19-AE4F2832ADEA> /usr/lib/system/libsystem_trace.dylib
    0x7fff6ffbd000 -     0x7fff6ffc2ffb  libunwind.dylib (35.4) <41222EF6-2233-3CF4-947A-15D48CB8C030> /usr/lib/system/libunwind.dylib
    0x7fff6ffc3000 -     0x7fff6fff3fff  libxpc.dylib (1336.201.2) <0A8747D1-33AA-37E1-B97A-BA9B95FE4E8C> /usr/lib/system/libxpc.dylib

External Modification Summary:
  Calls made by other processes targeting this process:
    task_for_pid: 0
    thread_create: 0
    thread_set_state: 0
  Calls made by this process:
    task_for_pid: 0
    thread_create: 0
    thread_set_state: 0
  Calls made by all processes on this machine:
    task_for_pid: 354
    thread_create: 0
    thread_set_state: 0

VM Region Summary:
ReadOnly portion of Libraries: Total=541.0M resident=0K(0%) swapped_out_or_unallocated=541.0M(100%)
Writable regions: Total=648.4M written=0K(0%) resident=0K(0%) swapped_out=0K(0%) unallocated=648.4M(100%)
 
                                VIRTUAL   REGION 
REGION TYPE                        SIZE    COUNT (non-coalesced) 
===========                     =======  ======= 
Accelerate framework               128K        2 
Activity Tracing                   256K        2 
CG backing stores                 1160K        3 
CG image                           660K       19 
CoreAnimation                     3104K       31 
CoreGraphics                         8K        2 
CoreImage                           92K       11 
CoreUI image data                 2252K       26 
CoreUI image file                  460K        8 
Foundation                           4K        2 
Kernel Alloc Once                    8K        2 
MALLOC                           231.8M       39 
MALLOC guard page                   32K        8 
MALLOC_LARGE (reserved)           1024K        2         reserved VM address space (unallocated)
MALLOC_NANO (reserved)           384.0M        2         reserved VM address space (unallocated)
Memory Tag 242                      12K        2 
Memory Tag 251                     136K        3 
STACK GUARD                       56.1M       21 
Stack                             17.6M       21 
VM_ALLOCATE                        124K       19 
__DATA                            54.2M      389 
__FONT_DATA                          4K        2 
__GLSLBUILTINS                    5176K        2 
__LINKEDIT                       226.7M       58 
__TEXT                           314.3M      376 
__UNICODE                          560K        2 
mapped file                       64.7M       24 
shared memory                      676K       15 
===========                     =======  ======= 
TOTAL                              1.3G     1065 
TOTAL, minus reserved VM space   980.0M     1065 

Model: MacBookPro13,3, BootROM MBP133.0247.B00, 4 processors, Intel Core i7, 2.6 GHz, 16 GB, SMC 2.38f7
Graphics: Intel HD Graphics 530, Intel HD Graphics 530, Built-In
Graphics: Radeon Pro 450, AMD Radeon Pro 450, PCIe
Memory Module: BANK 0/DIMM0, 8 GB, LPDDR3, 2133 MHz, 0x802C, 0x4D5435324C31473332443450472D30393320
Memory Module: BANK 1/DIMM0, 8 GB, LPDDR3, 2133 MHz, 0x802C, 0x4D5435324C31473332443450472D30393320
AirPort: spairport_wireless_card_type_airport_extreme (0x14E4, 0x15A), Broadcom BCM43xx 1.0 (7.77.61.1 AirPortDriverBrcmNIC-1305.2)
Bluetooth: Version 6.0.8f6, 3 services, 27 devices, 1 incoming serial ports
Network Service: Wi-Fi, AirPort, en0
USB Device: USB 3.0 Bus
USB Device: USB2.0 Hub
USB Device: 4-Port USB 2.0 Hub
USB Device: USB Keyboard
USB Device: iBridge
USB Device: USB3.0 Hub
USB Device: Mass Storage Device
USB Device: 4-Port USB 3.0 Hub
USB Device: 2519US3
USB Device: USB 10/100/1000 LAN
Thunderbolt Bus: MacBook Pro, Apple Inc., 37.1
Thunderbolt Bus: MacBook Pro, Apple Inc., 37.1
