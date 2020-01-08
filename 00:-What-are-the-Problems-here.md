# 00: What are the Problems here

* We see the rise of programming language design as mainstream languages do not cover all cases, too complex for implementation, and especially complex to extend.
* We need DSLs for special purposes, which will produce result comparable with mainstream compilers or use them as backend
* Compiler writing is more complex compared to application-level systems design.
  * see this playlist as a sample: https://www.youtube.com/playlist?list=PLzLzYGEbdY5n9ITKUqOuRjXkRU5tMW2Sd<br>
    this cool guy uses C++ for compiler writing; there are so scaring code for very simple language
* Existing metacompilers (compiler compiler) does not cover all stages of the language implementation and has a low level itself

## What features are we required for metalanguage?

*Metalanguage is a language for language design and implementation.*

* Highest level as high as possible and user-expandable
* Native core support for most techniques and data structures used for compiler design
* Friendly for newbies to let them make arbitrary language by following a tutorial easy to read, without unnecessary digging into compiler theory and huge [[01: Books]]
* Concept programming with representing such complex things like algorithms, semantics, closer to generic KR&R (Knowledge Representing and Reasoning)

