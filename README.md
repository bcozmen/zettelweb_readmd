# Zettelweb

---

Zettelweb is a

* Collaborative
* Encrypted
* Extended Zettelkasten–based system (everything is data)
* MarkLisp-first (your text *is* data)
* LLM-friendly
* Plugin-extendable
* Multi-format (Markdown, code, PDFs, images, and more)

web IDE, with mobile and desktop planned for the future.

## Philosophy

---

### Extended Zettelkasten Philosophy

Our philosophy is that a **hard disk** is just a Zettelkasten whose language is binary, and whose **notes** can be identified by a starting position and a length.

This is a very simple, yet very powerful idea. Imagine that we can identify every **hard disk** by an ID. Then the whole internet becomes a Zettelkasten. A **note** is simply:

> (hard disk ID, starting position, length)

With this model, every **note** can be connected to every other **note**. Ideas entangle, organic networks emerge, and knowledge grows simultaneously.

You can discover other people’s similar or related ideas simply by moving through the graph (emergent recommendation behavior).

You can collaborate on your **notes** with friends, or make them public (emergent blog / social media behavior).

You can even create a note shared by two people where both can only append text (emergent messaging behavior — with native UI support planned).

### Collaborative — Encrypted

We use a **zero-knowledge encryption** approach. Every user owns one or more public–private key pairs. The private key never leaves the user’s device; public keys are stored on the server.

**Notes** are encrypted with a symmetric key. That symmetric key is then encrypted using Bob’s (the owner’s) and Alice’s (a collaborator’s) public keys. The encrypted **note** and encrypted **symmetric key** are stored in the database.

### MarkLisp First

> Code is data, and simplicity empowers flexibility.

We believe that **Markdown** is becoming a kind of programming language. However, LLMs still require top-down agents to orchestrate information gathering, and they remain expensive.

Instead, we turn your **Markdown notes** into local Turing machines with basic capabilities. You write code, and your **notes become alive and active**.

==(Shell only supports lc, ls and who commands for now)==

```lisp
;; Initialize total hours worked
(define *hours-worked* 0)

;; Open the first file
(define *file* (shell "open today.md"))

;; Loop while there is a file to process
(loop while *file* do
  ;; Parse the current file to get hours worked today
  (let ((today-worked (parse *file*)))
    ;; Add today's hours to total
    (incf *hours-worked* today-worked)
    ;; Get the next linked file to process
    (setf *file* (get-next-link *file*))
  ))

;; Now this file contains total hours worked
(format t *hours-worked*)
==============
Console output:
Error: Command not allowed in Lisp relayRun
```

#### Why Lisp? No one has heard of it.

Well — it’s awfully convenient.

![Lisp](https://imgs.xkcd.com/comics/lisp.jpg)

Simply put, Lisp lets you create your own **language**. For example, you can define an **occupied-at** macro that checks your calendar and returns whether you are busy. Now your language has a **built-in** concept of *occupied-at*.

This is exactly how we provide the **shell** function.

```lisp
(define *calendar* (shell "open calendar.cal"))

(occupied-at? query-datetime)

(defmacro occupied-at? (query-datetime)
  `(loop for event in (calendar-events *calendar*)
         when (datetime-between-p ,query-datetime
                                  (event-start event)
                                  (event-end event))
         return t
         finally (return nil)))
==============
Console output:
Error: Command not allowed in Lisp relayRun
```

### LLMs Require Context

Agents work well for coding because codebases usually have a tree structure: a clear entry point and imports that extend functionality.

This structure does not naturally exist in **unstructured notes**. To address this, we extend the idea of **wikilinks** to *all* files — code, PDFs, images — because everything is a **zettel**.

```python
# see [[fibonacci.md]] or [[fibonacci_life.pdf]]
def fib(n):
    return n if n < 2 else fib(n-1) + fib(n-2)
```

### New Agentic Behavior

LLM agents usually operate in a top-down manner. With Zettelweb, agents can decide to run Lisp code embedded in notes to gather information that can be automated reliably and cheaply.

You write Lisp code using the agent, and the agent can later reuse that code to perform up-to-date calculations.

### Plugin-Extendable

We currently provide a general code editor, with planned PDF, image, diagram, and calendar editors. We don’t want to build a separate app for every extension.

Instead, you can contribute by creating plugins that extend the editor to your needs.

## What Do We End Up With?

At the end of the day, we are not just an IDE. We are a **file system** — even a simple **operating system** — designed to be secure, reactive, universal, and all-in-one.
