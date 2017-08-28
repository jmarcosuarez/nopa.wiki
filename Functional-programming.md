Functional programming (abbreviated FP) is the process of building software by composing pure functions, avoiding shared state, mutable data, and side-effects.

### Imperative vs Declarative
Imperative programming is a style of programming where the programmers tell the computer what to do by telling it how to do it.
Declarative programming is when programmers tell the computer what to do by telling it what they want. The computer then has to figure out how to produce the result.

Functional programming is considered a subset of declarative programming. In a functional program, we define functions and then tell the computer what to do by combining these functions.

### Ramda
Ramda bills itself as “a practical functional library for JavaScript programmers.” It provides many of the capabilities that functional programmers are used to. Unlike something like _Immutable.js_, it works with plain JavaScript objects.

* Library designed specifically for a functional programming style, one that makes it easy to create functional pipelines, one that never mutates user data. 
* Ramda emphasizes a purer functional style. 
* Immutability and side-effect free functions. 
* The parameters to Ramda functions are arranged to make it convenient for currying. The data to be operated on is generally supplied last and the function first, the combination of currying and function-first enables the developer to compose functions with very little code. 
* Ramda methods are automatically curried: This auto-currying makes it easy to compose functions to create new functions. Because the API is function-first, data-last, you can continue composing and composing until you build up the function you need before dropping in the data.

I hadn’t done much functional programming yet, but I’m finding Ramda to be a pretty approachable way to get into it, and it really seems to fit well with the style that Redux encourages.

