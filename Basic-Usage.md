----
Basic Command
----

SharpMake is built to be simple to use, but still have powerful commands for those who needs it.<br>
To execute an target build from an Makefile simply run: `smake (target)`. _(Where `target` is the name of the target you want to build)._<br>
You can choose to run `smake` without any `target` parameters, if you want to execute the default target build.<br>

Example:
```
smake                           # Executes the default target
smake clean                     # Executes the target 'clean'
```

----
Basic Parameters
----

If you have multiple Makefiles in one root directory the `--makefile (file)` flag allows you to select the Makefile you want to execute.<br>
Example:
```
smake --makefile foo           # loads the makefile 'foo'
smake --makefile bar           # loads the makefile 'bar'
# You can combine parameters!
smake clean --makefile foo     # loads the makefile 'foo' and executes target 'clean'
smake clean --makefile bar     # loads the makefile 'bar' and executes target 'clean'
```
----

If you want to specify a non-default executable name, the `--out` flag allows you to specify the output file.<br>
Example:
```
smake --out foo               # sets output file to be 'foo'
smake --out bar               # sets output file to be 'bar'
```
---

If you want to clean a build directory (wipe it for files), the `clean` flag will run the cleaning sequence.<br>
Example
```
smake --clean                 # cleans the set output directory.
```