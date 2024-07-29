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




