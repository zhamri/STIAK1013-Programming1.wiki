## Command-Line Arguments

A Java application can accept any number of arguments from the command line. All the command line arguments are stored in an array.

### Example 1:
```java
public class MyTest {
    public static void main(String[] args) {
        for(String str : args) {
            System.out.println(str);
        }
    }
}
```

### Example 2:
```java
public class MyTest {
    public static void main(String[] args) {
        for (int i = 0; i < args.length; i++) {
            System.out.println(args[i]);
        }
    }
}
```

### Example 3:
```java
public class MyTest {
    public static void main(String... args) {
        for(String str : args) {
            System.out.println(str);
        }
    }
}
```


### How to run:
>java MyTest Hello World Malaysia

### Output:
>Hello  
>World  
>Malaysia


## References:
1. https://docs.oracle.com/javase/tutorial/essential/environment/cmdLineArgs.html
1. https://www.baeldung.com/java-command-line-arguments
1. http://www.mathcs.emory.edu/~cheung/Courses/170/Syllabus/09/command-args.html
1. https://www.journaldev.com/12552/public-static-void-main-string-args-java-main-method

