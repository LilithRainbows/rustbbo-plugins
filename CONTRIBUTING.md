# Publishing a plugin

1. Your plugin is one folder in `plugins/`. Do not change anything outside of it.
2. `cargo plugin check` has to pass, and it also runs your tests. The pull request runs it again.
3. Commit its `Cargo.lock`, so that it is built with the versions you used.
4. Raise the `version` of its `Cargo.toml` every time you change it: only the plugins with a new version are built and published.
5. Say who made it in `authors`: a name, never an email. Players see it before installing.
6. If you fill `news`, add an entry for each new version.

An example goes in `examples/` instead. It is code to read and copy: it is not built here and never appears in the client. It teaches
one thing with little code, and its README says which.

## Its icon

It is the first thing a player sees of your plugin. Draw it on 40 by 40 real pixels, with a dark outline and flat tones: no
gradients, no shine, no blurred edges, and never a picture made smaller or a small one enlarged.

If you use Claude, ask it for the icon inside of this repository: the skill in
[`.claude/skills/plugin-icon`](.claude/skills/plugin-icon/SKILL.md) tells it how, and has the tools to draw it and to check it.

## What is looked at

- **It does what it says.** The description and the README tell a player what to expect.
- **It asks for what it needs.** Its `Cargo.toml` declares its permissions, better with why, and `cargo plugin check`
  says which ones are missing or not used. The client compares them with the program and shows them before installing it.
- **It is open about what it repeats.** What goes on by itself in the name of the player, such as speaking or using furni,
  has the permission `automation`, with a reason that says what it repeats and how it is stopped.
- **It does not get things for free.**
- **It is yours.** Pictures and code you may share. Say where they come from if they are not yours.
- **It can be read.** The code is reviewed by a person: names and files in English, few dependencies, no `build.rs`,
  nothing downloaded while it is built. The texts for the player can be in any language.
- **It has no comments.** The names, the types and the tests say what the code does: no `//`, `/* */` or `//!`, and no `///` to explain
  a type, a field or a function. The line with `///` of a command, a key, a menu or a `#[tool]` and its input is not a comment:
  the player or the AI reads it. Write another only for something the code cannot say and somebody would undo without knowing
  it, such as a workaround, in one line.

## After it is accepted

It is built from the code of this repository, never from a file somebody sends, and the list with the hash of every plugin
is signed. The client only installs what matches that list.
