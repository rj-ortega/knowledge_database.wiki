# Types of Programming Languages

In this post I want to address a question I was asked in a tech interview question recently and expand upon it. The question asked me to talk about the difference between Procedural and Functional programming. So, I'll define both and also include some other popular types and paradigms and provide examples of popular languages under each type.

Keep in mind that this, as is the case with many Computer Science topics, is a pretty deep topic and this is just scratching the surface. If you want to read more: [List of programming languages by type](https://en.wikipedia.org/wiki/List_of_programming_languages_by_type) and [Programming paradigm](https://en.wikipedia.org/wiki/Programming_paradigm)

### Procedural
A paradigm of high level programming. Languages that focus on procedural programming usually have well structured steps and complex procedures to compose the program. They describe, step by step, the procedure that needs to be followed in order to solve the problem. 
- BASIC (Beginners All purpose Symbolic Instruction Code)
- ALGOL (ALGOrithmic Language)
- COBOL (Common Business Oriented Language)
- C

### Declarative vs Imperative
These two paradigms focus on the _what_ a language will accomplish or the _how_ it will accomplish it respectively. Procedural and Imperative programming are often used interchangeably since they both refer to describing how a program is supposed to operate. 
Some declarative examples are:
- SQL
- Prolog
- OWL
- JSX used in React

### Functional
A paradigm of high level programming. It treats programs as evaluating mathematical functions and avoids state and mutable data. Programming in a functional stye can be accomplished in many languages but purely functional languages are not as common.
- Haskell

### OOP - Object Oriented Programming
A paradigm of high level programming. This approach to programming looks to package data and the operations related to that data in packages. It attempts to isolate parts of the program and allows other packages to "inherit" if there needs to be a connection between them in order to avoid repetition. It focus on 'objects' rather than 'actions'. The following are languages meant to be used mainly with OOP in mind.
- Ruby
- Python
- Scala

### Multi-paradigm Languages
I just wanted to point out that many of these specific languages fall under many paradigms. For example: Ruby can be considered imperative, functional, and oop; Go as imperative and procedural; JavaScript as functional, imperative and oop; Rust as concurrent, functional, imperative, oop.

### Compiled, Interpreted and Transpiled
Compiled - Once written, it must go through a process to convert it to a lower level language.
Interpreted - Once written, an interpreter will translate each _statement_ into another language (usually machine code)
Transpiled - It is a specific type of a compiling process. It takes a language and transforms it into another language at the same level of abstraction (TypeScript to Javascript for example)

### Machine Language and Assembly Language
Machine Language is a series of binary digits (bits) that is usually converted from code so the computer can execute it. This series of numbers are really hard to read and understand since it doesn't resemble code, language, or mathematical notation.

Assembly Language is a step above machine language but it is still "low-level" and pretty hard to understand compared to higher languages. It does allow for using words to describe blocks of code instead of binary code, but it doesn't provide means for organizing more complex information.
