This tutorial will teach you the basic functionality of Dragonsbreath. It assumes you have a passing knowledge of vanilla scripting - if not, check out [Avara's excellent tutorial](https://www.pokecommunity.com/showthread.php?t=416800) on the subject and check back when you're done. Subjects that are unchanged from vanilla scripting are not included.

## Preface: Syntax and Yielding
All lines in Dragonsbreath follow this syntax

`[command] [parameters separated by commas...]`

There are **no** exceptions to this rule, though you'll see a few things that might seem like exceptions. We'll get to them later.

Dragonsbreath is also whitespace delimited. Commands indented more than the lines before them are the "children" of the last line with a lower indent. When a command accepts children and uses them in its output, we say it "yields". When a command is passed as a child to another command, we say it "is yielded".

In this simple example: 
```dragonsbreath
script MyScript
  checkplayergender
  if it is FEMALE
    say "Hey sister!$"
  else
    say "Girls only!$"
```

The `script` is the root command of Dragonsbreath, and all other commands must be yielded to it. `checkplayergender`, `if`, and `else` are direct children of `script`, and `if` and `else` each have their own direct children of `say`. Simple, right?

By the way, you might think syntax like `if it is FEMALE` breaks the rules of the language. That's not one command followed by several parameters separated by commas! Actually, it is - see the [list of types](https://github.com/tipsypastels/dragonsbreath/wiki/List-of-types).

### Text Scripts
The simplest script to output text looks like this:
```dragonsbreath
script SayHello
  lock
    faceplayer
    say "Hello, {PLAYER}$"
```
Things to note here:
- **`lock`** functions as an optionally yielding command in Dragonsbreath - the output will automatically include `release` after the end of `lock`'s children. If you're not into that, you can just use `lock` and `release` normally.
- **`say`** is a Dragonsbreath shortcut for creating a text script and calling it with a `msgbox` command. It takes a second parameter for the type of msgbox (e.g. `MSGBOX_SIGN`) but defaults to `MSGBOX_DEFAULT`.

## Question Prompts
You can use `ask` to prompt the player for a boolean answer. Normally you'd use a `compare` and `goto_if_eq` statement after this, but in Dragonsbreath you have the `when` statement.
```dragonsbreath
script YesNoScript
  ask "Ducks are the best, don't you think?$"
  when 1
    say "Yes! You get it!$"
  else
    say "Ugh.$"
```
For the curious, `ask "question"` is just a shorthand for `say "question", MSGBOX_YESNO`. Also, `when` is just a shorthand for the `if` statement which we'll come to later. When allows for more natural english-feeling code, which is a major goal of Dragonsbreath, but you can also write the above script with `say`, `if` and `else`:
```dragonsbreath
script YesNoScriptVerbose
  say "Ducks are the best, don't you think?$", MSGBOX_YESNO
  if VAR_RESULT is 1
    say "Yes! You get it!$"
  else
    say "Ugh.$"
```

## Random
It's often useful to have scripts with random branching. Normally this would be done with the `random` and `switch` statements. In Dragonsbreath, you have the `choose_randomly` statement to allow you to create random choices inline.
```dragonsbreath
script GuyWhoCantMakeUpHisMind
  choose_randomly
    say "My favourite colour is red!$"
    say "My favourite colour is blue!$
    say "My favourite colour is green!$" 
```
`choose_randomly` compiles into a `switch` statement where every command yielded to it is one of the available options - an NPC with this script will, naturally, say a random one of those three strings each time they are spoken to.

You may also want to use `choose_randomly` for more complex behavior, such as having multiple `say` commands be the result of each random option. In this case, you can use the `option` command:
```dragonsbreath
script GuyWhoCantMakeUpHisMindAndWantsToTalkkAboutIt
  choose_randomly
    option
      say "My favourite colour is red!\n"
      say "Do you also like red?$"
    option
      say "My favourite colour is blue!\n"
      say "Do you also like blue?$"
    option
      say "My favourite colour is green!\n"
      say "Do you also like green?$"
```
`option` groups all commands yielded to it into a single choice. You can mix `option` with other single commands inside a `choose_randomly`.

## Movement
Movement is done using the `move` command and an event id. Like so:
```dragonsbreath
script MoveUp
  move 1
    walk_up
```
`1` is the event id to move. All movement commands must be yielded to `move`. Do not add `step_end` after your movement - Dragonsbreath will do that for you. To move the player, Dragonsbreath provides `move player` and for the camera, you can use `move camera`.

Movement does not typically cause the script to pause while it happens. To do that, use the `move_and_wait` command instead of `move`.

### *Aside: Moving the camera
Before you can move the camera, you must spawn a camera object. In Pokeemerald this is done with `special SpawnCameraObject`. Dragonsbreath provides `spawncamera` as a shorthand.
```dragonsbreath
script MovingCamera
  spawncamera
    move camera
      walk_up 2
```
Note that like `lock`, `spawncamera` works by automatically adding the cleanup (in this case `special RemoveCameraObject`) after the children passed to it. You cannot use `spawncamera` as a standalone command.

## Conditions
`if`, `else_if`, and `else` should be pretty intuitive if you have ever programmed before.
```dragonsbreath
script TalkativePokemonTrader
  say "...anyways here's your Pokemon!$"
  getpartysize
  if it is 6
    say "Uh oh! I'm afraid you're full up there!$"
  else_if it is 5
    say "Wow, lucky, you're almost full up on space.$"
    givemon SPECIES_PSYDUCK, 5
  else
    givemon SPECIES_PSYDUCK, 5
```
Note that the parameter to `if` and `else_if` must always be a single conditional type (see [List of types](https://github.com/tipsypastels/dragonsbreath/wiki/List-of-types))

## The end?
For now at least.