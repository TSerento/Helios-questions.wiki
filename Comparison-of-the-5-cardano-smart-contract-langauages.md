### Tshidiso Seremane
### 29 july 2024
## COXYGEN GLOBAL

***

1. **What is Helios, plutus, Aiken, OpShin, Plut-ts languages used for?**
* **HELIOS**: 
Helios is mostly used for writing contracts that can be verified to ensure that they follow the rules and regulations of the properties.
The other design of Helios is to also catch common errors in programming.

* **PLUTUS** : 
Plutus is also a smart contract development platform but it associates with Cardano blockchain.
It uses Haskell language, meaning it allows developers to write contracts in a more functional way.
Like Helios PLUTUS also emphasizes on verification and safety.

* **Aiken** : 
Aiken is a programming language designed specifically to develop smart contracts on the Algorand blockchain.
This programming language has simplified syntax which makes its usage very easy to use.
It also has integrating tools.

* **OpShin** : 
OpShin (Operator Shin) is a programming language that also associates with smart contract development but on the Ethereum blockchain.
Its design is to simplify development stages.
It also has a High-level abstraction for contract development. 

* **Plut-ts** : 
Plut-ts brings the Plutus environment to TypeScript developers.
It bridges traditional web development with bloockchain technology

2. **What are variables in Helios, Plutus, Aiken, OpShin, Plut-ts? and give an example.**

Variables are used to store data that can be manipulated.

* Helios : Variables here are defined using the _let _ keyword and their values cannot change after being set.
For example: `let x : Integer = 5` `let y : Integer = x + 15  // y will now be 25` 

* Plutus : Variables in plutus can be defined within functions or you can use a _let_ binding concept.
For example: `myFunction :: Integer -> Integer
myFunction x =
    let y = x + 10
    in y
-- Usage: myFunction 5 will return 15`

* Aiken : Variables in Aiken are the same as the variable declaration in Helios.

* OpShin : OpShin variable declaration has a similar structure to javaScript.
You can use _var_ or _let_.
Variables declared with _var_ can be re-declared and updated.
Variables declared with_ let_ can be updated but not re-declared in the same block.
Examples : `var x = 10; // Global scope
console.log(x); // Output: 10`


`let a = 30;
if (true) {
    let b = 40; // Block scope
    console.log(a); // Output: 30
    console.log(b); // Output: 40
}
// console.log(b); // Uncaught ReferenceError: b is not defined
`

* Plut-ts : 
Plut-ts uses a TypScript variable declaration sequence. 
Its variables can be declared using _let, const, var_.
For example: `const x: number = 5;
const y: number = x + 10; // y will now be 15`

3. **Give primitive types in Helios, Plutus, Aiken, OpShin and Plut-ts (if some have)**
* **Helios** :
- Integer: Represents whole numbers.
- Byte Strings: Arrays of bytes.
- Booleans: Represents true or false values.
- Address: Represents addresses on the blockchain.
- Token: Represents tokens in the system. 

* **Plutus** : 
- Integer: Represents whole numbers.
- ByteString: Represents sequences of bytes.
- Unit: Represents a type with a single value (similar to void in some languages).
- Boolean: True or False.
- Data: Represents complex data types, including lists and tuples.
- Scripts: A representation of the Plutus script type.

* **Aiken** :
- Int: Represents integer values.
- Bool: Represents Boolean values.
- String: Represents string values.
- Bytes: Represents byte arrays.
- List: Represents lists of values.
- Map: A collection of key-value pairs.

* **OpShin** : The opshin primitives align with those of Plutus.

* **Plut-ts** : 
- Integer: Represents whole numbers.
- ByteString: Represents sequences of bytes.
- Unit: Represents a type that has a single value.
- Boolean: True or False.
- Data: More complex types like lists and tuples.


4. **List and explain the container types in Helios, plutus,  Aiken, OpShin and Plut-ts.**
* **Helios** : 
- Lists: An ordered collection of elements of the same type.
- Maps: A collection of key-value pairs where keys are unique and can be used to retrieve corresponding values
- Tuples: Fixed-size collections of elements potentially of different types. Which they can be used group multiple values together as a single unit.

* **Plutus** : It offers a rich set of container types
- Lists: Similar to Helios, these are ordered collections of elements of the same type. Plutus provides various built-in functions for list manipulation.
- Maps: These are associative arrays that link unique keys to values, allowing for efficient lookups and data management.
- Multi-Currency Support: Plutus allows for collections of currencies, enabling the representation and management of multiple token types.

* **Aiken** : 
- List: Same similar collection found in other programing languages used to store multiple items of the same data type.
- Maps: Key-value pairs that allow for efficient data retrieval and storage, essential for state management in contracts.
- Records: Named field collections, similar to structs or objects in other programming languages, that allow for the grouping of related data.

* **OpShin** : Container types in OpShin are limited though it has the same basic container types like Plutus.
- Lists: Used to manage ordered collections of items.
- Maps: For key-value associations, allowing easy data access.
- Structs or Records: To group related variables together, though the exact -syntax and features may vary.

* Plut-ts : 
- Arrays: These are used for ordered collections of homogeneous elements, akin to lists in other languages.
- Objects: These allow for the creation of complex data structures through - named fields, similar to records or maps.
- Tuples: Fixed-length collections that can hold a mixture of data types

5. **How many comments can you use and show examples?**
* **Helios** : single-line and multi-line comments can be used.
- Single-line comments: Start with //
- Multi-line comments: Enclosed with /* ... */

* **Plutus** : uses a similar commenting style to Haskell
- Single-line comments: Start with --
- Multi-line comments: Enclosed with {- ... -}

* **Aiken** : uses single-line and multi-line comments as well.
- Single-line comments: Start with //
- Multi-line comments: Enclosed with /* ... */

* **OpShin** : comments are based on a syntax similar to Haskell.
-Single-line comments: Start with --
-Multi-line comments: Enclosed with {- ... -}

* **Plut-ts** :  supports TypeScript commenting styles.
- Single-line comments: Start with //
- Multi-line comments: Enclosed with /* ... */

6. **What is the syntax for branching?**

Branching allows you to execute different code destinations based on the condition put in place.

* **Helios** : you can use _if-then-else _ statements for branching.
* **Plutus** : you can also use _if-then-else_ for branching, similar to Haskell.
* **Aiken** : Aiken utilizes the same if-then-else structure for conditional branching.
* **OpShin** : OpShin also follows Haskell-like syntax and uses the _if-then-else_ construct for branching.
* **Plut-ts** : In Plut-ts, you can use the same if-then-else construct as in TypeScript.

7. **Explain a BytArray.**
A ByeArray represents a sequence of bytes and is often utilized in smart contracts for various purposes, such as the handling of binary data, cryptographic hashes etc.

*  Helios :  A _ByteArray _is typically represented using types like _ByteString_ in Helios
Example: `let myByteArray : ByteString = "Hello, World!"`

* Plutus : In Plutus arrays are represented with the type BteString, which is part of Haskell.
Example: `import qualified Data.ByteString as BS
let myByteArray :: BS.ByteString
myByteArray = "Hello, World!"`

*  Aiken :  Supports byte arrays but may refer to them differently. Why?It is because this language is designed to make things simple.
Example: `let myByteArray = Bytes "Hello, World!"`

* OpShin : OpShin retains Haskell-like contructs, the byte array operations can be done using ByteString, which help smooth out integration of the same libraries.
Example: `import qualified Data.ByteString as BS
let myByteArray :: BS.ByteString
myByteArray = "Hello, OpShin!"`

* Plut-ts : It offers a way to handle byte arrays like JavaScript. It typically uses the _Uint8Array_ type to handle binary data.
Example: `const myByteArray: Uint8Array = new Uint8Array([72, 101, 108, 108, 111]);`

8. **Create separated codes of each that uses if-else(simple example Helios, Plutus, Aiken, OpShin, Plut-ts)?**

* Code for Helios : 
`platform = input("Enter a platform (Helios): ")
if platform.lower() == "helios":
    print("Helios is a lightweight framework for building smart contracts on Cardano.")
else:
    print("Unknown platform. Please enter 'Helios'.")`

* Code for Plutus : 
`platform = input("Enter a platform (Plutus): ")
if platform.lower() == "plutus":
    print("Plutus is the smart contract platform for Cardano, allowing developers to write robust and secure contracts.")
else:
    print("Unknown platform. Please enter 'Plutus'.")`

* Code for Aiken : 
`platform = input("Enter a platform (Aiken): ")   
if platform.lower() == "aiken":
    print("Aiken is a framework designed to simplify the development of smart contracts on Cardano.")
else:
    print("Unknown platform. Please enter 'Aiken'.")`

* Code for OpShin : 
`platform = input("Enter a platform (OpShin): ")
if platform.lower() == "opshin":
    print("OpShin is a tool for conducting formal verification of smart contracts on the Cardano network.")
else:
    print("Unknown platform. Please enter 'OpShin'.")`

* Code for Plut-ts : 
`platform = input("Enter a platform (Plut-ts): ")
if platform.lower() == "plut-ts":
    print("Plut-ts is a TypeScript library for writing Plutus smart contracts.")
else:
    print("Unknown platform. Please enter 'Plut-ts'.")`
(These code snippets use python)

9. **Explain how you can use a error builtin in your code.**
- user-friendly feedback when invalid input is detected.
- Maintain control over program execution, keeping it from crashing unexpectedly.
- Facilitate debugging and logging if required for more complex applications.

By employing try and except along with raising specific exceptions, you can create a more robust and interactive user experience when working with inputs related to various platforms.

10. **True or False? If function statements are defined using func do they return an arguments? Explain why.(In Helios, Plutus, Aiken, OpShin, Plut-ts)**

If a function statement is defined using _func_, it can return an argument, that's if the provided function is coded to return that argument.
Therefore it is _True_.

When you define a function using _fun_c, you typically specify input parameters (arguments) that the function can take.

11. **What are the type of classes used in Helios, Plutus, Aiken, OpShin, Plut-ts and how do they function?**

* Helios and Plutus : Use type classes for polymorphism similar to Haskell.
* Aiken : Offers a strong type system that permits generic programming but may not adhere to Haskell's type class model strictly.
* OpShin : Provides strong typing and polymorphic capabilities akin to Haskell.
* Plut-ts : Uses TypeScript’s features for structural typing but does not utilize type classes as Haskell does.

12. **Does Helios, Plutus, Aiken, OpShin, Plut-ts use a Struct?**

Well yes it does exist in these five languages. Although the terminology and the implementation may differ on these languages.

* Helios :  Helios does have a way to define structured data types, although its syntax may not use the term "struct" .  Instead, it allows developers to define records or data types that can group multiple fields, which serve a similar purpose to structs in languages like C or Rust. 

*  Plutus : Supports algebraic data types and records. These allow you to define complex data structures that group together various fields. Due to is based on Haskell.

* Aiken : Supports defining data types that can encapsulate multiple pieces of information, somewhat similar to structs. It uses a strong system type that facilitates creating complex data structures.

* OpShin : OpShin is influenced by programming paradigms and it can define data types that have multiplr fields such as structs.

* Plut-ts : Since its a TypeScript it supports TypeScript interfaces and type constructs, which can function the same as structs

13. **Can you define an enum in Helios only or does it also cater Plutus, Aiken, Opshin, Plut-ts?**

*  Helios : Helios does provide a way to define enums, although specific syntax examples may not be documented or widely known as it is a newer language in the smart contract domain. You can define an enum by grouping a set of related constants.

*  Plutus : Plutus is based on Haskell, supports the concept of enumerations through algebraic data types. You can define a simple enum similarly to how you would in Haskell.

* Aiken :  Aiken also supports defining enums through a feature akin to algebraic data types. You can define types that can take on specific variant values.

* OpShin : Just like other programming languages, may provide a way to define specific types including enums. Here you can represent enums using alebraic data types

*  Plut-ts : Plut-ts leverages TypeScript's functionality to create enumerations directly. You can define enums using TypeScript's native enum feature.

1.4 

