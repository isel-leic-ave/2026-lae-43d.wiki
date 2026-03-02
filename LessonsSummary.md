**Lessons:**

* _23-02-2025_ - [Lesson 02 - Introduction and Modern VMs](#lesson-02)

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
- [Class recording](https://iselpt-my.sharepoint.com/:v:/g/personal/lfalcao_cc_isel_pt/IQDHO_w7pwpSQJmuhmDwb8xJAZMEQCn0qnzk6eLLZMWKnd4?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=VfFBbj)

---

