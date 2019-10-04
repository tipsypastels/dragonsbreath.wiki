While attempting to be more expressive than ordinary scripting in Pokeemerald, Dragonsbreath still has a very simple syntax and should be very easy to learn for that reason. If you feel any feature of the language is inherently unintuitive, please open a pull request! Let's take a quick tour:

### Part 0: Syntax

All lines in Dragonsbreath follow this syntax

`[command] [parameters separated by commas...]`

There are **no** exceptions to this rule, though you'll see a few things that might seem like exceptions. We'll get to them later.

### Part 1: Yielding

Dragonsbreath is also whitespace delimited. Commands indented more than the lines before them are the "children" of the last line with a lower indent. When a command accepts children and uses them in its output, we say it "yields". When a command is passed as a child to another command, we say it "is yielded".

In this simple example: 
```dragonsbreath
script MyScript
  checkplayergender
  if it is FEMALE
    say "Hey girl!$"
  else
    say "Girls only!$"
```

The `script` is the root command of Dragonsbreath, and all other commands must be yielded to it. `checkplayergender`, `if`, and `else` are direct children of `script`, and `if` and `else` each have their own direct children of `say`. Simple, right?

By the way, you might think syntax like `if it is FEMALE` breaks the rules of the language. That's not one command followed by several parameters separated by commas! Actually, it is - see the list of types linked below.

### Part 2: Builtins and Delegated Commands

You're probably familiar with scripting in Pokeemerald and recognized that `script`, `if`, `else`, and `say` are not commands that exist in that language, which instead forces you to use the much less expressive `ScriptName::`, `goto_if_eq`, and `msgbox`. These commands are called *builtins* - commands that are hardcoded into the Dragonsbreath transpiler and have a special conversion process that takes them and outputs Pokeemerald-compatible code.

`checkplayergender`, on the other hand, is *not* a builtin. It already exists in Pokeemerald, and has no special behavior in Dragonsbreath - we call this a *delegated* command. When Dragonsbreath sees a command it doesn't recognize as a builtin, it simply copy-and-pastes it unchanged into the final output. Because of that, it cannot validate parameters or usage at all - it is up to you to ensure that your usage of `checkplayergender` or other delegated commands is correct or you may experience Pokeemerald build errors.

By the way, *not every command that already exists in Pokeemerald is delegated* - for example, `lock` is a builtin with customized behavior in Dragonsbreath. In this way, some Pokeemerald commands are overridden in Dragonsbreath to permit additional functionality. However, we strive to always keep the original functionality intact as well. For info on lock, see its entry in the documentation linked below.

Delegated commands also allow you to use any custom commands you've added to your fork of Pokeemerald in this manner.

Footnote: The parameters to delegated commands are still converted in the final output. For example, `it` will always be converted to `VAR_RESULT` even if used as a parameter to a delegated command. However, you could misuse this by attempting to pass a composite type like `eq` to a delegated command, which would become JavaScript's weird object stringification `[object Object]` in the output and fail in the Pokeemerald build step. With great power comes great responsibility. For more information on types see list of types below.

### Cool, you've got the basics. Now check out:
- [List of types](https://github.com/tipsypastels/dragonsbreath/wiki/List-of-types)
- [List of builtin commands](https://github.com/tipsypastels/dragonsbreath/wiki/List-of-builtin-commands)