Common questions and helpful answers for fcc, the Neat compiler

* Why is there a std.sound?

 * In Neat, std does not mean "as specified in a standard". It is more similar to "default". As such, std.sound.alsa does not mean that the language is fundamentally standardized on ALSA, but that this is the default ALSA binding.

* What is the relation between Neat and D?

 * D is Neat's big brother. In a sense, Neat is D1.5 + i. In most cases (except iterators and some syntactic constructs), when wondering why a feature in Neat works the way it does, you can simply consult the (more plentiful) D docs on the same topic.