An embedded DSL (internal DSL) in Pharo, with a ChucK code generator as its backend.

Not a transpiler. A transpiler reads source text in one language and translates it to another, any program. We never read Pharo source: arbitrary Pharo code stays Pharo. Only messages sent to Ck* objects produce ChucK.
More than an API. An API calls into something that runs now. Here the calls build a program that runs later in another language, with its.

## PhuckLang in 5 steps

PhuckLang builds ChucK programs from Pharo objects: connect UGens with `=>`,
set parameters with ordinary messages, and `asPhuck` gives you the ChucK
source. The full reference is in [PhuckLang.md](PhuckLang.md).

Every example below runs with:

```smalltalk
vm := PhuckVM uniqueInstance.
shred := vm run: program asPhuck.   "and later: shred remove." 