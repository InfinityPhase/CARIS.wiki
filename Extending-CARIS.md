# Modularity

Using space-magic, it is possible to add a module to CARIS via drag-and-drop.
 If you are building your own module, please read [Building a Module](https://github.com/InfinityPhase/CARIS/wiki/Building-a-Module).
Otherwise, just follow this guide.

## Tell what kind of Module

1. What did the module developer say?
2. Does the module contain the word "Invoker" in the title/name of the file?
An example is "EchoInvoker"
   * If the word "Invoker" is present, then it is an Invoker.
"Responder" means it is a Responder.
Fairly simple.
3. Check inside the file
   1. Using a text editor, such as Atom, Notepad, or Notepad++, open the module file.
This should have an extension of *.java
   2. Look for the line `public class EchoInvoker extends Invoker {`
It should be near the top of the file, below the `package` and `import` statements
   3. If it says `extends Invoker`, then it is an Invoker.
If it says `extends Responder`, then it is a Responder.

## Where to place the Module
TODO