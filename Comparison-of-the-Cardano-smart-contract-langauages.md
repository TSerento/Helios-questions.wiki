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

14. **How do redeemers interact with smart contracts in Helios compared to plutus, Aiken, OpShin and Plutus-ts?**

* Helios : In Helios redeemers serve as parameters that can be passed to smart contracts during execution or run phase. They carry information which is necessory to validate the transaction and execute the logic.

* Plutus : In Plutus redeemers are used to represent extra suppled information when the transaction is processed. When the UTXO is spent the user can provide a redeemer to the smart contract. This allows it to make decisions based on the given transaction context.

* Aiken : Aiken follows similar principles to those of Plutus, utilizing redeemers to pass parameters into smart contract functions. They help facilitate execution by including precise logic tp determine the behavior pf the contract.

* OpShin : OpShin operates on the principles of functional programming and often employs a similar approach to handle redeemers as seen in Aiken and Plutus. Redeemers in OpShin allow a contract to accept parameters that influence its execution. 

* Plut-ts : Redeemers here are passed as arguments when you create transactions, enabling smart contracts to produce different outputs or effects based on the redeemer values.

15. **What is are the common uses for enums and redeemers in Helios compared to plutus, Aiken, OpShin and Plutus-ts?**

* Helios : (enums) - Enums can be used to represent different states of a contract (e.g., Pending, Active, Completed). This is helpful for tracking the lifecycle of a contract.
(Redeemers) - Redeemers are used to pass additional parameters or conditions needed to validate a transaction. They clarify what action the user is trying to perform.

* Plutus : (Enums) - Plutus utilizes enums to create types that make decision-making more type-safe, which is critical for preventing runtime errors within smart contract logic.
(Redeemers) - Redeemers are used to provide inputs that modify how the contract executes. They can carry different data which helps in deciding the flow of contract logic.

* Aiken : (Enums) - Enums help represent control structures which can guide the execution flow of the contract, defining allowable states, commands, or event types.
(Redeemers) - Redeemers can indicate which action the user wants the contract to perform, leading to different execution paths. This allows complex interactions within the contract based on user input.

* OpShin : (Enums) - They help in controlling the flow of contract execution by specifying acceptable actions. And allow developers to define specific types that can represent various operational states or modes within the smart contract.
(Redeemers) - They enable the smart contract to change its behavior based on user-provided input, facilitating dynamic interactions.

* Plut-ts : (Enums) - They can encapsulate finite sets of options, improving readability and maintainability of the code.
(Redeemers) - They enable contracts to be executed differently based on the values provided in the redeemers

16. **True or false a switch is an expression that is used to perform one or a specific type of action on the enum? Explain your answer.**

True. Reason being is that a switch expression is commonly used to execute different actions based on the value of a enum.

17. **Benefits of using Switch with Enums.**

* Clear Structure : It provides a clear structure when handling multiple actions based on different enum values.

* Maintainability : It improves maintainability by grouping related actions together, making the code easier to read and modify.

* Exhaustiveness : It can enforce exhaustiveness checks, ensuring that all possible enum values are handled within the switch.

18. **Create codes that show uses the conditional statements logic using if , else if and else at the same time. (Helios, Plutus, Aiken, OpShin and Plut-ts)**

* Helios : The following codes are just examples samples:
`contract ColorChecker(
    color: String
) = 
    if (color == "Red") {
        "The color is red."
    } else if (color == "Green") {
        "The color is green."
    } else {
        "Unknown color."
    }`

* Plutus : 
`import           PlutusTx
import           PlutusTx.Prelude

-- Function to check color
checkColor :: BuiltinString -> BuiltinString
checkColor color =
    if color == "Red" then
        "The color is red."
    else if color == "Green" then
        "The color is green."
    else
        "Unknown color."`

* Aiken : 
`func color_checker(color: String) -> String {
    if color == "Red" {
        return "The color is red."
    } else if color == "Green" {
        return "The color is green."
    } else {
        return "Unknown color."
    }
}`

*  OpShin : 
`module ColorChecker where

colorChecker :: String -> String
colorChecker color =
    if color == "Red" then
        "The color is red."
    else if color == "Green" then
        "The color is green."
    else
        "Unknown color."
-- Main entry point
main = do
    putStrLn (colorChecker "Red")
    putStrLn (colorChecker "Green")
    putStrLn (colorChecker "Blue")`

* Plutus-ts : 
`import { Language } from "@havenprotocol/haven-scripts";
// Define a function to check color
const colorChecker = (color: string): string => {
    if (color === "Red") {
        return "The color is red.";
    } else if (color === "Green") {
        return "The color is green.";
    } else {
        return "Unknown color.";
    }
};`

19. **What are the differences between let and _var _in Helios, Plutus, Aiken, OpShin and Plut-ts?(Compare)**

* Helios : 
-_let_ defines local unchangeable variables that cannot change.
- _var_ is not defined.

* Plutus :
- _let_ is used for unchangeable local bindings, allowing no reassignment.
- _var_ is not available

* Aiken : 
- _let_ creates unchangeable local values, which means once set, they do not change. 
- No direct equivalent to mutable variables

* OpShin :
- _let_ is also for unchangeable bindings, aligning with functional programming principles.
- No support for mutable state.

* Plut-ts :
- _let_ works similarly to _const_ in JavaScript for unchangeable binding.
- _var_ is less aligned with the paradigm of immutable smart contracts, so let or _const_ is preferred.

20. **Create a code on how would you implement a simple mapping in Helios, , Plutus, Aiken, OpShin and Plut-ts ?(Compare)?**

Mapping is a common data structure used to associate keys with values. In various smart contract programming languages and platforms in which they can be implemented in different ways.
The following codes are examples to demonstrate napping.

* Helios : 
`contract SimpleMapping {
    mapping(address => uint) public balances;
    public function deposit() {
        balances[msg.sender] = balances[msg.sender] + 1; // Increment balance for sender
    }
    public function getBalance(address user) public view returns (uint) {
        return balances[user];
    }
}`

* Plutus : 
In Plutus, you can use a data structure similar to maps to achieve this via Haskell's capabilities:
`import           PlutusTx
import qualified PlutusTx.Set as Set
import qualified PlutusTx.Map as Map
import           PlutusTx.Prelude
-- Define a simple mapping using Plutus Map
newtype Balances = Balances (Map.Map Address Integer)
addBalance :: Address -> Balances -> Balances
addBalance addr (Balances m) =
    let newBalance = (Map.lookup addr m) >>= (\b -> Just (b + 1)) // Add or update balance
    in Balances (Map.insert addr newBalance m)
getBalance :: Address -> Balances -> Integer
getBalance addr (Balances m) =
    maybe 0 id (Map.lookup addr m) // Get balance or return 0 if not found`

* Aiken :
In Aiken, you can define a mapping through a simple structure:
 `@entry
func deposit(balances: Map<Address, Int>, sender: Address) -> Map<Address, Int> {
    return Map.insert(sender, (Map.get(sender, balances) + 1), balances); // Increment sender's balance
}
@entry
func get_balance(balances: Map<Address, Int>, user: Address) -> Int {
    return Map.get(user, balances); // Retrieve balance for the user
}`

* OpShin : 
`module SimpleMapping where
import qualified Data.Map as Map
type Balances = Map Address Integer
deposit :: Address -> Balances -> Balances
deposit addr balances =
    let currentBalance = Map.findWithDefault 0 addr balances
        newBalance = currentBalance + 1
    in Map.insert addr newBalance balances
getBalance :: Address -> Balances -> Integer
getBalance addr balances =
    Map.findWithDefault 0 addr balances`

*  Plut-ts : 
In Plut-ts you use TypeScript-like syntax)
`Import { Map } from "unchangeable";

// Define a type for balances
type Balances = Map<string, number>;
const deposit = (balances: Balances, sender: string): Balances => {
    const currentBalance = balances.get(sender) || 0;
    return balances.set(sender, currentBalance + 1); // Increment balance for sender
};
const getBalance = (balances: Balances, user: string): number => {
    return balances.get(user) || 0; // Return user's balance or 0 if not found
};`


***

