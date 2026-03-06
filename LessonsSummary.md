**Lessons:**

* _23-02-2025_ - [Lesson 02 - Introduction and Modern VMs](#lesson-02)
* _27-02-2025_ - [Lesson 03 - JVM componentes and Type System](#lesson-03)
* _06-03-2025_ - [Lesson 04 - Kotlin and JVM Type Systems](#lesson-04)

***

## <a name="lesson-02">Lesson 02 - Introduction and Modern VMs</a>

_23-02-2025_ - C.2.07

## Class Summary:

- Discussion about group work and use of AI assistants
- Introduction to compiled vs interpreted programming languages
- Java Virtual Machine (JVM) concept and architecture
- Practical demonstration of Kotlin compilation to bytecode
- Differences between imperative languages and their purposes

## Topics:

### Group work organization

- Students can use any available AI tools
- All delivered code must be fully understood by students
- First part of work will be defining their own project requirements
- Students who didn’t take LS can propose alternative work
- GitHub Classroom usage for repository creation

### Programming language comparison

- Languages mentioned by students:
  - x86 Assembly
  - Java
  - JavaScript
  - CSS
  - HTML
  - SQL
  - Kotlin
- Reasons for multiple language existence:
  - Different objectives (SQL vs Kotlin/Java)
  - Technological evolution and improvements
  - Kotlin emerged as Java evolution, simplifying code

### Compiled vs interpreted languages

- Compiled languages:
  - Compilation occurs before execution
  - Two distinct phases: coding/compilation and execution
  - Errors detected during compilation phase
- Interpreted languages (script):
  - Translation to native code during execution
  - Example: JavaScript executed by Node.js
  - Errors only manifest at runtime
  - Greater portability between platforms

### Java Virtual Machine concept

- Multiple architecture problem:
  - With L languages and A architectures, need L × A compilers
  - JVM solution: one common virtual machine
- JVM advantages:
  - Only one compiler per language targeting JVM
  - Compiled code portable across architectures
  - JVM-specific implementation per architecture
- Comparison with Microsoft’s .NET platform (CLR)

### Practical demonstration - Kotlin compilation

- Compilation command: kotlinc SampleApp.kt
- Generation of .class files (bytecode)
- Rule: one .class file per defined type
- Types include: classes, interfaces, data classes, enums
- Differences between Kotlin and JVM type systems:
  - JVM only supports: classes, interfaces, enumerations
  - Kotlin compiler translates concepts to JVM
- Main function translated to public static method

### Currently supported architectures

- Linux x64, ARM
- Windows x64, ARM
- macOS (Apple M processors - custom ARM)
- Amazon Linux
- Docker

### Java application distribution

- Basic unit: .class files
- Applications with hundreds of types = hundreds of files
- Solution: packaging in JAR files
- JAR = compressed archive containing multiple .class files

## Resources:

- [Lab1](https://github.com/isel-leic-ave/2026-lae-43d/blob/main/Lesson02/lab1-guide.md)
- [Lesson Code in Github](https://github.com/isel-leic-ave/2026-lae-43d/tree/main/Lesson02)

---

## <a name="lesson-03">Lesson 03 - JVM componentes and Type System</a>

_27-02-2025_ - C.2.07

### Resumo da aula:

- Dynamic class loading in the JVM through practical exercises with .class files
- Demonstration of differences between static and dynamic linking in Java
- Introduction to type systems: fundamental definitions and categorization of primitive vs. non-primitive types
- Exploration of pass-by-value vs. pass-by-reference mechanisms
- Usage of javap tool for analyzing metadata in .class files

### Tópicos:

### Dynamic Class Loading

- JVM class loading behavio r
  - Classes loaded only when needed (lazy loading)
  - No error occurs when class is not instantiated
  - ClassNotFoundException thrown only upon instantiation attempt
- Class Loader component functionality
  - Loads classes on demand during runtime
  - JVM initially loads only the main class specified as parameter
  - Additional classes loaded as program execution requires them

### Dynamic vs. Static Linking

- Binary compatibility in Java
  - .class files can be replaced without recompiling dependent classes
  - Compatibility maintained when method signatures remain unchanged
- Verifier component role
  - Validates method signatures at runtime
  - Ensures called methods exist with correct signatures
- Dynamic linking advantages
  - Bug fixes possible without recompiling all dependent classes
  - Flexible component replacement without breaking existing code

### Type System Fundamentals

- Definition: programming language “constitution”
  - Set of fundamental rules governing language behavior
  - Specification of supported types and their usage rules
- Purpose of types
  - Restrict permitted operations on values
  - Define memory space allocation
  - Control operation compatibility

### Type Categories

- Primitive types
  - Built into the language (int, boolean, etc.)
  - Pass-by-value semantics (value copied during assignment)
  - Special instructions and optimized storage
- Non-primitive types
  - User-defined or library types
  - Pass-by-reference semantics (reference copied during assignment)
  - Internally implemented using primitive types

### javap Tool

- JDK utility for .class file analysis
  - Available only in JDK, not JRE
  - Displays metadata contained in compiled .class files
- Key features
  - Shows class structure in human-readable format
  - Reveals compiler-generated type and method information
  - Displays bytecode metadata for development analysis

### Type System Differences

- Kotlin vs. JVM type systems
  - Kotlin supports global functions; JVM requires everything in classes
  - Kotlin compiler generates wrapper classes (FileName + Kt) for global functions
  - High-level language concepts translated to JVM-compatible constructs
- Static vs. instance methods
  - Static methods: belong to class, invoked via class name
  - Instance methods: belong to objects, require object instance for invocation
  - Implicit “this” parameter available in instance methods

### Memory Management

- Pass-by-value behavior
  - Each variable contains independent copy of value
  - Modifications to one variable do not affect others
- Pass-by-reference behavior
  - Variables contain references to memory objects
  - Multiple variables can reference the same object
  - Garbage Collector automatically manages memory allocation


## Resources:

- [Lesson Code in Github](https://github.com/isel-leic-ave/2026-lae-43d/tree/main/Lesson03)
- [Lesson 03 recording](https://iselpt-my.sharepoint.com/:v:/g/personal/lfalcao_cc_isel_pt/IQDHO_w7pwpSQJmuhmDwb8xJAcrOmI8OZ7vKxMUpt6lh9AY?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=en1VmJ)

---

## <a name="lesson-04">Lesson 04 - Kotlin and JVM Type Systems</a>

_02-03-2025_ - C.2.07

## Class Summary:

- Introduction to type systems in programming languages
- Comparison between Kotlin and Java/JVM type systems
- Translation mechanisms from Kotlin to JVM bytecode
- Properties vs fields and methods concept
- Data classes and their compiler-generated code
- Practical demonstration of code compilation and bytecode analysis

## Topics:

### Type Systems Overview

- Type system definition as fundamental rules of a programming language
  - Compared to a constitution that defines core principles
  - Rules that types must respect to be valid in that language
- Different languages have different type systems
  - Kotlin has its own type system
  - JVM has its own type system
  - Java language type system closely mirrors JVM’s type system
- Translation necessity between type systems
  - Code must ultimately respect JVM type system rules for execution
  - Compilers handle conversion from source language rules to JVM rules

### Kotlin vs Java Type System Differences

- Kotlin primitive types vs JVM primitive types
  - Int is primitive in Kotlin but not in JVM
  - String handling differences (immutable nature makes copying value vs reference equivalent)
- Kotlin taxonomy of types
  - Classes (regular, data, abstract, final)
  - Interfaces
  - Objects
  - Enum classes
- Java type system limitations
  - Only supports classes with fields and methods
  - No native property concept
  - More verbose syntax requirements

### Properties vs Fields and Methods

- Kotlin properties concept
  - Combination of parameter and property when using val/var modifiers
  - Compiler generates appropriate getter/setter methods
  - Private properties only generate fields, no accessor methods
- Java equivalent requires explicit implementation
  - Private fields with public getter/setter methods
  - Manual constructor parameter assignment
  - Encapsulation through method access rather than direct field access
- Compilation demonstration showing generated bytecode
  - Kotlin Rectangle class generates same bytecode as equivalent Java class
  - Significant code reduction in Kotlin vs Java for same functionality

### Data Classes Deep Dive

- Data class automatic code generation
  - Component1, component2 methods for destructuring
  - Copy method for object duplication
  - Proper toString implementation showing object contents
  - Equals and hashCode methods
- Comparison with regular classes
  - Regular classes show memory reference in toString
  - Data classes show actual property values
- When to use data classes
  - Objects whose primary purpose is holding data
  - Simple structures similar to records
  - Not suitable for complex behavior or internal state management

### Practical Code Analysis

- Live compilation and bytecode examination using javap tool
- Demonstration of property access patterns
  - Read-only properties (val) generate only getter methods
  - Mutable properties (var) generate both getter and setter methods
  - Private properties optimize to direct field access
- Custom property definitions
  - Override default getter/setter behavior
  - Calculated properties that compute values on access rather than storage
  - Example: area property calculated from width * height on each access

### Object Identity vs Equality

- Distinction between object reference and object content
  - Same reference (===) vs equal content (==)
  - Memory addresses shown in default toString implementation
  - Data class equality based on property values, not reference

## Resources:

- [Lab2](https://github.com/isel-leic-ave/2026-lae-43d/blob/main/lesson04-type-system/lab2-guide.md)
- [Lesson Code in Github](https://github.com/isel-leic-ave/2026-lae-43d/tree/main/lesson04-type-system)
- [Lesson 04 recording](https://iselpt-my.sharepoint.com/:v:/g/personal/lfalcao_cc_isel_pt/IQD2JKPBF522SoZD80oDV5HwAQGJxzWaKOLDg9ewlJ2qq14?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=mRdbVl)

---

