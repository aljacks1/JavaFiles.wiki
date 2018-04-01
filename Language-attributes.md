Local variables are only visible to the methods in which they are declared; they are not accessible from the rest of the class. // all variables declared in a method are only accessible within the method

Parameters are always classified as "variables" not "fields"

A class variable is any field declared with the static modifier; this tells the compiler that there is exactly one copy of this variable in existence, regardless of how many times the class has been instantiated. A field defining the number of gears for a particular kind of bicycle could be marked as static since conceptually the same number of gears will apply to all instances. The code static int numGears = 6; would create such a static field. Additionally, the keyword final could be added to indicate that the number of gears will never change.

A class's fields, methods, and nested types are collectively called its members

the dollar sign character, by convention, is never used at all

If your variable stores a constant value, such as static final int NUM_GEARS = 6, the convention changes slightly, capitalizing every letter and separating subsequent words with the underscore character.

Fields that are declared but not initialized will be set to a reasonable default by the compiler.Relying on such default values, however, is generally considered bad programming style.

Local variables are slightly different; the compiler never assigns a default value to an uninitialized local variable. If you cannot initialize your local variable where it is declared, make sure to assign it a value before you attempt to use it. Accessing an uninitialized local variable will result in a compile-time error.

A literal is the source code representation of a fixed value; literals are represented directly in your code without requiring computation.

source: Java Tutorials - Learning the Java Language Trail