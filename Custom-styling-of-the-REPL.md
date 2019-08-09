Some people may wish to adjust the styling of the REPL. Custom styling can be applied by modifying the `styles.less` file in your atom directory. The menu option *File* > *Stylesheet* opens this file. More information on adding custom styling in [the Atom Flight Manual](https://flight-manual.atom.io/using-atom/sections/basic-customization/#style-tweaks).

Each prompt has an html class of `syntax--repl-prompt`. Additionally, each line containing a prompt has the class of `repl-line`. Furthermore, unprintable objects have two classes: `syntax--constant` and `syntax--lisp`. Finally, the REPL grammar is based of the lisp grammar, so any regular lisp syntax classes can also be used.


#### Re-enable highlighting the prompt line
In the past, the line containing the prompt has been highlighted with the `@background-color-highlight` variable. However, some themes use the same or very similar color between that and the `@background-color-selection` variable, which made it impossible to determine what is selected on the prompt line. This caused the highlighting to be removed.  You can re-enable this highlighting with the following:
```less
.repl-line {
  background-color: @background-color-highlight;
}
```