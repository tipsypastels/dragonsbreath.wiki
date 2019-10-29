- [ask](#ask)
- [choose_randomly](#choose_randomly)
- [else](#else)
- [else_if](#else_if)
- [end](#end)
- [givemon](#givemon)
- [if](#if)
- [lock](#lock)
- [lockall](#lockall)
- [move_and_wait](#move_and_wait)
- [move](#move)
- [option](#option)
- [return](#return)
- [say](#say)
- [script](#script)
- [spawncamera](#spawncamera)
- [using_msgbox](#using_msgbox)
- [when](#when)

Remember that just because a command is not on the list doesn't mean you can't use it! See the notes on builtin and delegated commands on the wiki index.

## `ask`
`ask` is identical to `say` except that the msgbox is automatically set to `MSGBOX_YESNO`. See `say`.

## `choose_randomly`
`choose_randomly` provides an easy interface for random choices with equal likelihood. It's used like this:
```dragonsbreath
script MyRandomChoice
  choose_randomly
    say "hello$"
    say "goodbye$"
    option
     say "oh hello there\n"
     say "fancy seeing you here!$"
```
Each child of `choose_randomly` will become one of the random options. If you need an option that's more than one line, you can wrap it in the `option` command which will transform it into a single choice. `choose_randomly` is transpiled into a call to `random` and `switch`.

## `else`
Else takes no parameters and must have children. Technically speaking, else does nothing at all - its children appear unchanged in the output. This is because `if` and `elseif` transpile to `goto_if_*` calls, so the else case does not need to be wrapped in any special way.

## `else_if`
See `if`. Aliased as `elif`.

## `end`
End takes no parameters and no children. It immediately crashes the transpiler when used, as a reminder that Dragonsbreath does not use `end` statements to delimit scripts, but instead delimits on whitespace.

## `givemon`
Givemon works identically to its use in Pokeemerald, except that it will assume `ITEM_NONE` as the third value if it is not specified.

## `if`
If takes one parameter, which must be of type `eq`/`ge`/`gt`/`le`/`lt`. It must have children. If the left side of the conditional is of type `token`, it will assume that is a buffer or check command and output it onto the line before. For example:
```dragonsbreath
if checkplayergender is FEMALE
  code_here
```
becomes
```pokeemerald
checkplayergender
compare VAR_RESULT, FEMALE
goto_if_eq whatever_the_script_name_is
```
In this way you can write one-line if statements with buffered commands. Of course, you don't have to do this, and I actually prefer not to because I like my code to read like English. If you want to aim for that, you can write:
```dragonsbreath
checkplayergender
if it is FEMALE
  code_here
```
This compiles into the exact same result as above.

It's important to note that `if` is transpiled into `goto_if_*`, *not* `call_if_*`. This means any statements after the conditional block will not be run if the body of the if is evaluated. I chose this because it seems to match the typical structure of Pokeemerald scripts, but it's very different from real programming languages - if statements do not typically halt the execution of code after them just by evaluating true. I am open to feedback on this. If someone can think of a way to get simple if/else_if/else chains working with `call_if_*` within the limits of Pokeemerald's scripting (which this of course has to transpile to) I think I'd switch to it.

## `lock`
Lock functions identically to its usage in Pokeemerald, with one exception: if lock is passed children (which is optional), it will automatically add `release` at the end of those children in the final output. For example:
```dragonsbreath
lock
  hello
```
Will become:
```pokeemerald
lock
hello
release
```
Otherwise, you can use lock and release normally and not pass children to them.

## `lockall`
Same semantics as `lock`, but with `lockall` and `releaseall`. See `lock`.

## `move_and_wait`
Same as `move`, but automatically adds a `waitmovement` at the end with the event ID in question. See `move`.

## `move`
Move is Dragonsbreath's version of applymovement. It takes one parameter, the id of the event to move. To move the player, you can use `move player`. There is also `move camera` (but see `spawncamera` below). Move must have children, and those children are the movement commands in question. For example:
```dragonsbreath
script MyMovement
  move 1
    walk_up
    walk_right
```
Do not add `step_end` at the end of your movement - it is added automatically.

## `option`
`option` is used as part of `choose_randomly` to create a single random choice that has multiple lines. It takes no parameters and must have children. See `choose_randomly` for an example.

## `return`
`return` is unchanged from its meaning in Pokeemerald. However, it's worth noting - if `return` is the final command of a script, Dragonsbreath will not insert the final `end`.

## `say`
Say is the simplest way to output text. Instead of having to create a separate text script and `msgbox` to it, it allows you to write text inside the normal flow of the script. Say takes one parameter of type string, and one optional parameter of type constant. It cannot have children.

If you pass in a second parameter, it will become the msgbox type, such as `MSGBOX_SIGN`. If you leave it out, it will default to `MSGBOX_DEFAULT`.

Say does not automatically insert end-of-line symbols like $, \n, \p, etc. For now you must do that manually as in Pokeemerald.

If multiple `say` commands are grouped together side-by-side, they will appear in the same text script in the final output, rather than all getting their own text scripts. This is called "command bundling". A quick example:
```dragonsbreath
script My_Script
  say "Hello\n"
  say "World$"
```
This will output:
```pokeemerald
MyScript::
  msgbox _MyScript_Subscript_Text_0, MSGBOX_DEFAULT
  end

_MyScript_Subscript_Text_0:
  .string "Hello\n"
  .string "World$"
```

## `script`
`script` is the top-level command. It takes one parameter (a token) and must have children. All other Dragonsbreath code must be yielded to a script. Don't add `end` to the end of your scripts - Dragonsbreath knows to add that for you.

## `spawncamera`
`spawncamera` transpiles into `special SpawnCameraObject`. It takes no parameters and must have children - after those children are transpiled, it will automatically add `special RemoveCameraObject` to clean up.  For example:
```dragonsbreath
script MovingCamera
  spawncamera
    move camera
      walk_up 2
```
Becomes:
```pokeemerald
MovingCamera::
  special SpawnCameraObject
  applymovement EVENT_OBJ_ID_CAMERA, _MovingCamera_Subscript_Movement_0
  special RemoveCameraObject
  end

_MovingCamera_Subscript_Movement_0:
  walk_up
  walk_up
  step_end
```

## `using_msgbox`
`using_msgbox` takes one parameter (a constant) and must have children. This command is useful if you want to group together a series of nonstandard `say` commands with a msgbox other than `MSGBOX_DEFAULT`. For example, instead of writing:
```dragonsbreath
say "Hello\n", MSGBOX_SIGN
say "this is\l", MSGBOX_SIGN
say "a sign.$", MSGBOX_SIGN
```
You can write:
```dragonsbreath
using_msgbox MSGBOX_SIGN
  say "Hello\n"
  say "this is\l"
  say "a sign.$"
```
Note that the effect of setting the current messagebox *only applies to the commands yielded to it*. Do not rely on `uisng_msgbox` setting the default messagebox for other parts of the script - any code that relies on `using_msgbox` should be a child of it.

## `when`
`when` is a shorthand for `if` when comparing against `VAR_RESULT` (aka `it` in Dragonsbreath). `when 1` is identical to `if VAR_RESULT == 1`. You can also use when as a substitute for `else_if`.