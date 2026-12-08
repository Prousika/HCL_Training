Assignment 4 — Maven, IDE, and Debugging
1. Create a Maven Java project using the standard directory structure.
2. Add one external dependency and explain why the project requires it.
3. Run Maven compile, test, and package phases.
4. Write a program with a logical defect, use breakpoints and variable inspection to identify it, and document the correction.
5. Inspect a supplied or self-created stack trace and identify the exception type, likely source, and next debugging step.




2. Add one external dependency and explain why the project requires it.   
The JUnit 5 dependency was added to the pom.xml file to support unit testing.
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.13.4</version>
    <scope>test</scope>
</dependency>

Why this dependency is required
JUnit 5 is a widely used Java testing framework that helps developers write and execute unit tests. It allows individual methods and classes to be tested automatically, ensuring that the application behaves as expected. Using JUnit improves code quality by detecting errors early and makes it easier to verify changes during development.


5. Inspect a supplied or self-created stack trace and identify the exception type, likely source, and next debugging step.
   A runtime exception was intentionally created in the App class by passing a null array to the average() method.
Code Used
public class App {

    public static void main(String[] args) {

        Calculator calculator = new Calculator();

        int[] marks = null;

        System.out.println("Average = " + calculator.average(marks));
    }
}

Calculator.java
public class Calculator {

    public int average(int[] numbers) {

        int sum = 0;

        for (int i = 0; i < numbers.length; i++) {
            sum += numbers[i];
        }

        return sum / numbers.length;
    }
}

Observed Stack Trace
Exception in thread "main" java.lang.NullPointerException
    at Calculator.average(Calculator.java:8)
    at App.main(App.java:8)

Exception Type
NullPointerException
Likely Source
The variable marks was assigned null. When the average() method tried to access numbers.length, a NullPointerException occurred because the array reference was null.
Next Debugging Step
- Place a breakpoint at the beginning of the average() method.
- Inspect the value of numbers.
- Verify that the array is initialized before accessing numbers.length.
- Add a null check or initialize the array with valid values.
