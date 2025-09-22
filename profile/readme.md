# NeoHotkey

NeoHotkey tries to bring the features of [AutoHotkey](https://autohotkey.com) without any of the baggage.

AutoHotkey (AHK) is an automation-focused scripting language.
It's Windows-only, its syntax leaves much to be desired, and its implementation is a big mess of hard-to-read C++ code.
Put simply, it's a great idea, implemented in a less-than-ideal way. It's a [bodge](https://youtu.be/lIFE7h3m40U).

NeoHotkey (NHK) is an attempt to reinvent AutoHotkey in a way that makes it easier to maintain and easier to use.
NHK uses a much more sensible syntax, removes all the legacy code, and works on Windows, MacOS, and Linux.

## What is NeoHotkey exactly?
Currently, not so much. But in the future, NeoHotkey will be fully-featured scripting language with a focus on automation.

A NeoHotkey scirpt will go through a few different steps when executed, and while AutoHotkey heavily couples them together,
NeoHotkey intentionally separates them into individual projects or parts of projects.
These steps are:
1.  Parsing: The script's source code needs to be read and understood by the computer – that's called parsing.
    There will be one parser for NeoHotkey scripts, and there might even be another parser for AutoHotkey scripts,
    in order to convert them to NeoHotkey seemlessly.
2.  Interpreting: The commands written in the script need to be executed. Variables need to be created and updated,
    if-statements need to branch, loops need to repeat, etc.
3.  Executing: When a script wants to send a keystroke, a lot of platform-specific work needs to be done to make that happen.
    This is by far the most difficult part of the project, which is why we're starting with it.
    Every feature that interacts with platform APIs will have to be implemented at least 3-4 times (once per platform).
    It's like painting the same picture 4 times – with pencils, watercolor, oil paint, and an air brush –
    and trying to make them look exactly the same.
    It's tedious work and it requires going back and forth on things you thought you were already done with.

This last part, executing, will be handled by [`libautomate`](https://github.com/NeoHotkey/libautomate).
It's a C-compatible library that can be used by any programmer to implement automation features into their software.
