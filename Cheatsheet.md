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