There are multiple commands for starting and accessing the Lisp Process.  All of these commands are accessible from Atom's command palette (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>p</kbd>).
* `slime:start` - Starts the Lisp process and connects to it
* `slime:connect` - Connects (or reconnects) to a running Lisp process
* `slime:restart` - Quits the current Lisp process, starts a new process, and connects to the new one.
* `slime:disconnect` - Disconnects to the current Lisp process without killing it

In addition, closing the REPL tab will quit the Lisp process.