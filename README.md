# FSharp Functional Programming Essentials

A pragmatic learning roadmap for functional programming in F#.

## What functional programming is really about

Remember, functional programming is not so much about language features such as monads, applicatives or ROP (which are often just syntactic sugar) as it is about:

1. Immutability
2. Dependencies flowing in a single direction (enforced by the F# compiler)
3. Separating pure and impure code (not enforced by the F# compiler; discipline is needed)
4. Separating data and operations on data
5. Returning values of the same type from all branches
6. No nulls
7. Using ADTs for error handling
8. Functions everywhere
9. Higher-order functions and partial application
10. Pattern matching
11. Fun (https://www.youtube.com/watch?v=ADqLBc1vFwI)

So put on some [functional inspirational music](https://youtu.be/3_Y9_VOmQvs) and happy learning! 😊

### A few practical tips for beginners

- Start with a single source file and a single module rather than splitting your code into multiple files and modules. Don't worry — the time will come when you naturally and intuitively start dividing your code in an idiomatic F# way.

- Allow yourself a little copy-and-paste programming, and don't try to optimise your code prematurely. Two almost identical blocks of code? Let them be until you have mastered the essentials. In time, you will discover how to organise your code idiomatically in F# — very likely in a way quite different from what you are used to in OOP languages.

- Allow yourself to write fairly long functions until you learn how to break them down in an idiomatic F# way.

- Allow yourself to write imperfect and unnecessarily long code while learning. Don't worry — in time, things will get better. The ability to write concise, elegant, and idiomatic F# code will come with experience.

- Use pattern matching and avoid `if ... then ... else` constructs altogether (yes, I really do mean it). Staring at a ten-level pyramid of doom? Good! You’re on the right path towards idiomatic F# code. Later, you will discover how neatly you can deal with it — and you’ll be flabbergasted.

- Resist the temptation to use `for` and `while` loops. Use collection functions for iteration instead, and you will gradually develop a feel for functional programming.

- Resist the temptation to apply your familiar OOP patterns or features to F#.

- Give yourself time to develop a functional way of thinking.

These are temporary learning strategies, not recommendations for writing production code. 


## F# basics – introduction

- `let` bindings, immutable values, native F# types, immutability everywhere
- Type inference
- Single-direction dependency
- Tuples
- Functions
- Function signatures
- Product types, sum types (ADTs) → records, discriminated unions, SCDUs
- Pattern matching
- Immutable collections (`Map`, `Set`, `List`, `Seq`) and collection functions (`map`, `iter`, `fold`, `scan`, `collect`, `filter`, `reduce`, `zip`, `unzip`, ...)
- Laziness (basics)

## F# basics – continued

- Purity versus impurity, theoretical purity, pragmatic purity  
- Higher-order functions
- Partial application, currying
- Partially-applied / parameterless / recursive functions
- `Result` type, `Option` type
- Piping `|>` `<|`, function composition `<<` `>>`
- Point-free syntax (you needn’t use it, but learn it in order to understand code made by others)
- Shadowing (you needn’t use it, but learn it in order to understand code made by others)

Resist the temptation to study railway-oriented programming, monads, CEs and friends until you are familiar with the basics (been there, done that, hit a wall).

## After mastering the basics

Block 1
- Pre-defined and custom-made computation expressions (CE)
- Railway-oriented programming (ROP)
- Monadic composition (`Result`/`Option.bind`/`map`, ...)
- ROP-style function composition (`Result.either`/`defaultWith`, ...)

Block 2
- Asynchronous workflows

Block 3
- Type-driven development
- Active patterns
- Actor model (mailbox processor)
- Type providers

Block 4
- Laziness, lazy functions
- Units of measure
- Reader monads
- Applicatives (applicative functors)
- Statically-resolved type parameters
- Inline functions

To keep things simple, at least at the beginning of your journey to mastering F#, I recommend following the rules in Chapter 4 of these guidelines https://github.com/MiroslavHustak/FSharp-Coding-Guidelines#4-code-structure--patterns.

## Advanced topics – learn them when you need them

Do not waste your initial enthusiasm for F# by studying rarely used advanced features (you will see most of these features in my code on GitHub, but that in itself does not mean such code is idiomatic):

1. Algebra of ADTs (cardinality, isomorphism)
2. Free monads (probably the hardest stuff in functional programming and in programming in general)
3. State monads
4. IO monads
5. Code quotations
6. Features from the FSharpPlus library (simulation of Haskell features)

And do not waste your energy on studying the definitions of “monad”, “monad transformer”, “functor”, “endofunctor”, “monoid”, “applicative functor”, “category theory”, ... . Your code will be perfectly functional even if you haven't got a clue what they mean. 

😊 And remember, a monad is just a monoid in the category of endofunctors. 😊 

