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
filters\size=13
filters\1\regexp="\\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2}[,.]\\d{3} FATAL"
filters\1\ignore_case=false
filters\1\fore_colour=red
filters\1\back_colour=white
filters\2\regexp="\\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2}[,.]\\d{3} ERROR"
filters\2\ignore_case=false
filters\2\fore_colour=white
filters\2\back_colour=red
filters\3\regexp="\\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2}[,.]\\d{3} WARN"
filters\3\ignore_case=false
filters\3\fore_colour=black
filters\3\back_colour=yellow
filters\4\regexp="\\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2}[,.]\\d{3} INFO"
filters\4\ignore_case=false
filters\4\fore_colour=blue
filters\4\back_colour=white
filters\5\regexp="\\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2}[,.]\\d{3} DEBUG"
filters\5\ignore_case=false
filters\5\fore_colour=dimgrey
filters\5\back_colour=white
filters\6\regexp="\\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2}[,.]\\d{3} TRACE"
filters\6\ignore_case=false
filters\6\fore_colour=dimgrey
filters\6\back_colour=white
filters\7\regexp="FATAL \\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2}[,.]\\d{3}"
filters\7\ignore_case=false
filters\7\fore_colour=red
filters\7\back_colour=white
filters\8\regexp="ERROR \\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2}[,.]\\d{3}"
filters\8\ignore_case=false
filters\8\fore_colour=white
filters\8\back_colour=red
filters\9\regexp="WARN \\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2}[,.]\\d{3}"
filters\9\ignore_case=false
filters\9\fore_colour=black
filters\9\back_colour=yellow
filters\10\regexp="INFO \\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2}[,.]\\d{3}"
filters\10\ignore_case=false
filters\10\fore_colour=blue
filters\10\back_colour=white
filters\11\regexp="DEBUG \\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2}[,.]\\d{3}"
filters\11\ignore_case=false
filters\11\fore_colour=dimgrey
filters\11\back_colour=white
filters\12\regexp="TRACE \\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2}[,.]\\d{3}"
filters\12\ignore_case=false
filters\12\fore_colour=dimgrey
filters\12\back_colour=white
filters\13\regexp=.*
filters\13\ignore_case=false
filters\13\fore_colour=lightseagreen
filters\13\back_colour=white
```

These filters add colors for matching lines in the log file
```
2020-03-19 08:00:37,958 ERROR - ..
2020-03-19 08:00:37,958 WARN - ..
2020-03-19 08:00:37,958 INFO - ..
```

[glogg]: https://glogg.bonnefon.org/