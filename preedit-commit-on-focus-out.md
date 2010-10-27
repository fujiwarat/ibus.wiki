Previous commits: <br />
[[http://github.com/fujiwarat/ibus/commit/8ee38642d8e0b861cf03d60374a3462de201d16a]] <br />
[[http://github.com/fujiwarat/ibus/commit/0211cdaa80721aac1aade8c76c90ace9c9ccce3d]] <br />
[[http://github.com/fujiwarat/ibus/commit/e4d02bb966788291168e51225aaeab24f80ff424]] <br />
[[http://github.com/fujiwarat/ibus/commit/ff8cdb6f36a6f1024c3295ca75be6c444209d407]]

Discussion Log:
<pre>
 8 03 17:20:50 &lt;phuang_&gt;	ping fujiwarat 
 8 03 17:21:03 &lt;fujiwarat&gt;	hi phuang_
 8 03 17:21:46 &lt;phuang_&gt;	Do you remember the preedit_mode
 8 03 17:22:16 &lt;phuang_&gt;	I mean commit preedit text when focus_out, or switch to other IME
 8 03 17:22:33 &lt;fujiwarat&gt;	Yes, we implemented for ibus-hangul.
 8 03 17:22:41 &lt;phuang_&gt;	right
 8 03 17:23:02 &lt;phuang_&gt;	Do you think if gtk im module should know it?
 8 03 17:24:01 &lt;phuang_&gt;	Chrome has a problem
 8 03 17:24:21 &lt;fujiwarat&gt;	Sorry, I'm not sure. why do you think gtk im module?
 8 03 17:24:28 &lt;phuang_&gt;	In chrome, all input boxes share one ic
 8 03 17:26:22 &lt;fujiwarat&gt;	Is your problem related with preedit_mode?
 8 03 17:26:25 &lt;phuang_&gt;	when you click an input box, chrome will call focus_out for current input box, and focus_in the ic for the new input box
 8 03 17:26:26 &lt;phuang_&gt;	And the preedit text will be committed into the new input box
 8 03 17:26:27 &lt;phuang_&gt;	because the input box bind with IC has been changed
 8 03 17:27:17 &lt;phuang_&gt;	yeah
 8 03 17:27:17 &lt;phuang_&gt;	the daemon or IME will commit the preedit text, when the ic has been focused out
 8 03 17:28:23 &lt;phuang_&gt;	Maybe if gtk im module know the preedit mode, gtk im context could commit preedit text by self
 8 03 17:29:26 &lt;phuang_&gt;	What do you think?
 8 03 17:30:33 &lt;fujiwarat&gt;	OK, the current implementation is for each engine. If your immodule implementation can set the mode by each engine, probably I think it's no problem while I may not understand your problem.
 8 03 17:35:09 &lt;fujiwarat&gt;	Do you mean in chrome OS, every engine needs the preedit commit if the focus is changed? In other platforms, I think the condition is not needed.
 8 03 17:36:29 &lt;phuang_&gt;	no.
 8 03 17:36:40 &lt;phuang_&gt;	Only some ime needs it
 8 03 17:37:05 &lt;fujiwarat&gt;	ok
 8 03 17:37:36 &lt;phuang_&gt;	But when chrome changes the focus from input box A to B, the text will be committed into the B
 8 03 17:37:43 &lt;phuang_&gt;	But it should be into A
 8 03 17:38:00 &lt;phuang_&gt;	the reason is A and B share the same ibus IC
 8 03 17:38:28 &lt;fujiwarat&gt;	ok
 8 03 17:39:03 &lt;fujiwarat&gt;	Do you mean global input-method is enabled?
 8 03 17:39:27 &lt;phuang_&gt;	It is not related global input method
 8 03 17:39:49 &lt;fujiwarat&gt;	ok, it seems chrome specific.
 8 03 17:39:53 &lt;krisna&gt;	I recommend to solve this problem in client side. 
 8 03 17:39:55 &lt;phuang_&gt;	Chrome browser and firebox share only one IC for all input boxes in web page]
 8 03 17:40:38 &lt;phuang_&gt;	So they will always switch IC from input box to another
 8 03 17:40:50 &lt;krisna&gt;	Client like chrome browser may call reset method before focus out.
 8 03 17:41:30 &lt;phuang_&gt;	yeah
 8 03 17:41:48 &lt;fujiwarat&gt;	ok
 8 03 17:41:52 &lt;phuang_&gt;	Does the reset cause committing preedit text?
 8 03 17:42:03 &lt;krisna&gt;	It depends on IME
 8 03 17:42:13 &lt;krisna&gt;	ibus-hangul will commit the last text. 
 8 03 17:42:14 &lt;phuang_&gt;	yeah
 8 03 17:42:18 &lt;phuang_&gt;	right
 8 03 17:42:47 &lt;phuang_&gt;	if hangul commits it, the problem will happen
 8 03 17:43:20 &lt;phuang_&gt;	because reset and focus_out calls do not wait the reply from the IME
 8 03 17:43:55 &lt;phuang_&gt;	So chrome will receive the commit text, after switching to the new input box
 8 03 17:44:18 &lt;krisna&gt;	I don't know inside of ibus framework. Is there any method which is synchronous? 
 8 03 17:44:24 &lt;fujiwarat&gt;	ok
 8 03 17:44:42 &lt;phuang_&gt;	most are async
 8 03 17:45:02 &lt;phuang_&gt;	But it could use sync mode by changing some code
 8 03 17:45:20 &lt;phuang_&gt;	but the sync method call will block the application
 8 03 17:45:26 &lt;krisna&gt;	Yes. 
 8 03 17:45:51 &lt;phuang_&gt;	especially, some IME does not reply the call immediately (sometime, the ime crashed)
 8 03 17:46:06 &lt;krisna&gt;	reset method can be sync method? 
 8 03 17:46:43 &lt;fujiwarat&gt;	I guess you might mean GtkIMContextClass->[focus_out|focus_in|reset] are called at first.
 8 03 17:47:07 &lt;phuang_&gt;	I want to avoid it. But if no other better solution, we have to do it
 8 03 17:47:19 &lt;phuang_&gt;	Sorry?
 8 03 17:48:15 &lt;phuang_&gt;	what do you mean?
 8 03 17:48:31 &lt;krisna&gt;	If we don't prefer sync method, implementing some code in client is unavoidable, I think. 
 8 03 17:49:14 &lt;phuang_&gt;	yeah
 8 03 17:51:03 &lt;fujiwarat&gt;	If I could understand your problem correctly, gtk immodule's funcsions are called at first and committing preedit text in ibus-daemon is too late. 
 8 03 17:51:51 &lt;fujiwarat&gt;	s/funcsions/functions/
 8 03 17:52:12 &lt;phuang_&gt;	right
 8 03 17:53:11 &lt;phuang_&gt;	So if in im context reset function, ibus could emit commit signal, it could resolve this problem
 8 03 17:53:23 &lt;phuang_&gt;	but im context needs the preedit mode
 8 03 17:53:51 &lt;phuang_&gt;	to decide the if commit the preedit text
 8 03 17:54:48 &lt;fujiwarat&gt;	Probably it's ok to change the implementation.
 8 03 17:55:25 &lt;phuang_&gt;	yeah
 8 03 17:55:36 &lt;phuang_&gt;	Do you think if it will cause other problems
 8 03 17:56:01 &lt;phuang_&gt;	when user presses ctrl + space to switch ime
 8 03 17:56:02 &lt;phuang_&gt;	?
 8 03 17:56:55 &lt;fujiwarat&gt;	Hmm.., I'm not sure. Probably I think we will need to test any changes. However myself will focus on xkb issues in this week.
 8 03 17:57:39 &lt;phuang_&gt;	OK
 8 03 17:57:55 &lt;phuang_&gt;	any progress about xkb 
 8 03 17:57:57 &lt;phuang_&gt;	?
 8 03 17:59:38 &lt;fujiwarat&gt;	I modified ibus-daemon to call libxklavier. Probably I'll contact you in this week.
 8 03 18:01:06 &lt;phuang_&gt;	ibus-daemon?
 8 03 18:01:39 &lt;phuang_&gt;	It is not good to make ibus-daemon dependence on X11
 8 03 18:02:45 &lt;fujiwarat&gt;	Currently ibus panel has no way to call X11 since it's python.
 8 03 18:03:24 &lt;phuang_&gt;	python has several lib to call c function
 8 03 18:03:56 &lt;phuang_&gt;	ctypes
 8 03 18:03:59 &lt;fujiwarat&gt;	OK, Another idea is ibus panel open lib directly without dbus.
 8 03 18:04:18 &lt;phuang_&gt;	I think
 8 03 18:04:47 &lt;phuang_&gt;	without dbus?
 8 03 18:06:31 &lt;fujiwarat&gt;	Yes, I mean python/site-packages/ibus/bus.py calls dbus if I try to use c libraries via ibus-daemon.
 8 03 18:08:38 &lt;phuang_&gt;	I don't know what is your mean
 8 03 18:10:06 &lt;fujiwarat&gt;	I mean currently if ibus panel uses c library, almost functions are called via dbus.
 8 03 18:11:37 &lt;phuang_&gt;	ibus panel could call libxklavier directly
 8 03 18:12:27 &lt;fujiwarat&gt;	OK, I will move the implementation to ibus panel.
 8 03 18:13:02 &lt;phuang_&gt;	thanks
 8 03 18:13:42 &lt;fujiwarat&gt;	thx
</pre>