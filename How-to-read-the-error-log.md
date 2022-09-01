The Engine Simulator outputs error messages into the file "bin/error_log.log", and this log is crucial to understanding where you might have made a mistake if it crashes.

## Understanding the error log

Here's a typical log that you might see if you make a mistake when attempting to change engines:

```
main(3): error IO0010: Could not open file
main(7): error R0010: Undefined node type
```

Each line of the log is an individual error, and consists of three parts. Let's start with line number one, and break it down to understand it.

The first part of the line, `main(3)`, tells us that this error is in main.mr on line number 3.
The second part of the line, `error IO0010`, is the simulator's internal error code for this particular problem.
And finally, the third part of the line, `Could not open file`, tells us in plain English what the problem actually is.

If we break down the second line in the log as well, we can see that there's an additional problem in main.mr on line 7: Undefined node type.

Now that you know how to read the log file, let's have a look at what these messages actually mean, and how you might approach solving the problems behind them.

## Could not open file

This is probably the easiest one to understand. The Simulator could not open the file it was asked to open. This is usually caused by trying to import a file, but giving the wrong path or filename. Double check that the file is located where you think it is, and that its filename is correct.

## Undefined node type

This one is a bit more technical. A "node type" is just a named piece of code that can be used multiple times in the scripts, without having to copy and paste it. When The Simulator sees that you're trying to use a node, but doesn't actually have one with the name you entered, this error message appears.

The two most common causes of this error message are:
1. A missing import, meaning you haven't loaded the file that contains the node type you're trying to use.
2. A typo in the name, causing The Simulator to look for something other than you intended.

## Unexpected token

This error message pops up when The Simulator is reading a script file and encounters some text or characters in a place it didn't expect. This can happen if you forget to separate your arguments with commas, forget to end certain lines with semicolon, or accidentally put letters/numbers/special characters in a place you didn't intend to.

## Unresolved reference

An unresolved reference is a piece of text that is supposed to point to (reference) a certain value, but instead doesn't exist and therefore points to nothing. This can be a label that you forgot to create, or a typo in the name you've entered.

## Undefined member

This one is very similar to "Unresolved reference", but happens when the thing you're trying to access is part of an object. A common cause of this error message is attempting to use more wires in your distributor than what you have created in the "wires" object.

## Argument position out of bounds

Arguments to nodes can be passed either by name or by position, and this error message will show up when you've passed in more arguments than what a node accepts.