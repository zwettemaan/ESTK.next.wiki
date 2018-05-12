Another approach to work around the pending demise of ExtendScript Toolkit is to write a re-compiler in ExtendScript.

This recompiler would take a .jsx file, and convert it into an 'instrumented' .jsx file

For example, the script
```
a = 1;
b = a + 12;
```

would be recompiled to (this is made up, just to show the idea):
```
_ESNX_.setVal("a",1);
_ESNX_.setLine(1);
a = 1;
_ESNX_.setVal("b",_ESNX_.getVal("a + 12"));
_ESNX_.setLine(2);
...
```

The setLine calls would interact with the user if there is a breakpoint on that line. If there is a breakpoint, the script is frozen into a holding pattern (e.g. an input command, a tight loop,...) and inspection is done via eval(...) into the live, frozen script.

Such recompiler would be a bit similar to how TypeScript and so on are done: they compile more complex ...Script languages down to less complex ...Script languages.

For debugging, you'd run your script with a 'ESTK.next' tool which would recompile the .jsx into an instrumented .jsx. This instrumented .jsx would then be run normally in the application's ExtendScript engine, and the debugger/stepper/inspecter would be 'grafted on' to the data provided by the `_ESNX_` module.
