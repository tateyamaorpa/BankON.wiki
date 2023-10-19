Coding Standard: JAVA
1. Naming Conventions:
•	Class names should be in CamelCase, starting with an uppercase letter (e.g., MyClass).
•	Method and variable names should be in camelCase, starting with a lowercase letter (e.g., myMethod, myVariable).
•	Constants should be in ALL_CAPS_WITH_UNDERSCORES (e.g., MAX_VALUE).
•	Packages should be in lowercase (e.g., com.example.myapp).
2. Indentation and Formatting:
•	Use 4 spaces for each level of indentation.
•	Use a consistent and readable formatting style, such as the Java Standard Style.
•	Curly braces should be on the same line as the control statement, class, or method declaration.
•	Line length should generally be limited to 80-120 characters.
3. Comments:
•	Use Javadoc comments to document classes, methods, and fields.
•	Use inline comments to explain complex or non-obvious code sections.
•	Avoid unnecessary comments that state the obvious.
4. Class Structure:
•	Each class should be in its own file.
•	Class members should have appropriate access modifiers (private, protected, public) and be explicitly defined.
•	Use a logical order for class elements (fields, constructors, methods).
5. Imports:
•	Organize import statements. Use separate blocks for standard Java, related third-party, and application-specific imports.
•	Avoid using wildcard imports (e.g., import java.util.*).
6. Exception Handling:
•	Handle exceptions gracefully, using try-catch blocks where appropriate.
•	Avoid catching generic exceptions unless necessary.
•	Log exceptions and error messages for debugging.
7. Naming Conventions for Constants:
•	Constants should be declared as final static and use uppercase letters with underscores (e.g., MAX_VALUE).
8. Inheritance and Polymorphism:
•	Favor composition over inheritance.
•	Use interfaces when defining contracts.
•	Avoid deep inheritance hierarchies.
9. Performance Considerations:
•	Minimize object creation and memory usage.
•	Use StringBuilder for string concatenation within loops.
•	Be cautious with the use of synchronized methods or blocks for thread safety.
10. Code Organization:
•	Organize code into logical packages and sub-packages.
•	Keep classes and methods small and focused on a single responsibility (Single Responsibility Principle).
[Coding-Standard.docx](https://github.com/tateyamaorpa/BankON/files/13038912/Coding-Standard.docx)
