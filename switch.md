## switch Statement

Data types supported by `switch` statements

1. byte and Byte
1. short and Short
1. char and Character 
1. int and Integer 
1. String
1. enum values

## References:
1. https://docs.oracle.com/javase/tutorial/java/nutsandbolts/switch.html
1. https://www.w3schools.com/java/java_switch.asp
1. https://www.javatpoint.com/java-switch
1. http://tutorials.jenkov.com/java/switch.html
1. https://beginnersbook.com/2017/08/java-switch-case/
1. https://www.journaldev.com/588/java-switch-case-string
1. https://www.w3resource.com/java-tutorial/java-switch-break-continue-statements.php
1. https://www.baeldung.com/java-switch


## Questions:

What is the result of the following code snippet?

```java
final char a = 'A', d = 'D';  // line 3
char grade = 'B';
switch(grade) {
case a:                       // line 6
case 'B': System.out.print("great");
case 'C': System.out.print("good"); break;
case d:                       // line 9
case 'F': System.out.print("not good");
}
```
A. great  
B. greatgood  
C. The code will not compile because of line 3.  
D. The code will not compile because of line 6.  
E. The code will not compile because of lines 6 and 9.  
 

