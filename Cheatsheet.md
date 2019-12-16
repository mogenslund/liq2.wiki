# Cheatsheet

## Keybindings

### Normal mode
```clojure
h        left
j        down
k        up
l        right
```

```clojure
c p p    Evaluate current s-expression
```

## Commands
```clojure
:q       Quit
:q!      Force quit
:w       Write file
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