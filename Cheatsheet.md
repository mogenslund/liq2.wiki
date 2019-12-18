# Cheatsheet

## Keybindings

## Cursor movement
```clojure
h        Left
j        Down
k        Up
l        Right
%        Move to matching paren
0        Beginning of line
$        End of line
gg       Beginning of buffer
G        End of buffer
zt       Scroll so cursor is on top of the window
```

## Insert mode
```clojure
w        Forward to beginning of word
e        Forward to end of word 
b        Backward to beginning of word
```

## Editing
```clojure
r        Replace character
u        Undo
```

## Marking Text
```clojure
```

## Cut and paste
```clojure
yy       Yank (copy) a line
p        Put (paste) after cursor
P        Put (paste) before cursor
```

## Evaluation

```clojure
c p p    Evaluate current s-expression
```

## Exiting

## Commands
```clojure
:q       Quit
:q!      Force quit
:w       Write file
:e <path> Edit file
:e .     Open file navigator
```


## Modifying
Examples

```clojure
(ns user
  (:require [clojure.string :as str]
            [liq2.editor :as editor]
            [liq2.buffer :as buffer]
            [liq2.modes.clojure-mode :as clojure-mode]
            [liq2.modes.minibuffer-mode :as minibuffer-mode]
            [liq2.util :as util]))

(do (swap! editor/state
           assoc-in
           [::editor/modes :clojure-mode :normal "c" "p" "a"]
           #(editor/message (str "It works " (rand-int 99))))
    nil)

(do (swap! editor/state
           update
           ::minibuffer-mode/commands
           #(cons [#"^:test (\d+)" (fn [n] (editor/message n))] %))
    nil)
```
This `(do ... nil)` part is to avoid the whole editor to be returned and printed!