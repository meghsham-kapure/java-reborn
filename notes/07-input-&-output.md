# Input and Output

- Java allows programs to interact with users by accepting input and displaying output.
- Input can be received from different sources:
  1. Keyboard or other input consoles.
  2. Files.
  3. Strings.
- `Scanner` is a class from the `java.util` package used to read input from different sources.
- The `Scanner` constructor accepts an input source and creates a scanner object to read data from it.
- Scanner provides different methods to read different types of data.

## Scanner Class

```
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter your name: ");
        String name = sc.nextLine();

        System.out.print("Enter your age: ");
        int age = sc.nextInt();

        System.out.print("Enter your salary: ");
        double salary = sc.nextDouble();

        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
        System.out.println("Salary: " + salary);

        sc.close();
    }
}
```

## Common Scanner Methods

| Method          | Description           |
| --------------- | --------------------- |
| `next()`        | Reads a single word.  |
| `nextLine()`    | Reads an entire line. |
| `nextInt()`     | Reads an integer.     |
| `nextLong()`    | Reads a long integer. |
| `nextFloat()`   | Reads a float.        |
| `nextDouble()`  | Reads a double.       |
| `nextBoolean()` | Reads a boolean.      |
| `nextByte()`    | Reads a byte.         |
| `nextShort()`   | Reads a short.        |

## Input Sources

Scanner can read input from different sources.

```
import java.util.Scanner;
import java.io.File;

public class Main {
    public static void main(String[] args) throws Exception {

        // Keyboard input
        Scanner keyboard = new Scanner(System.in);

        // String input
        Scanner stringInput = new Scanner("Hello Java");

        // File input
        Scanner fileInput = new Scanner(new File("input.txt"));

        keyboard.close();
        stringInput.close();
        fileInput.close();
    }
}
```

# Import Statement

- The `import` statement allows a Java program to use classes and interfaces from other packages.
- It promotes code reusability by allowing developers to reuse existing functionality instead of rewriting it.
- Java provides built-in packages, and developers can also create their own packages.
- Import statements are written after the `package` declaration and before the class declaration.

## Syntax

```
import packageName.ClassName;
```

## Types of Imports

1. Single class import:

```
import java.util.Scanner;
```

2. Package wildcard import:

```
import java.util.*;
```

3. Static import:

```
import static java.lang.Math.PI;
import static java.lang.Math.sqrt;
```

## Example

```
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter a number: ");
        int number = sc.nextInt();

        System.out.println("Square: " + (number * number));

        sc.close();
    }
}
```

\- Java automatically imports the `java.lang` package, so classes such as `String`, `System`, `Math`, and `Integer` can be used without explicitly importing them.