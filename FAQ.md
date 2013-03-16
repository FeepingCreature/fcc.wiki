Common questions and helpful answers for fcc, the Neat compiler

* Why is there a std.sound?

 * In Neat, std does not mean "as specified in a standard". It is more similar to "default". As such, std.sound.alsa does not mean that the language is fundamentally standardized on ALSA, but that this is the default ALSA binding. Since the Neat standard modules are only compiled if they're actually imported, programs that don't use ALSA don't pay for having it there. Note that the std namespace is not finalized and may undergo renames.

* What is the relation between Neat and D?

 * D is Neat's big brother. In a sense, Neat is D1.5 + i. In most cases (except iterators and some syntactic constructs), when wondering why a feature in Neat works the way it does, you can simply consult the (more plentiful) D docs on the same topic.


* Why do coroutines get their own TLS space?

 * TLS is a misnomer. They're not threadlocal so much as _stacklocal_, it just happens that threads are the most common construction that creates a new stack. Coroutines also create a new stack, so they get their own TLS space. This is unavoidable, necessary and the right thing as it makes things like `using scoped var=newvalue` work correctly when there's a coroutine context switch inside the using-block.