# 🦀 Rust Tutorial Notes

A personal learning repository documenting my progress and lessons learned while mastering Rust programming.

##  Table of Contents

- [Learning Goals](#learning-goals)
- [Progress Overview](#progress-overview)
- [Core Concepts](#core-concepts)
- [Daily Lessons](#daily-lessons)
- [Resources](#resources)
- [Quick Reference](#quick-reference)

---

##  Learning Goals

- [ ] Understand Rust fundamentals (ownership, borrowing, lifetimes)
- [ ] Master pattern matching and error handling
- [ ] Learn async/await and concurrency
- [ ] Build practical projects
- [ ] Understand the type system and generics
- [ ] Master the module system and crates

---

##  Progress Overview

| Week | Focus Area | Status | Notes |
|------|-----------|--------|-------|
| Week 1 | Basics & Setup | ⏳ | Getting familiar with Rust syntax |
| Week 2 | Ownership & Borrowing | ⏳ | Foundation concepts |
| Week 3 | Structs & Methods | ⏳ | Organizing data |
| Week 4 | Error Handling | ⏳ | Working with Results and Options |
| Week 5+ | Advanced Topics | ⏳ | TBD |

---

##  Core Concepts

### 1. **Ownership & Borrowing**

### 2. **Pattern Matching**

### 3. **Error Handling (Result & Option)**

### 4. **Lifetimes**

### 5. **Traits & Generics**

---

##  Daily Lessons

### **Date: [2026-02-11]**
- **Topic**: ***Getting Started***
- **What I Learned**: *Today i installed Rust, created my fist rust project with cargo(Rust package manager) and ran my first Hello World!! program in Rust.*
- **Code Examples**: 
```rust
fn main(){
    println!("Hello World!! This is my first Rust program as a Rustaceun ")
}
```

### **Date: [2026-03-20]**
- **Topic**: ***Variables***
- **What I Learned**: 
    - Unlike variables in other programming languages, Variables in Rust are immutable by defualt until you annotate the variable with the 'mut' keywor to make it mutable.
    - **Shadowing**: In Rust, shadowing refers to the practice of declaring a new variable with the same name as a previous variable. The new variable "shadows" the original, making it inaccessible within the current scope while the new one is active. 

- **Code Examples**: 
```rust
fn main(){
  let var = landry;;

  let mut name = landry; // mutable variable

  let age: i32 = 27; // a type anotated variable.
}
```
### **Date: [2026-03-29]**
- **Topic**: ***Data Types***
- **What I Learned**: 
    - Read more about data types [learn more](https://doc.rust-lang.org/book/ch03-02-data-types.html)   

- **Code Examples**: 
```rust
    fn main(){
  // SCALAR TYPES -------

// Signed Int
let number: i32 = 30;
let number: i64 = -30;
let number = 30i32; // You can either anotate or suffix the integer type to the value it self.

// Un-signed int(Intgers that cannot have a sign '-' to them)
let number: u32 = 42;

// Floats are represented with 'f' e.g, f32, f64, f8, f16, depending on the bit size.
let floats: f64 = 12.4;

// Booleans True/False
// just as you know.... true/false
let bool = true;

// Char 
let char = 'L';

// COMPOUND TYPES -------

// Tupples: can contain values of dif types
let obj = ("landry", 18, 9.9); // just adding values to the tuples.
let objt: (string, i32, f32); // Defining the tuples types

// Arrays
let arr: [i32; 5] = [32, 44, 5, 03, 22];

// accessing array elements
let first = arr[0];  // this is supposed to get the first element in the array
```
  
}

Read more:  [Learn more](https://doc.rust-lang.org/book/ch03-02-data-types.html)

### **Date: [2026-03-29]**
- **Topic**: ***Control Flow***
- **What I Learned**: 
    -   Conditional statements, If-else, are written just like other languages, theres actually no much difference.
    - You can write a if-else expression in a variable. But the return values must have matching types, as dispplayed in the code below.


- **Code Examples**: 
```rust
    //  IF-STATEMENTS --------

    fn main() {
    let number = 6;

    if number % 4 == 0 {
        println!("number is divisible by 4");
    } else if number % 3 == 0 {
        println!("number is divisible by 3");
    } else if number % 2 == 0 {
        println!("number is divisible by 2");
    } else {
        println!("number is not divisible by 4, 3, or 2");
    }


    let condition = true;
    let number = if condition { 5 } else { 6 };

    println!("The value of number is: {number}");


    // LOOP ------------

    loop {
        // block of code you want to run repeatedly
    }

    let value = 0;
    let data = loop {
        // code 

        break; // Use the break keyword to stop/break outta the loop.
        break value + 2; // Returning a value from a loop. break out but return a value.
    };

    //   WHILE LOOP  ------------
    // For looping through data at a certain condition.

    let numbet: i32 = 5;
    while number != 5{
        // code
    }
}
```
### **Date: [2026-06-26]**
- **Topic**: *** Functions ***
- **What I Learned**: 
    - Functions in rust are just the same like functions/methods in most programming languages, but the case must be snake_case e.g "place_order".
    - Because Rust is an expression based language, every must have or be an expression.
    - When creating a function you must specify the return type.


- **Code Examples**: 
```rust 
    fn main(){

        let order = place_order(232);
        
        get_orders();
    }

    fn place_order(order_id: u64) -> i32 {
        // code implementation
    }

    fn add_cart(product: u64) -> String {
      // code implementation
    }

    fn get_orders() -> Result<>{
        // code implementation
    }

```
- **Topic**: *** Ownership ***
- **What I Learned**: 
    - For short, Rust does not have a garbage collector so less memory. Because of that Data only live once and to make use of them you have to make reference to them instead(borrow).
    - Because of this, variables can only make reference to the owners of a data. When they do that they don't take ownership of the variable.

- **Code Examples**: 

```rust

    fn main(){
        let name = "landry"; // owner

        let p = people(&name); // borrowing 
              
    }
    
    fn people(x: &String){
        // code\
        println!("{}", x)
    }
        
    fn main(){

      // The imutablity law applies the same even when using reference.
      //e.g 
      
      let s = String::from("Hey there.");
      let mut sa = String::from("How are you");
      
      method(s); // This will crash the program.
      method(&sa); // this works better.
      
      fn method (something: &String, ans: &mut String) {
        // If the variable is not mutable, you cannot alter it.
        something.push_str("What's up man");
        ans.push_str("doing");
        
        
        // N.B: you cannot have multiple reference to a mutable value in a scope.
      }
    }
    
    

```

### **Date: [2026-07-08]**
- **Topic**: *** Custom Types ***
- **What I Learned**:
  - **Structures(struct):** There are three types of structs that can be created with the **struct** keyword; Tuple struct(objects in OOP), Classic C struct, and Unit struct(struct without fields);
  - 

- **Code Examples**:

```rust
// struct ---------

#[derive(Debug)] // this helps print value of custom types to the console/terminal
struct Human { // notice the camel casing on the struct name, that's the naming case
  name: String,
  age: u64,
  height: u32
}

// tuple struct (basically a tuple)
struct Car (i32, u64, u8);

// unit struct
struct Animal;

// structs can also be reused as a variable in another struct



// An attribute to hide warnings for unused code.
// #![allow(dead_code)]

#[derive(Debug)]
struct Person {
  name: String,
  age: u8,
}

// A unit struct
struct Unit;

// A tuple struct
struct Pair(i32, f32);

// A struct with two fields
struct Point {
  x: f32,
  y: f32,
}

// Structs can be reused as fields of another struct
struct Rectangle {
  // A rectangle can be specified by where the top left and bottom right
  // corners are in space.
  top_left: Point,
  bottom_right: Point,
}

fn main() {
  // Create struct with field init shorthand
  let name = String::from("Peter");
  let age = 27;
  let peter = Person { name, age };

  // Print debug struct
  println!("{:?}", peter);

  // Instantiate a `Point`
  let point: Point = Point { x: 5.2, y: 0.4 };
  let another_point: Point = Point { x: 10.3, y: 0.2 };

  // Access the fields of the point
  println!("point coordinates: ({}, {})", point.x, point.y);

  // Make a new point by using struct update syntax to use the fields of our
  // other one
  let bottom_right = Point { x: 10.3, ..another_point };

  // `bottom_right.y` will be the same as `another_point.y` because we used that field
  // from `another_point`
  println!("second point: ({}, {})", bottom_right.x, bottom_right.y);

  // Destructure the point using a `let` binding
  let Point { x: left_edge, y: top_edge } = point;

  let _rectangle = Rectangle {
    // struct instantiation is an expression too
    top_left: Point { x: left_edge, y: top_edge },
    bottom_right: bottom_right,
  };

  // Instantiate a unit struct
  let _unit = Unit;

  // Instantiate a tuple struct
  let pair = Pair(1, 0.1);

  // Access the fields of a tuple struct
  println!("pair contains {:?} and {:?}", pair.0, pair.1);

  // Destructure a tuple struct
  let Pair(integer, decimal) = pair;

  println!("pair contains {:?} and {:?}", integer, decimal);
}



// Enums *************************************************************************************************************************************************

// The enum keyword allows the creation of a type which may be one of a few different variants. Any variant which is valid as a struct is also valid in an enum.



// Create an `enum` to classify a web event. Note how both
// names and type information together specify the variant:
// `PageLoad != PageUnload` and `KeyPress(char) != Paste(String)`.
// Each is different and independent.
enum WebEvent {
  // An `enum` variant may either be `unit-like`,
  PageLoad,
  PageUnload,
  // like tuple structs,
  KeyPress(char),
  Paste(String),
  // or c-like structures.
  Click { x: i64, y: i64 },
}

// A function which takes a `WebEvent` enum as an argument and
// returns nothing.
fn inspect(event: WebEvent) {
  match event {
    WebEvent::PageLoad => println!("page loaded"),
    WebEvent::PageUnload => println!("page unloaded"),
    // Destructure `c` from inside the `enum` variant.
    WebEvent::KeyPress(c) => println!("pressed '{}'.", c),
    WebEvent::Paste(s) => println!("pasted \"{}\".", s),
    // Destructure `Click` into `x` and `y`.
    WebEvent::Click { x, y } => {
      println!("clicked at x={}, y={}.", x, y);
    },
       
  }

  // There are optional enums(they can be used to match results when a value is empty and when its not; like the Nullbable annotation in Java)
  // For example we can return response or perform actions for both when a value is present and when its not using pattern matching.

  // fn check(x: Option) -> Option {
  //   match x {
  //         Some(),
  //         None
  //     }
  // }


  let some_var = Some(i32);
  match some_var {
    Some() => {
      // Todo code
    }
    None => {
      // Todo code implementation
    }
    
    // Use this when you care just for just one value and want to handle the rest of options as None or one program.
    // _ () => {
    //     
    // }
  }
}

fn main() {
  let pressed = WebEvent::KeyPress('x');
  // `to_owned()` creates an owned `String` from a string slice.
  let pasted  = WebEvent::Paste("my text".to_owned());
  let click   = WebEvent::Click { x: 20, y: 80 };
  let load    = WebEvent::PageLoad;
  let unload  = WebEvent::PageUnload;

  inspect(pressed);
  inspect(pasted);
  inspect(click);
  inspect(load);
  inspect(unload);
}

// the use keyword

fn main() {
  // Explicitly `use` each name so they are available without
  // manual scoping.
  use Stage::{Beginner, Advanced};
  // Automatically `use` each name inside `Role`.
  use Role::*;

  // Equivalent to `Stage::Beginner`.
  let stage = Beginner;
  // Equivalent to `Role::Student`.
  let role = Student;

  match stage {
    // Note the lack of scoping because of the explicit `use` above.
    Beginner => println!("Beginners are starting their learning journey!"),
    Advanced => println!("Advanced learners are mastering their subjects..."),
  }

  match role {
    // Note again the lack of scoping.
    Student => println!("Students are acquiring knowledge!"),
    Teacher => println!("Teachers are spreading knowledge!"),
  }
  
}


// Constants ************************************
static PIE: i32 = 14.7;
const PIE: i32 = 14.7;
```


### **Date: [2026-07-09]**
- **Topic**: *** Expressions ***
- **What I Learned**:
  - Rust is mostly made up of series of statement.
  - Blocks are expressions too, so they can be used as values in assignments. The last expression in the block will be assigned to the place expression such as a local variable. However, if the last expression of the block ends with a semicolon, the return value will be ().

- **Code Examples**:

```rust
fn main() {
    let x = 5u32;

    let y = {
        let x_squared = x * x;
        let x_cube = x_squared * x;

        // This expression will be assigned to `y`
        x_cube + x_squared + x
    };

    let z = {
        // The semicolon suppresses this expression and `()` is assigned to `z`
        2 * x;
    };

    println!("x is {:?}", x);
    println!("y is {:?}", y);
    println!("z is {:?}", z);
} 
```
### **Date: [2026-07-15]**
- **Topic**: ***Modules, Packages, Crates***
- **What I Learned**:
  - Functions and Modules are made private and non-accessible by other files until explicitly defined with the 'pub' keyword.

- **Code Examples**:

```rust
pub fn main(){
  pub mod Animal; // This looks like a way to import a module into a file
  
}
```

### **Date: [2026-07-20]**
- **Topic:** ***Collections***
- **What I Learned**:
  - Collections allow you to store multiple values but onlike arrays and tuples collections values are allocated on the heap and not the stack
  
- **Code Example:**
```rust
use std::collections::HashMap;

pub fn main(){
  // ********* Vectors :
  // They can hold any kind of value and they also grow in size(it can contain a large amount of value)
  let mut v: Vec<i32> = Vec::new(); // This creates an empty vector that takes in values of type i32
  v.push(2);
  v.push(9); // adds value to the vector.
  let v2 = vec![2, 33, 44, 6, 9, 17, 41, 22]; // You can use this macro to  add values to vectors when creating them.
  // getting values using indexs
  let v3 = &v2[2]; // This gets the 3rd index value from the vectore v2. Cons(when an invalid index is passed it crashes the program at runtime, not compile time).
  // getting values using the get method
  v2.get(2); // Because the get method implements the Option enum(Some/None) we can have a match implementation for when a value is available and when its not.
  match v2.get(4){
    Some(som) => println!("The element on that index is {}", som),
    None => println!("Theres not element on that index")
  }
  // Iterating over vectors
  for 1 in &mut v2{
    *i += 50; // Because we iterate over a mut reference we cant make and remove values to the variable.
    println!("Arghhhhh");
  }
  
  // we can pass in enum variants/types as vectors elements/values
  
  enum Person {
    Name(String),
    Age(i32),
    Height(f64)
  }
  
  let landry = vec![
    Person::Name(String::from("landry"))
    Person::Age(32),
    Person::Height(54.5)
  ];
  
  
  // ***************** HashMap ****
  // They are used to store elements as key value pairs. To make use of the hashmap you must first 'import' it from the standard library.
  
  let colour = String::new();
  let code = String::new();
  
  let mut wed = HashMap::new(); // creates a new hashmap 
  wed.insert(String::from("name"), String::from("landry")); // inserts into a hashmap.
  wed.insert(String::from(Age), 22);
  
  // getting a value from a hashmap
  let val = wed.get(String::from("landry")); // this just finds the key
  
  for (key, value) in &wed{ // iterate through a hashmap
    // code implementation
  }
}
```