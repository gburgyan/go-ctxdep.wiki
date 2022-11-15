# About

Go already has a nice way to keep track of things in your context: `context.Context`. This adds some helpers to that to simplify getting things out of that context that is already being passed around.

# Design Goals

* Don't pass around new objects; the Golang context is just fine
* Be fast to get dependencies from the context
* Be explicit with what is added to the context--avoid magic
* Provide a flexible interface for adding things to the context
  * Make it easy to fetch things in the background to make more performant code
* Make it as easy to test client code as possible
* Reduce boilerplate and unnecessary code
* Use no configuration that can confuse users
* Safe to use
  * Completely thread-safety with no chances of deadlocks
  * No possibility of infinite loops when resolving more complex dependencies
* Provide comprehensive debugging in case something _does_ get confusing