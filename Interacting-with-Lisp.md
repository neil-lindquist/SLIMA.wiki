## Connecting to a Swank server
There are multiple commands for starting and accessing the Lisp Process.  All of these commands are accessible from Atom's command palette (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>p</kbd>) and from the `Packages > SLIMA` menu.
* `slime:start` - Starts the Lisp process and connects to it
* `slime:connect` - Connects (or reconnects) to a running Lisp process
* `slime:restart` - Quits the current Lisp process, starts a new process, and connects to the new one.
* `slime:disconnect` - Disconnects from the current Lisp process and kills it

SLIMA can automatically start the lisp process when Atom opens, if enabled in the settings.  Additionally, closing the REPL tab will close the Lisp process.  Lisp's current working directory is the root directory of the current project when the lisp process is started.  If there is no current project at that time, the directory of the active file is used instead.

Note that the first time you use SLIMA, or if you update your lisp executable, you may get a warning messages about not being able to connect. This is normal; wait a minute or so, then run `slime:connect`. (This happens because lisp is compiling the swank server and isn't ready before this package times out).  If this happens on a regular basis, consider increasing the number of connection attempts in SLIMA's advanced settings.

## Evaluating code

Once started, SLIMA provides a REPL pane to evaluate Lisp code.  This REPL has standard keyboard controls, such as cycling through previous commands with <kbd>Up</kbd> and <kbd>Down</kbd> and interrupting Lisp with <kbd>Ctrl</kbd>+<kbd>c</kbd> (for example to terminate an infinite loop).  Additionally, any errors will be opened in a [GUI Debugger](Controlling-the-Debugger).  Finally, in the repl when the cursor is on the return value from an evalution, <kbd>Ctrl</kbd>+<kbd>I</kbd> opens the inspector on that object.

SLIMA can also evaluation code in the editor, specifically where the cursor is.  First, an entire file can be compiled with <kbd>alt</kbd>+<kbd>k</kbd> (Mac: <kbd>ctrl</kbd>+<kbd>cmd</kbd>+<kbd>k</kbd>) or the `slime:compile-buffer` command.  Second, individual top level forms can be compiled with <kbd>alt</kbd>+<kbd>c</kbd> (Mac: <kbd>ctrl</kbd>+<kbd>cmd</kbd>+<kbd>c</kbd>) or the `slime:compile-function` command.  In both cases, the code being compiled will flash blue and any compiler notes will be printed in the REPL.  Finally, <kbd>alt</kbd>+<kbd>e</kbd> (Mac: <kbd>ctrl</kbd>+<kbd>cmd</kbd>+<kbd>e</kbd>) evaluates the form preceding the cursor, even if its not a top level form.

## Code Inspection and Navigation

SLIMA also provides features to help inspect and write Lisp code.  First, SLIMA tries to find the method signature for the S-Expression the cursor is currently located in.  Next, you can jump to a method's definition by clicking on it and pressing <kbd>alt</kbd>+<kbd>.</kbd> (Mac: <kbd>ctrl</kbd>+<kbd>cmd</kbd>+<kbd>.</kbd>) or use the `Slime: Goto Definition` command. Then, a little pop up window will appear and list the available methods; use the keyboard to go up and down, and press enter to jump to the definition.

Finally, SLIMA provides a profiler.  To enable the profiler run the `slime:profile` command.  Then, for each function or package being profiled, press the appropriate button in the profile section of Atom's status bar and enter the name in the pop up window.  Next, run the code being profiled.  Finally, the `Report` button prints the usage information to the REPL.  After profiling once, the `Unprofile All` and `Reset Data` buttons may be needed before profiling different functions.