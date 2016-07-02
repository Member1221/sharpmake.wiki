----
Basic Command
----

SharpMake is built to be simple to use, but still have powerful commands for those who needs it.<br>
To execute an target build from an Makefile simply run: `smake (target)`. _(Where `target` is the name of the target you want to build)._<br>
You can choose to run `smake` **without** any `target` parameters if you want to execute the default target build.<br>
Example:
```
smake
smake clean
```

----
Basic Parameters
----

If you have multiple Makefiles in one root directory the `--makefile (file)` flag allows you to select the Makefile you want to execute.<br>
Example:
```
smake --makefile foo
smake --makefile bar
# You can combine parameters!
smake clean --makefile foo
smake clean --makefile bar
```
----

If you want to specify a non-default executable name, the `--out` flag allows you to specify the output file.<br>
Example:
```
smake --out foo
smake --out bar
```