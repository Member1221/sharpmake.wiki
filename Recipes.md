----
About Recipes
----

Recipes are used to run commands before and after a build, recipes are defined in the makefile as `recipe_data` as a child of `recipes`.<br>
Example:
```json
"recipes":[{
    "recipe_data":[{
        "Put recipe data here"
    }]
}]
```
----

SharpMake will by default run recipes with the same name as their parent target. Recipe names are set via the `recipe_name` tag.<br>
You can tell SharpMake that a given target should only run a recipe by setting the `command_only` tag to true.<br>
Example:
```json
"recipes":[{
    "command_only": true,
    "recipe_name": "default",
    "recipe_data":[{
        "Put recipe data here"
    }]
}]
```

----
Recipe Data
----

Recipe data is bulks of commands and arguments that makes up the recipe. Recipe data can be marked as `pre` or `post`, by setting the tag `is_post` to a boolean value. `true` if it's post, `false` if it's pre.<br>
To set a given command set the `command` tag to a command **(WITHOUT ARGUMENTS)**, thereafter you can put the arguments into the `arguments` tag.<br>
Example:
```json
"recipes":[{
    "command_only": true,
    "recipe_name": "default",
    "recipe_data":[{
        "command": "echo",
        "arguments": "foo",
        "is_post": false
    },
    {
        "command": "smake",
        "arguments": "clean",
        "is_post": true
    }]
}]
```
Above examples output would be:
```
user@hostname:~/code/$ smake
[INFO] Loading Makefile...
[INFO] Running pre-recipes for default...
foo
[INFO] Command-only recipe rules, skipping building steps.
[INFO] Running post-recipes for default...
[INFO] Loading Makefile...
[INFO] Running pre-recipes for clean...
[INFO] Loading Makefile...
[INFO] Cleaning build/...
[INFO] Command-only recipe rules, skipping building steps.
# Target 'clean' will run here
```