Error messages at start up can be a bit cryptic, so here is the start of a list with possible error messages and the respective solutions

If you get the following error on Linux (Debian Jessie in my case):

```
WARNING: Could not instantiate sidebar Browser: 
org.eclipse.swt.SWTError: No more handles [Unknown Mozilla path (MOZILLA_FIVE_HOME not set)]
	at org.eclipse.swt.SWT.error(Unknown Source)
	at org.eclipse.swt.browser.Mozilla.initMozilla(Unknown Source)
	at org.eclipse.swt.browser.Mozilla.create(Unknown Source)
	at org.eclipse.swt.browser.Browser.<init>(Unknown Source)
	at coral.CoralHeadServable.init(CoralHeadServable.java:95)
	at coral.CoralHead.build(CoralHead.java:134)
	at coral.CoralStart.main(CoralStart.java:33)

Problem starting Coral:
java.lang.RuntimeException: Could not instantiate Browser
	at coral.CoralHeadServable.init(CoralHeadServable.java:98)
	at coral.CoralHead.build(CoralHead.java:134)
	at coral.CoralStart.main(CoralStart.java:33)
Caused by: org.eclipse.swt.SWTError: No more handles [Unknown Mozilla path (MOZILLA_FIVE_HOME not set)]
	at org.eclipse.swt.SWT.error(Unknown Source)
	at org.eclipse.swt.browser.Mozilla.initMozilla(Unknown Source)
	at org.eclipse.swt.browser.Mozilla.create(Unknown Source)
	at org.eclipse.swt.browser.Browser.<init>(Unknown Source)
	at coral.CoralHeadServable.init(CoralHeadServable.java:95)
	... 2 more
```

It looks like libwebkitgtk-1.0-0 is to blame

```
sudo apt-get install libwebkitgtk-1.0-0
```

solved the problem for me (from: [https://groups.google.com/forum/#!topic/xmind/5SjPTy0MmEo]).