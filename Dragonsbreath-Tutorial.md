This tutorial will teach you the basic functionality of Dragonsbreath. It assumes you have a passing knowledge of vanilla scripting - if not, check out [Avara's excellent tutorial](https://www.pokecommunity.com/showthread.php?t=416800) on the subject and check back when you're done. Subjects that are unchanged from vanilla scripting are not included.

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
You can use `MSGBOX_YESNO` to prompt the player for a boolean answer. Normally you'd use a `compare` and `goto_if_eq` statement after this, but in Dragonsbreath you have the `when` statement.
```dragonsbreath
script YesNoScript
  say "Ducks are the best, don't you think?$", MSGBOX_YESNO
  when yes
    say "Yes! You get it!$"
  when no
    say "Ugh.$"
```

Internally, `when` is just a shorthand for the `if` statement which we'll come to later. When allows for more natural english-feeling code, which is a major goal of Dragonsbreath, but you can also write the above script with `if` and `else`:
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