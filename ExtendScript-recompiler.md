Another approach to work around the pending demise of ExtendScript Toolkit is to write a re-compiler in ExtendScript.

This recompiler would take a .jsx file, and convert it into an 'instrumented' .jsx file

For example, the script
```
a = 1;
b = a + 12;
```

would be recompiled to (this is made up, just to show the idea):
```
_ESTKNXT_.setLine(1);
_ESTKNXT_.snapshotVarSpace();
_ESTKNXT_.breakBefore();
a = 1;
_ESTKNXT_.setLine(2);
_ESTKNXT_.snapshotVarSpace();
_ESTKNXT_.breakBefore();
b = a + 12;
_ESTKNXT_.setLine(3);
_ESTKNXT_.snapshotVarSpace();
_ESTKNXT_.breakBefore();
```

where the added code interacts with a debugger or inspector which can be written in any kind of environment (JavaScript, Node, Xojo, Java, Swift...)

Such recompiler would be a bit similar to how TypeScript and so on are done: they compile more complex ...Script languages down to less complex ...Script languages.

For debugging, you'd run your script with a 'ESTK.next' tool which would recompile the .jsx into an instrumented .jsx. This instrumented .jsx would then be run with the application's ExtendScript engine, and the debugger/stepper/inspecter would be 'grafted on' to the data provided by the ___ESTKNXT___ module.
