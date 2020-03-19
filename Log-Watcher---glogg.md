I tried many (free) log watcher tools for Windows, and IMO, [glogg] is a good one.

[There is no "portable version"](https://github.com/nickbnf/glogg/issues/19) but from my experience you can just copy/paste the installed folder anywhere on any Windows machine it will work.

# Add colors to [glogg]

Out of the box, no color is highlighted in the log file. You will have to add the colors filters one by one in the menu **Tools > Filters**.

But here is a quick way to add all the filters at once:

* Step 1 (Important): Close all the running **[glogg]** instances.
* Step 2: Modify the file `C:\Users\your_login_windows\AppData\Roaming\glogg\glogg.ini`

Add / modify the following part
```
[FilterSet]
version=1
filters\size=7
filters\1\regexp="\\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2},\\d{3} FATAL"
filters\1\ignore_case=false
filters\1\fore_colour=red
filters\1\back_colour=white
filters\2\regexp="\\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2},\\d{3} ERROR"
filters\2\ignore_case=false
filters\2\fore_colour=white
filters\2\back_colour=red
filters\3\regexp="\\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2},\\d{3} WARN"
filters\3\ignore_case=false
filters\3\fore_colour=black
filters\3\back_colour=yellow
filters\4\regexp="\\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2},\\d{3} INFO"
filters\4\ignore_case=false
filters\4\fore_colour=blue
filters\4\back_colour=white
filters\5\regexp="\\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2},\\d{3} DEBUG"
filters\5\ignore_case=false
filters\5\fore_colour=dimgrey
filters\5\back_colour=white
filters\6\regexp="\\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2},\\d{3} TRACE"
filters\6\ignore_case=false
filters\6\fore_colour=dimgrey
filters\6\back_colour=white
filters\7\regexp=.*
filters\7\ignore_case=false
filters\7\fore_colour=lightseagreen
filters\7\back_colour=white
```

These filters add colors for matching lines in the log file
```
2020-03-19 08:00:37,958 ERROR - ..
2020-03-19 08:00:37,958 WARN - ..
2020-03-19 08:00:37,958 INFO - ..
```

[glogg]: https://glogg.bonnefon.org/